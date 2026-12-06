# marcstraube.common.storage

Set up additional disks with LUKS2, btrfs, LVM or ext4, and install tools for
common filesystems.

## Description

The role sets up data disks on an installed system, end to end:

1. **Partition:** GPT with a single partition spanning the disk, labeled
   `storage-<name>`. The label is how the role finds the volume again.
2. **LUKS2** (optional): the container is created with a passphrase, which
   stays as the recovery key. The role then adds a random keyfile in a keyslot
   of its own (see [Encryption](#encryption)).
3. **Layout:**
   - `btrfs`: one btrfs filesystem with subvolumes, each mounted on its own
     path, optionally with a snapper config
   - `lvm`: an LVM volume group with one ext4 filesystem per logical volume
   - `ext4`: a single ext4 filesystem
4. **crypttab and fstab** entries by UUID; mount points are created, mounted,
   and get the configured owner, group and mode.

Existing volumes work as well: with `format: false` the role opens and mounts
what is there, adds the keyfile slot to an existing LUKS container, and
creates missing subvolumes or logical volumes. A subvolume that already has
a `.snapshots` subvolume, for example after the system was reinstalled, gets
its snapper config registered again; the old snapshots stay.

The role also installs tools for filesystems it does not set up itself: NTFS
(dual boot, external disks), exFAT and LVM. For VeraCrypt volumes, see
`marcstraube.desktop.security_apps`.

An installer role can run the role from a live medium against the new system
mounted below a chroot path, so a volume (for example `/home`) is in place
before the first boot (see [Installer Mode](#installer-mode)).

Other roles turn their data directories into BTRFS subvolumes through the
task file `subvolume.yml` of this role. It places the subvolume so that it
survives a snapper rollback and sets the NoCOW attribute (see
[Subvolumes for Other Roles](#subvolumes-for-other-roles)).

## Requirements

- ansible-core >= 2.19
- `community.general` collection (`parted`, `filesystem`, `lvg`, `lvol`,
  `crypttab`)
- `community.crypto` collection (`luks_device`)
- `ansible.posix` collection (`mount`)
- EL: EPEL enabled for `ntfs-3g`

## Supported Platforms

| Platform                  | Notes                                         |
| ------------------------- | --------------------------------------------- |
| Arch Linux                |                                               |
| Debian Trixie             |                                               |
| EL 9 (Rocky, Alma, RHEL)  | No `btrfs` layout (the kernel lacks btrfs)    |
| EL 10 (Rocky, Alma, RHEL) | No `btrfs` layout (the kernel lacks btrfs)    |

Other distributions in the same os_family (EndeavourOS, Manjaro, Ubuntu, Mint)
should work but are not actively tested. Fedora has its own vars file
(`vars/Fedora.yml`) because, unlike EL, its kernel ships btrfs; it is not
actively tested either. Use distro-specific vars overrides if needed.

## Role Variables

### Role Control

| Variable          | Default | Description             |
| ----------------- | ------- | ----------------------- |
| `storage_enabled` | `true`  | Enable the storage role |

### Volumes

| Variable          | Default | Description          |
| ----------------- | ------- | -------------------- |
| `storage_volumes` | `[]`    | Volumes to set up    |

Each volume:

| Key               | Required      | Description                                                                    |
| ----------------- | ------------- | ------------------------------------------------------------------------------ |
| `name`            | yes           | `[a-z0-9_-]+`; derives the partition label, mapper name and VG name            |
| `device`          | yes           | Disk (`/dev/disk/by-id/...`); with `format: false` also an existing partition  |
| `layout`          | yes           | `btrfs`, `lvm` or `ext4`                                                       |
| `format`          | no (`false`)  | Partition and format the device (see [Format Safety](#format-safety))          |
| `force`           | no (`false`)  | With `format`: wipe existing content                                           |
| `luks.enabled`    | no (`false`)  | Encrypt with LUKS2                                                             |
| `luks.passphrase` | with `format` | Recovery passphrase; also needed once to enroll the keyfile                    |
| `luks.name`       | no            | Mapper name (default `crypt_<name>`)                                           |
| `luks.options`    | no (`luks`)   | crypttab options, e.g. `luks,discard`                                          |
| `luks.keyslot`    | no (`1`)      | Keyslot for the keyfile; slot `0` holds the passphrase                         |
| `mount_options`   | no            | Mount options for all mount points of the volume                               |
| `subvolumes`      | `btrfs`       | List of subvolumes (below)                                                     |
| `vg_name`         | no            | Volume group name for `lvm` (default `vg_<name>`)                              |
| `logical_volumes` | `lvm`         | List of logical volumes (below)                                                |
| `path`            | `ext4`        | Mount path                                                                     |
| `owner`           | no            | Mount point owner for `ext4`                                                   |
| `group`           | no            | Mount point group for `ext4`                                                   |
| `mode`            | no            | Mount point mode for `ext4`                                                    |

btrfs subvolume (`subvolumes`):

| Key                | Required | Description                                                          |
| ------------------ | -------- | -------------------------------------------------------------------- |
| `name`             | yes      | Subvolume path below the top level, e.g. `@/data`                    |
| `path`             | yes      | Mount path                                                           |
| `owner`            | no       | Mount point owner                                                    |
| `group`            | no       | Mount point group                                                    |
| `mode`             | no       | Mount point mode                                                     |
| `mount_options`    | no       | Appended to the volume's `mount_options`                             |
| `snapper`          | no       | Create a snapper config for the subvolume                            |
| `snapper_config`   | no       | Config name (default: mount path without the leading `/`, `/` → `_`) |
| `snapper_settings` | no       | Merged over `storage_snapper_settings`                               |

LVM logical volume (`logical_volumes`):

| Key             | Required | Description                                |
| --------------- | -------- | ------------------------------------------ |
| `name`          | yes      | Logical volume name                        |
| `size`          | yes      | `lvcreate` size, e.g. `500g` or `100%FREE` |
| `path`          | yes      | Mount path                                 |
| `owner`         | no       | Mount point owner                          |
| `group`         | no       | Mount point group                          |
| `mode`          | no       | Mount point mode                           |
| `mount_options` | no       | Appended to the volume's `mount_options`   |

### Snapper

| Variable                   | Default                                  | Description                       |
| -------------------------- | ---------------------------------------- | --------------------------------- |
| `storage_snapper_settings` | hourly 5, daily 7, number limit 50       | Default snapper config settings   |

Keys are snapper config variables (`TIMELINE_CREATE`, `TIMELINE_LIMIT_DAILY`,
`NUMBER_LIMIT`, ...); see `defaults/main.yml` for the full default.

### Installer Mode

| Variable                 | Default | Description                                                  |
| ------------------------ | ------- | ------------------------------------------------------------ |
| `storage_installer_mode` | `false` | Operate on a new system mounted below `storage_chroot_path`  |
| `storage_chroot_path`    | `/mnt`  | Mount point of the new system in installer mode              |

In installer mode the role sets the fact `storage_installer_packages`: the
packages the new system needs for its volumes (see [Installer Mode](#installer-mode)).

### Filesystem Tools

| Variable                | Default | Description                                                         |
| ----------------------- | ------- | ------------------------------------------------------------------- |
| `storage_ntfs_enabled`  | `false` | `ntfs-3g`: NTFS tools; mounting uses the `ntfs3` kernel driver      |
| `storage_exfat_enabled` | `false` | `exfatprogs`: exFAT tools (USB sticks, SD cards)                    |
| `storage_lvm_enabled`   | `false` | `lvm2` without an `lvm` volume, e.g. to inspect existing disks      |

The toggles only install. `cryptsetup`, `parted`, `btrfs-progs`, `lvm2`,
`e2fsprogs` and `snapper` are installed when a volume needs them.

### Subvolumes for Other Roles

| Variable                     | Default | Description                                                             |
| ---------------------------- | ------- | ----------------------------------------------------------------------- |
| `storage_subvolumes_enabled` | `true`  | Create subvolumes and fstab entries; `false` keeps directory and NoCOW  |

Set `storage_subvolumes_enabled: false` on hosts whose subvolume layout and
fstab are managed by hand. The entry point then only creates a missing
directory and sets its NoCOW attribute. It is the only switch that stops the
entry point from writing fstab: `storage_enabled` does not apply to it,
because other roles call it.

Inputs of a call to `subvolume.yml`, passed with the `vars` of
`include_role`:

| Variable                   | Default | Description                                                                 |
| -------------------------- | ------- | --------------------------------------------------------------------------- |
| `storage_subvolume_path`   | `''`    | Directory to turn into a subvolume (required, absolute)                     |
| `storage_subvolume_owner`  | `''`    | Owner of a directory or subvolume the call creates                          |
| `storage_subvolume_group`  | `''`    | Group of a directory or subvolume the call creates                          |
| `storage_subvolume_mode`   | `''`    | Mode of a directory or subvolume the call creates (quoted octal string)     |
| `storage_subvolume_create` | `true`  | Turn the directory into a subvolume; `false` only ensures the directory     |
| `storage_subvolume_nested` | `false` | Nest the subvolume in place, also on the root filesystem (caches)           |
| `storage_subvolume_nocow`  | `false` | Set the NoCOW attribute (`chattr +C`) on the directory                      |
| `storage_subvolume_nosuid` | `true`  | Add `nosuid` to the fstab entry of a subvolume below the root container     |
| `storage_subvolume_nodev`  | `true`  | Add `nodev` to the fstab entry of a subvolume below the root container      |
| `storage_subvolume_noexec` | `false` | Add `noexec` to the fstab entry of a subvolume below the root container     |

The path must be absolute and free of `.` and `..` segments; trailing and
doubled slashes are removed. A path that goes into an fstab line (placement
below the root container) may only consist of `[A-Za-z0-9_.@+-]` segments;
any other path on btrfs is nested in place, and on other filesystems the
entry point does nothing.

`nosuid` and `nodev` suit plain data. Container data roots need
`storage_subvolume_nosuid: false` and `storage_subvolume_nodev: false`:
bind mounts and volumes below them inherit the options of the mount.

### Examples

#### Encrypted btrfs data disk with snapper

```yaml
storage_volumes:
  - name: 'data'
    device: '/dev/disk/by-id/nvme-Example_SSD_1TB_SERIAL'
    format: true
    luks:
      enabled: true
      passphrase: '{{ vault_storage_data_passphrase }}'
      options: 'luks,discard'
    layout: 'btrfs'
    mount_options: 'compress-force=zstd:3,ssd,nodev,nosuid'
    subvolumes:
      - name: '@/data'
        path: '/data'
        owner: 'johndoe'
        group: 'johndoe'
        mode: '0750'
        snapper: true
```

Moving `/home` to this disk later is one more entry, e.g. `name: '@/home'`,
`path: '/home'`, after copying the data over.

#### Encrypted LVM with ext4 for backups

```yaml
storage_volumes:
  - name: 'backup'
    device: '/dev/disk/by-id/ata-Example_HDD_2TB_SERIAL'
    format: true
    luks:
      enabled: true
      passphrase: '{{ vault_storage_backup_passphrase }}'
    layout: 'lvm'
    mount_options: 'nodev,nosuid,noexec'
    logical_volumes:
      - name: 'restic'
        size: '1t'
        path: '/srv/backup/restic'
        owner: 'root'
        group: 'root'
        mode: '0700'
      - name: 'archive'
        size: '100%FREE'
        path: '/srv/backup/archive'
```

#### Existing LUKS volume

```yaml
storage_volumes:
  - name: 'old'
    device: '/dev/disk/by-id/ata-Example_HDD_1TB_SERIAL-part1'
    luks:
      enabled: true
      passphrase: '{{ vault_storage_old_passphrase }}'
    layout: 'ext4'
    path: '/srv/old'
```

#### Subvolume for the data directory of another role

```yaml
- name: BTRFS | Create subvolume for the data directory
  ansible.builtin.include_role:
    name: marcstraube.common.storage
    tasks_from: subvolume.yml
    apply:
      tags:
        - docker
        - docker:install
  vars:
    storage_subvolume_path: '{{ docker_data_root }}'
    storage_subvolume_owner: 'root'
    storage_subvolume_group: 'docker'
    storage_subvolume_mode: '0710'
    storage_subvolume_nocow: true
```

The tasks of an included role carry no tags of their own: `apply` passes the
caller's tags on, so `--tags docker` runs them as well.

## Tags

| Tag               | Scope                                   |
| ----------------- | --------------------------------------- |
| `storage`         | All role tasks                          |
| `storage:install` | Package installation                    |
| `storage:volumes` | Partitions, LUKS, filesystems, mounts   |
| `storage:service` | snapper timers                          |

## Example Playbook

```yaml
- name: Storage
  hosts: all
  become: true
  tasks:
    - name: Include storage role
      ansible.builtin.include_role:
        name: marcstraube.common.storage
      tags: [storage]
      when: storage_enabled | default(true) | bool
```

## Testing

```bash
cd roles/storage
MOLECULE_PLATFORM_NAME=storage-archlinux molecule test -p storage-archlinux
```

Driver: `vagrant` | Platforms: Arch Linux, Debian Trixie, Rocky 9, Rocky 10

The scenario uses loop devices inside the VM: LUKS2 + btrfs + snapper (Arch,
Debian), LUKS2 + LVM + ext4, ext4 over an existing filesystem with `force`,
LUKS2 + ext4 in installer mode below a chroot directory, refusal of a
non-blank device without `force`, and rejection of btrfs on EL.

The `subvolume` scenario covers the entry point `subvolume.yml`:

```bash
cd roles/storage
MOLECULE_PLATFORM_NAME=storage-subvolume-archlinux \
  molecule test -s subvolume -p storage-subvolume-archlinux
```

Driver: `vagrant` | Platforms: Arch Linux

A loop-backed btrfs filesystem carries four roots the scenario chroots into:
a snapper snapshot (`@/.snapshots/1/snapshot`), a subvolume below the top
level (`@plain`), a deeper subvolume as an LXC guest on a btrfs host has it
(`images/101/subvol-101-disk-0`) and the top level itself. Inside a chroot the
mount table shows that root as `/`, so the entry point sees the layout of a
real system. Covered: placement below the container and at the top level with
their fstab entries (with and without `nosuid,nodev`), reuse of an existing
subvolume below the container without changing it, nested subvolumes on
another mount, on request, on a deeper root and on the top level, empty
directories that keep their owner and mode, a populated directory, symlinks
whose target keeps owner, mode and attributes, an fstab entry of someone else,
a subvolume nested in the root snapshot by an older role version, NoCOW only,
`storage_subvolumes_enabled: false`, a non-btrfs filesystem, a missing
parent, doubled and trailing slashes, check mode with the decision of each
case, a conflict below the container and invalid paths. A snapshot of the root
shows that the data stays out of it. The scenario runs on Arch Linux only; the
entry point has no distribution-specific code apart from the `btrfs-progs`
package, and EL kernels have no btrfs.

## Notes

### Encryption

- The passphrase is set when the container is created and stays in its
  keyslot as the recovery key.
- The role generates a random 4096-byte keyfile
  `/etc/cryptsetup-keys.d/<mapper name>.key` (root, `0400`) and adds it in a
  keyslot of its own, slot `1` unless `luks.keyslot` says otherwise; the
  passphrase is never written to disk.
- crypttab unlocks the volume with that keyfile at boot. The keyfile lives on
  the root filesystem, so it is only readable once that is unlocked; encrypt
  the root filesystem as well.
- Once the keyfile is enrolled, the role tests it on every run and needs the
  passphrase only to enroll a missing keyfile again.
- After the system was reinstalled, the keyfile is gone while its keyslot is
  still occupied. The role clears that slot with the passphrase and enrolls
  the new keyfile there, so the container keeps exactly two slots in use:
  the passphrase and the current keyfile.
- For a container not created by the role, pick a free `luks.keyslot`; the
  role clears the configured slot whenever its keyfile does not unlock.
- To revoke the keyfile, remove its keyslot
  (`cryptsetup luksRemoveKey --key-file <keyfile> <device>`) and delete the
  file; the passphrase keeps working.

### Format Safety

| `format` | `force` | Device state                       | Result                                     |
| -------- | ------- | ---------------------------------- | ------------------------------------------ |
| `false`  | –       | any                                | Never formats; opens and mounts content    |
| `true`   | `false` | blank                              | Partitions and formats                     |
| `true`   | `false` | filesystem, LUKS, LVM, partitions  | Fails and names what it found              |
| `true`   | `true`  | filesystem, LUKS, LVM, partitions  | Wipes all signatures, then formats         |
| `true`   | any     | already set up by this role        | Leaves it as it is                         |

The role also refuses to format a device that is mounted or has opened
children (LUKS, LVM, RAID). A volume set up by this role is recognized by its
partition label, so `format: true` can stay in the inventory.

### Installer Mode

With `storage_installer_mode: true` the role runs on a live medium (Arch ISO,
for example) against the new system mounted at `storage_chroot_path`:

- Partitioning, LUKS and filesystems are set up on the live system as usual.
- The keyfile goes to `<chroot>/etc/cryptsetup-keys.d/`, the crypttab entry to
  `<chroot>/etc/crypttab`; both refer to paths as the new system sees them.
- Mount points are mounted below the chroot path. The role does not write
  fstab there: the installer's fstab generation (`genfstab` on Arch) records
  the mounts along with the system's own.
- Packages are not installed; the live medium ships the tools. The role sets
  the fact `storage_installer_packages` with the packages the new system
  needs, and the installer installs them into the new system.
- snapper configs, snapper timers and the systemd reload are skipped. The
  installer runs the role again on the installed system after the first boot;
  that run finds the volume in place, applies the mount point ownership and
  adds snapper and the timers. It also rewrites the fstab entry in the role's
  own format once.
- The OS-specific variables come from the live medium, so it must share the
  os_family of the new system.
- `owner`, `group` and `mode` of mount points are not applied; the run on the
  installed system sets them once its users and groups exist.

An installer typically runs the role once in this mode after the base system
is installed into the chroot and before it generates fstab, and once more on
the installed system.

### Subvolumes for Other Roles

`subvolume.yml` turns one data directory of another role into a btrfs
subvolume, also for roles of other collections. Snapshots of a subvolume skip
the subvolumes below it, so container images, logs or databases stay out of
the snapshots of the filesystem they live on; the NoCOW attribute removes
the copy-on-write overhead of files that are rewritten in place.

The entry point does nothing when the filesystem holding the path is not
btrfs (EL kernels do not ship btrfs). On btrfs it decides by the state of the
directory:

| Directory                                   | Result                                                       |
| ------------------------------------------- | ------------------------------------------------------------ |
| missing or empty                            | Becomes a subvolume (placement below)                        |
| populated                                   | Left alone and reported; NoCOW is set                        |
| already a subvolume                         | Left alone; NoCOW is set                                     |
| symlink, file, mount point of another mount | Left alone                                                   |
| parent directory missing                    | Left alone                                                   |
| empty, with an unmounted entry in fstab     | Left alone and reported                                      |

Data is never moved and a populated directory is never converted, so
existing hosts keep their directories and subvolumes as they are.

Placement follows the rollback behavior of the mount that holds the path:

| Mount holding the path                     | Subvolume                                                           |
| ------------------------------------------ | ------------------------------------------------------------------- |
| `/`, root is a snapper snapshot            | Below the container of `.snapshots`, e.g. `@/var/lib/docker`, fstab |
| `/`, root is a top-level subvolume (`@`)   | At the top level, e.g. `/var/lib/docker`, fstab                     |
| `/`, root is the top level                 | Nested in place                                                     |
| `/`, root is a deeper subvolume            | Nested in place, reported (LXC on btrfs, nspawn, container images)  |
| `/` of a container guest                   | Nested in place, reported                                           |
| any other mount (`/home`, `/srv`, …)       | Nested in place                                                     |
| any, with `storage_subvolume_nested: true` | Nested in place                                                     |

With a snapper rollback layout the root filesystem is a snapshot such as
`@/.snapshots/<n>/snapshot`. A subvolume nested below `/` would live inside
that snapshot, stay behind on `snapper rollback` and leave an empty directory
on the restored system. Like the subvolumes of the openSUSE layout, the entry
point therefore creates it below the container that holds `.snapshots`, with
the same relative path, and mounts it through fstab. The container is derived
from the mounted root subvolume, not hard-coded as `@`; a root directly below
the top level gets its subvolumes at the top level. Only these two layouts
get fstab entries, with a container of at most one path segment. Any deeper
root, such as `/images/101/subvol-101-disk-0` of an LXC guest on a btrfs
host, and any container guest (`ansible_facts['virtualization_type']`) get a
nested subvolume and a report, so nothing is ever created in the host's
image store.

The fstab entry uses the UUID and the options of the live root mount without
`subvol=`/`subvolid=` and the security options, plus `nosuid` and `nodev`
(unless switched off) and `noexec` with `storage_subvolume_noexec`, for
example (the mount table names only `relatime` and `noatime`; when it shows
neither, the root runs with `strictatime`, which the entry is given as
well):

```text
UUID=<uuid> /var/lib/docker btrfs rw,noatime,compress=zstd:3,ssd,space_cache=v2,nosuid,nodev,subvol=/@/var/lib/docker 0 0
```

The top level (`subvolid=5`) is mounted below `/run` only for the creation.
Before fstab is written, the entry point checks every field of the line and
mounts the new subvolume once with exactly that source and those options; a
line that does not mount is never written. An existing subvolume at the
target is reused (for example after a rollback to a snapshot without the
fstab entry), anything else there stops the run without a change. The fstab
entry belongs to the root snapshot as well: after a rollback to a snapshot
older than the entry, the next run adds it again and mounts the existing
subvolume. If the top level or the new subvolume does not mount, the run stops
with a message naming `storage_subvolume_nested` (nest this path in place) and
`storage_subvolumes_enabled` (plain directories on this host).

Further rules:

- Owner, group and mode apply to a directory or subvolume the call creates.
  Without them, a subvolume replacing an empty directory keeps the directory's
  owner and mode, so they stay with the package or task that owns it; an
  existing directory is never changed.
- A new subvolume gets its owner, mode and NoCOW attribute before it appears
  at the path: below the top level mounted in a private directory in `/run`,
  or, nested in place, in a private directory (root, `0700`) inside the
  parent, from where a rename puts it on the path. The rename replaces an
  empty directory atomically and refuses anything else. A user who owns the
  parent (`~/.cache`) therefore cannot redirect the change to another file
  through a symlink; no file task of the entry point follows symlinks.
- With SELinux enabled (`ansible_facts['selinux']`), `restorecon` gives a new
  subvolume the policy label of its path; otherwise it would keep the label
  of the private directory it was made in.
- The NoCOW attribute applies to files created afterwards; existing files keep
  copy-on-write. NoCOW also disables btrfs checksums and compression for those
  files.
- An existing subvolume is recognized by its inode number (256), which needs
  no `btrfs-progs`. `btrfs-progs` is installed when a subvolume is created.
- All read-only probes run in check mode, so `--check` reports the subvolume,
  its placement and the fstab line a real run would create.
- A subvolume nested in the root snapshot, as earlier role versions created
  it, is reported; moving it below the container is a manual step, see
  [MIGRATION.md](https://github.com/marcstraube/ansible-collection-common/blob/main/MIGRATION.md).

To move a populated directory onto a subvolume, keep everything that writes
to it stopped until the data is back; a full role run would start the service
on the empty subvolume. For `docker`:

1. Stop the service and its socket:
   `systemctl stop docker.socket docker.service`.
2. Move the directory aside: `mv /var/lib/docker /var/lib/docker.old`.
3. Run only the install part of the role, which creates the subvolume
   without starting the service: `--tags docker:install`.
4. Copy the contents back:
   `cp -a --reflink=auto /var/lib/docker.old/. /var/lib/docker/`.
5. Start the service (`systemctl start docker.socket docker.service`) and
   check that it sees its data.
6. Only then remove the old directory.

The other roles work the same way with their `<role>:install` tag. `auditd`
refuses `systemctl stop`: use `service auditd stop` and
`service auditd start`. `podman` has no service: stop the containers with
`podman stop --all` and start them again at the end.

This does not work for a directory that holds subvolumes of its own:
`cp -a` turns them into plain directories, and btrfs snapshots are not
recursive. Check with `btrfs subvolume list -o /var/lib/docker` first. Docker
with the btrfs storage driver (`docker info --format '{{.Driver}}'` shows
`btrfs`) and podman with the btrfs driver keep every image layer as a
subvolume; export or re-pull the images, or switch to the `overlay2`/`overlay`
driver before the move.

### Other Notes

- Check mode works against existing volumes. For a volume that is not set up
  yet, it reports the partitioning and skips the rest, since the partition
  does not exist.
- Missing parent path components of a subvolume (`@` in `@/data`) are created
  as plain directories.
- The snapper timers (`snapper-timeline.timer`, `snapper-cleanup.timer`) serve
  all snapper configs on the host. The role enables them when it sets up a
  snapper config and leaves them alone otherwise.
- Logical volumes grow when their `size` is raised (`resizefs`); they never
  shrink.

## References

- [crypttab(5)](https://man.archlinux.org/man/crypttab.5) — keyfile lookup in `/etc/cryptsetup-keys.d/`
- [ArchWiki: dm-crypt/Encrypting a non-root file system](https://wiki.archlinux.org/title/Dm-crypt/Encrypting_a_non-root_file_system)
- [ArchWiki: Snapper](https://wiki.archlinux.org/title/Snapper)
- [btrfs(5): subvolumes and mount options](https://btrfs.readthedocs.io/en/latest/btrfs-man5.html)
- [btrfs-subvolume(8)](https://btrfs.readthedocs.io/en/latest/btrfs-subvolume.html)
- [chattr(1): `C` no copy-on-write](https://man7.org/linux/man-pages/man1/chattr.1.html)

## License

MIT

## Author

Marc Straube
