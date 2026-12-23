# RNX-Alpine

> **Note**
> Currently this only works for x86 based ReadyNAS systems!

Creates an ISO image for an automated installer that replaces ReadyNAS OS with
[Alpine Linux](https://alpinelinux.org) while at the same time

- leaving the data intact
- preserve all SMB shares
- migrating user accounts over to alpine

> **Warning**
> This is work in progress! Expect errors and problems! Notably your ReadyNAS
> may refuse to boot after running the code. So be prepared to have to do some
> restore work.

> **Destructive reset and data-safety notice**
> Every successful install formats the detected OS root array, including an
> Alpine-to-Alpine run. The data array is identified by `.apps` and `home`;
> every detected md array starts block-read-only and filesystem preflight
> mounts are read-only with recovery/log replay disabled where supported.
> Before formatting, the installer briefly enables writes only on the data
> array to refresh verified service settings and boot-recovery files under
> `/data/.rnx-alpine-backup`, then returns it to read-only. A failed
> preflight/backup aborts before root formatting. Keep an independent backup
> of irreplaceable data; this is not a substitute for one.

## Prerequisites

- x86 based ReadyNAS running ReadyNAS OS 6.x
- USB drive with at least 2GB of storage space
- working internet connection
- _curious and adventurous mindset highly recommended_

## Quick Start / Usage

The generated image is a standard x86_64 Alpine ISO. Do **not** pass it to the
NETGEAR OS 6 USB Recovery Tool described in [USBRecovery.md](./USBRecovery.md):
that tool expects a ReadyNAS firmware image and can overwrite internal
firmware. Booting this ISO through the RN516's supported USB boot path has not
been verified; confirm a safe, model-appropriate boot method before running the
installer.

The Alpine 3.25 installer profile is intended to:

- identify the old root and data arrays from their contents, not md device
  numbers; format only the root array. RAID personalities for RAID0, RAID1,
  RAID10, RAID4/5/6 are loaded, and the installed initramfs is configured to
  include RAID and Btrfs support so the root array can be assembled before the
  root filesystem is mounted
- mount the identified data array read-only at `/mnt/data` during installation,
  then read-write at `/data` after reboot
- mount the data array's `.apps` and `home` subvolumes at `/apps` and `/home`
- preserve additional md arrays without formatting them; their existing
  filesystem mount mappings must be present in the old root `/etc/fstab`,
  otherwise the installer aborts before formatting. Swap arrays are identified
  by filesystem signature, even if not mounted or listed in the old fstab, and
  are added to Alpine's fstab without reformatting. Alpine uses
  `vm.swappiness=0` to avoid proactive swapping; the kernel can still use swap
  under severe memory pressure. Other extra filesystems are validated
  read-only (Btrfs, ext2/3/4, XFS, or FAT) and their new fstab sources use
  filesystem UUIDs
- refresh the service-only configuration backup at
  `/data/.rnx-alpine-backup/services`; keep ReadyNAS recovery files and the
  original boot record there on the initial ReadyNAS migration
- import users with UID >= 1000 only when their home is under `/home`, on both
  ReadyNAS-to-Alpine and Alpine-to-Alpine runs. Preserve their UID/GID,
  supplementary groups, and password hashes when they do not conflict with
  Alpine; stop before formatting on an identity conflict. The `admin`
  password is set during `setup-alpine`.
- avoid changing ownership anywhere in the existing data volume
- enable OpenSSH password authentication for root, the configured `admin`
  account, and imported users
- expose the preserved data tree at `/data` over normal SFTP, subject to the
  existing file permissions; no chroot/share remapping or ownership changes
  are applied
- install Docker, cron, nftables, mdadm monitoring, SMART/Btrfs tools, and
  common LVM, exFAT, NTFS, partitioning, quota, and NVMe utilities

The answer file stored at `/root/answers` retains
`DISKOPTS="-z --please-dont-do-anything"` as requested. That string is **not**
a valid `setup-disk` no-op option, so a separate temporary answer file with
`DISKOPTS=none` is passed to `setup-alpine`. The `-e` option is also omitted:
Alpine defines it as “empty root password.”

### Compatibility and operating notes

- Alpine 3.25 uses a modern kernel. Some ReadyNAS OS Btrfs volumes may contain
  vendor-specific metadata that this kernel cannot mount. The installer tests
  the identified root/data arrays and mapped extra arrays read-only, and aborts
  before formatting if a filesystem cannot be safely tested or an extra
  filesystem array has no old-fstab mapping; it does not patch filesystem
  metadata.
- On x86 BIOS, `setup-disk -b /dev/<internal-USB-DOM> /mnt` installs
  Syslinux/Extlinux and generates `/boot/extlinux.conf`. The installer currently
  identifies the boot device by its `USB DISK` model string; verify that this
  identifies the RN516's internal DOM, not the installer stick, before use.
  It requires the installed root's `/boot` entry to resolve to the first
  partition of that internal DOM on Alpine resets. On the initial ReadyNAS
  migration, the previous boot files and MBR are archived on the data array
  before the internal boot partition is replaced. The original ReadyNAS
  `kernel`, `initrd.gz`,
  and `memtest` are restored with a minimal `syslinux.cfg` containing only
  `OSReinstall`, `MemoryTest`, and `TestDisks`, defaulting to `OSReinstall`.
  That fallback is kept alongside Alpine's `extlinux.conf` and is refreshed
  from the internal boot partition on Alpine-to-Alpine resets.
  This fallback works only if the existing Syslinux boot code remains active;
  Extlinux installation may replace the partition boot code, so it is not
  guaranteed. The script validates generated Extlinux config and payload files
  without rebooting; it cannot validate the BIOS/MBR/partition boot-code chain.
- Each install prompts for passwords during `setup-alpine` and sets a password
  for `admin`; there are no default passwords. Eligible imported users retain
  their prior password hashes where possible; `admin` uses the newly set
  password.
- An Alpine-to-Alpine run is a factory reset, not an in-place upgrade. The
  installer detects the source Alpine root and enabled OpenRC services from
  the internal md root (never from the USB installer), backs up only the
  supported service settings, then formats that root and installs a fresh
  Alpine system. It imports eligible user accounts from the detected internal
  Alpine root, but does not carry over old runlevel links. Optional services
  represented in the backup are reinstalled with their configs but left
  disabled; SSH, cron, Docker, firewall, RAID
  monitoring, fan control, and required device-management services are enabled.
  `/root/answers` is refreshed and retains the requested
  `DISKOPTS="-z --please-dont-do-anything"` sentinel. This factory-reset path
  has not been validated on RN516 hardware; keep a separate backup before use.
- Run `btrfs-snapshot /data/Pictures` as root to create a read-only snapshot of
  that Btrfs subvolume without choosing a snapshot name. It stores the snapshot
  under `/data/.rnx-snapshots/<timestamp>/Pictures`. The argument must be a
  Btrfs subvolume root, not an ordinary directory. Run
  `/etc/local.d/btrfs-snapshot-all` to snapshot all existing subvolumes.
  Snapshots are not automatically deleted; choose a retention/free-space
  policy before scheduling either command in cron.
- mdadm events and the once-per-minute health check send alerts to `root` and
  shut down on degradation of any detected md array or a detected high
  temperature. If a shutdown condition is detected while uptime is under five
  minutes, the alert reports a 300-second grace period before shutdown; later
  detections retain the existing five-second delay. This is a boot grace, not a
  maintenance mode, and a later event may still trigger shutdown. Existing
  `/etc/msmtprc`, `/etc/msmtp`, and `/etc/aliases`
  settings are backed up and restored when present. Otherwise, configure them
  and the root-only `/etc/msmtp/relay-password` file before relying on email.
  Relay credentials and recipient addresses are not embedded in this project.
- Temperature shutdown defaults are 60°C for SMART-reported disks and 90°C for
  hwmon readings (the common 127°C invalid-sensor sentinel is ignored). Check
  the actual sensor labels with `sensors` and adjust
  `/etc/conf.d/nas-health-watch` for the RN516 before unattended use. The
  `nas-fan-control` OpenRC service supports `nct6775` and `it87` hwmon devices.
  It discovers whole disks backing all md arrays (including NVMe) rather than
  assuming fixed `sd*` names, and excludes the disk hosting `/boot`. It uses
  `temp7_input` on
  NCT6775 by default; on it87 it selects a uniquely CPU/Core/Package-labelled
  sensor, or requires `CPU_TEMP_INPUT` to be set explicitly in
  `/etc/conf.d/nas-fan-control`. Set `SENSOR_DRIVER`, `HWMON_DEVICE`,
  `FAN_PWM`, or `FAN_RPM_INPUT` there when hardware discovery is ambiguous. It
  applies the supplied 40–75°C CPU and 35–60°C disk curves, maps them to PWM
  75–255, and samples every 10 seconds by default; adjust
  `FAN_INTERVAL_SECONDS` in `/etc/conf.d/nas-fan-control` if desired. Linux
  hwmon exposes manual PWM controls, not a standardized cross-vendor
  temperature curve; this service implements that curve in software. It sets
  maximum PWM before sensor checks, and read/control failures or service stop
  leave PWM at maximum. Test the actual chip mapping and fan stall threshold
  before unattended use. The `fancontrol`/`pwmconfig` tools remain installed
  for diagnostics.
- The firewall permits inbound SSH only and leaves forwarding enabled for
  Docker. The target installs `iptables` for Docker's default iptables firewall
  backend alongside native nftables; on Alpine, verify `iptables --version`
  reports the `nf_tables` backend. Host-service rules belong in the existing
  `input` chain in `/etc/nftables.nft`, for example
  `ip saddr 192.0.2.0/24 tcp dport 443 ct state new accept`. That file is loaded
  at boot. Docker-published ports are forwarded, not handled by the host
  `input` chain; filter them using Docker's `DOCKER-USER` chain, for example:

  ```sh
  iptables -I DOCKER-USER 1 -i eth0 -p tcp -m conntrack --ctstate NEW \
    --ctorigdstport 8443 -s 192.0.2.0/24 -j ACCEPT
  iptables -I DOCKER-USER 2 -i eth0 -p tcp -m conntrack --ctstate NEW \
    --ctorigdstport 8443 -j DROP
  ```

  Replace the interface, published port, and allowed source network. These
  `iptables` commands take effect immediately but are not persistent; arrange
  for them to be reapplied by an OpenRC service that starts after Docker, and
  after Docker restarts. Do not use `nft flush ruleset`, which would remove
  Docker's dynamically managed rules. Factory resets regenerate
  `/etc/nftables.nft`; keep custom rules separately or add them to the project
  template if they must survive a reset.

- Avahi, Net-SNMP, ProFTPD, rsync, and Samba are considered enabled from
  persistent service links on the detected internal root: ReadyNAS systemd
  `*.wants`/`*.requires` links, or Alpine `/etc/runlevels` links. The installer
  writes `/data/.rnx-alpine-backup/services/enabled-services.txt` and stores
  only whitelisted configs in per-service directories beneath `services/`.
  NUT is included in the same service detection and config backup. This backup
  is refreshed on both ReadyNAS-to-Alpine and Alpine-to-Alpine runs. The full
  legacy `settings.tar.gz`, if present, is left untouched and is no longer
  refreshed. Restored optional services are never enabled automatically; review
  their configs and enable them manually. The firewall opens SSH only.
- The target switches from mdev to eudev and installs mdadm udev rules. USB
  partitions with supported filesystems can be mounted under `/media/usb/`
  with `nosuid,nodev,noexec`; fstab-managed volumes are skipped and removal
  uses a normal (non-lazy) unmount. Physical SATA/NVMe hot-swap still depends
  on the controller/backplane and kernel support. Replacement disks are never
  partitioned, formatted, or added to an array automatically. The live
  installer intentionally keeps mdev and does not install udev/RAID udev
  packages; those are added to the target only after array preflight and root
  formatting, so live udev rules cannot assemble arrays before read-only
  protection is applied. The installed eudev setup can also support future
  CD/DVD media-event rules added under `/etc/udev/rules.d/`; no optical-drive
  trigger or application is installed by this project.
- **Replacing a RAID member over SSH:** log in as `admin` and use `su -` for
  root. First inspect the actual arrays and device identities; array numbers
  and drive letters are not stable:

  ```sh
  cat /proc/mdstat
  lsblk -o NAME,TYPE,SIZE,FSTYPE,MODEL,SERIAL
  for a in /sys/block/md*; do
    [ -d "$a/md" ] || continue
    printf '%s:' "/dev/${a##*/}"
    for m in "$a"/slaves/*; do
      [ -e "$m" ] && printf ' %s' "${m##*/}"
    done
    printf '\n'
    mdadm --detail "/dev/${a##*/}"
  done
  ```

  Match the failed member shown by `mdadm --detail` to the physical drive by
  serial/model and bay; never rely only on `/dev/sdX`. Do not pull a drive
  unless the controller/backplane supports hot-swap and the bay is positively
  identified. When the replacement is visible, use `lsblk` again to identify
  it by serial. Recreate the same partition layout as a healthy peer disk,
  ensuring each replacement partition is at least as large as its matching
  RAID member. A physical disk may contribute separate partitions to the root,
  data, and swap arrays, so check every affected array. For each confirmed
  old/new member-partition pair, the general mdadm sequence is:

  ```sh
  mdadm --manage /dev/mdX --fail /dev/OLDPART
  mdadm --manage /dev/mdX --remove /dev/OLDPART
  mdadm --manage /dev/mdX --add /dev/NEWPART
  watch cat /proc/mdstat
  mdadm --detail /dev/mdX
  ```

  Replace the placeholders only with devices confirmed from the preceding
  checks; do not use `mdadm --create`, do not add a whole disk when the array
  uses partitions, and do not zero superblocks on an uncertain device. Repeat
  `--add` for each corresponding array member on the replacement disk, then
  wait for every rebuild to finish and verify all arrays are healthy.

  **Important limitation:** the installed mdadm event handler and once-a-minute
  health check are deliberately configured to alert and shut down on a failed
  or degraded array. Marking/removing a member can therefore shut the NAS down
  before the SSH procedure is complete; this guide is not a guaranteed
  live-repair workflow with that policy enabled. Do not assume the NAS will
  remain powered long enough to replace and rebuild a disk remotely.

- CUPS, Epson, and SANE are not installed by default. Install the desired
  packages when needed, for example:

  ```sh
  apk add cups cups-filters epson-inkjet-printer-escpr sane sane-backends
  ```

  The nasd-master web interface is not bundled.

## Building

If you want to tweak the converter you will need to roll your own ISO.

### Build requirements

- working Alpine Linux 3.25 system (bare metal or virtual) with
  - at least 2 virtual CPUs (the more the better)
  - at least 2 GB of RAM (the more the better)
  - at least 4 GB hard disk space (the more ... you got it by now, I guess)
  - SSD preferred but not required (it's your time after all)
  - working internet connection
- `git` installed on the Alpine Linux host

### Preparing for the build

#### As user `root`

1. Login to your Alpine box as user `root`
   - Use a disposable build VM if possible: `create_build_user.sh` runs
     `apk upgrade` and grants the `abuild` group passwordless unrestricted sudo
     on that build host. These permissions are not added to the ReadyNAS image.
     Something such as;

   - `qemu-img create -f qcow2 alpine.qcow2 16G`
   - `qemu-system-x86_64 -m 512 -nic user,hostfwd=tcp::2222-:22 -boot once=d -cdrom Downloads/alpine-standard-3.25.1-x86_64.iso -drive file=alpine.qcow2 -enable-kvm`
   - `vncviewer 127.0.0.1:5900`
   - `setup-alpine`
   - `ssh root@localhost -p 2222`
     
1. clone this repo, then navigate into it:

   `git clone https://github.com/HuwSy/readynas-alpine`

1. run the script to create the build user (optional if you already have one):

   `root_user/create_build_user.sh`

1. switch to the build user:

   `su - build`

#### As the build user

1. check out the repo again (yeah, I know ...), and navigate again

   `git clone https://github.com/HuwSy/readynas-alpine`

1. make necessary/intended changes to
   - `template/genapkovl.template`
   - `template/preseed.template`

   **Note:** For debugging have a look at the code sections marked with `!!! HINT !!!`

1. When done, run the script to generate the ISO

   ```bash
   cd build_user
   ./make_iso.sh
   ```

1. Sit back and wait for approx 15 minutes

The ISO uses the matching `3.25-stable` `aports` branch. The generated
`build_user/aports` working directory is ignored by git and is not updated
automatically once cloned; inspect it before removing or refreshing it.

## Submitting patches

All enhancements and improvements to this tool are very welcome!
So if you feel you can improve the general working, provide more functionality or fix some
bugs (hopefully not) feel free to submit a PR.

**Please note**

- base your PRs on the `develop` branch, **not "main"**
- sign your commits (`git commit -s`)
- provide some information about what your modifications do
