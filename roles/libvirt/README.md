# marcstraube.common.libvirt

Install libvirt with QEMU/KVM so the host can run local virtual machines.

## Description

Installs the libvirt daemon, QEMU/KVM and dnsmasq from the distribution
packages, enables the libvirt daemons and starts the `default` NAT network.
Users listed in `libvirt_users` join the `libvirt` group and manage the
system instance (`qemu:///system`) without root, for example as a Vagrant
provider through `vagrant-libvirt`.

The role is opt-in: `libvirt_enabled` defaults to `false`.

Daemons per platform:

- Arch Linux, Debian Trixie: the monolithic `libvirtd`
- EL 9, EL 10: the modular `virtqemud`, `virtnetworkd`, `virtnodedevd`,
  `virtnwfilterd`, `virtsecretd` and `virtstoraged`

Each daemon is managed through its `.socket`, `-ro.socket` and `-admin.socket`
units and its `.service` unit.

## Requirements

- ansible-core >= 2.19
- x86_64 host; hardware virtualization (Intel VT-x or AMD-V) enabled in the
  firmware for KVM acceleration

## Supported Platforms

| Platform                   | Notes |
|----------------------------|-------|
| Arch Linux                 |       |
| Debian Trixie              |       |
| EL 9 (Rocky, Alma, RHEL)   |       |
| EL 10 (Rocky, Alma, RHEL)  |       |

Other distributions in the same os_family (EndeavourOS, Manjaro, Ubuntu, Mint,
Fedora) should work but are not actively tested. Use distro-specific vars
overrides if needed.

## Role Variables

### Role Control

| Variable                  | Default | Description                          |
|---------------------------|---------|--------------------------------------|
| `libvirt_enabled`         | `false` | Enable the libvirt role              |
| `libvirt_service_enabled` | `true`  | Enable and start the libvirt service |

`libvirt_service_enabled: false` stops and disables the daemon sockets and
services; the default network is then left alone.

### Users

| Variable        | Default | Description                         |
|-----------------|---------|-------------------------------------|
| `libvirt_users` | `[]`    | Users to add to the `libvirt` group |

```yaml
libvirt_users:
  - 'johndoe'
```

Members of the `libvirt` group manage system VMs without root through the
polkit rule libvirt ships. A new membership takes effect at the next login.

### Default Network

| Variable                            | Default | Description                                          |
|-------------------------------------|---------|------------------------------------------------------|
| `libvirt_default_network_autostart` | `true`  | Start the `default` NAT network and enable autostart |

With `true`, the role defines the `default` network from the definition the
packages ship when it is missing, enables its autostart and starts it. With
`false`, it disables the autostart and stops the network; the definition is
kept.

### Storage

| Variable                   | Default                   | Description                                    |
|----------------------------|---------------------------|------------------------------------------------|
| `libvirt_images_dir`       | `/var/lib/libvirt/images` | Directory of the `default` storage pool        |
| `libvirt_images_dir_nocow` | `true`                    | Set the NoCOW attribute on the image directory |

The role does not define storage pools; `virt-manager`, `virt-install` and
`vagrant-libvirt` create the `default` pool on first use with
`/var/lib/libvirt/images` as its target. Set `libvirt_images_dir` only when the
pool of the system instance points elsewhere
(`sudo virsh -c qemu:///system pool-dumpxml default`). Only the system pool is
meant, never a per-user session pool: `virsh` without `-c` as a non-root user
may connect to the session instance, whose `default` pool lies in
`~/.local/share/libvirt/images`. On btrfs the directory becomes a subvolume
with the NoCOW attribute, see [BTRFS](#btrfs); `libvirt_images_dir_nocow:
false` keeps copy-on-write.

## Tags

| Tag                 | Scope                                 |
|---------------------|---------------------------------------|
| `libvirt`           | All tasks                             |
| `libvirt:install`   | Packages and the image directory      |
| `libvirt:configure` | `libvirt` group and user membership   |
| `libvirt:service`   | Daemon sockets and services           |
| `libvirt:network`   | Default NAT network                   |

## Example Playbook

```yaml
- name: Include libvirt role
  ansible.builtin.include_role:
    name: marcstraube.common.libvirt
  vars:
    libvirt_enabled: true
    libvirt_users:
      - 'johndoe'
  tags:
    - libvirt
```

## Testing

```bash
cd roles/libvirt
molecule test
```

Driver: `vagrant` | Platforms: Arch Linux, Debian Trixie, Rocky 9, Rocky 10

The test VMs have no nested virtualization; the scenario covers the packages,
the group membership, the daemon units, the default network and the image
directory, not running guests. The image directory keeps the owner and mode of
the packages; the box's root filesystem is not btrfs, so it stays a plain
directory without an fstab entry. On a btrfs root the scenario requires a NoCOW
subvolume, and with a snapper or `/@` root layout its fstab entry with
`nosuid,nodev,noexec`.

The `btrfs` scenario mounts a loop-backed btrfs filesystem on
`/var/lib/libvirt` before the packages are installed, so the image directory
is nested in place:

```bash
cd roles/libvirt
molecule test -s btrfs
```

Driver: `default` (Vagrant) | Platforms: Arch Linux

It checks that the empty image directory of the packages becomes a NoCOW
subvolume with the owner and mode of the packages and without an fstab entry,
and that a snapshot of `/var/lib/libvirt` leaves the images out; that a
directory holding an image stays a plain directory with its image and is
reported; that an empty custom image directory keeps its own owner and mode;
and that `libvirt_images_dir_nocow: false` creates the subvolume without
NoCOW. The placement below the snapper container with an fstab entry
is covered by the `subvolume` scenario of
[`marcstraube.common.storage`](https://github.com/marcstraube/ansible-collection-common/blob/main/roles/storage/README.md).

## Notes

### Firewall

libvirt creates the firewall rules of its own networks (NAT, DHCP and DNS for
guests) when a network starts; the role adds no rules. On Arch Linux the role
installs `nftables`, which libvirt prefers as firewall backend. On Debian and
EL the network driver package pulls in the backend. With firewalld, libvirt
places its bridges in the `libvirt` zone.

### Default Network Address

The `default` network uses `192.168.122.0/24`. When that subnet is already in
use on the host, starting the network fails; change the network with
`virsh net-edit default` or set `libvirt_default_network_autostart: false`.

### Kernel Upgrade

Starting the `default` network creates the `virbr0` bridge, which needs the
`bridge` kernel module. After an upgrade that replaced the running kernel
(Arch Linux removes the modules of the replaced kernel), the role defines
the network and enables its autostart but does not start it; the network
starts after the next reboot.

### BTRFS

On btrfs the role turns `libvirt_images_dir` into a subvolume with the NoCOW
attribute through the shared entry point of `marcstraube.common.storage`. A
subvolume keeps the VM images out of the snapshots of the filesystem it lives
on, and NoCOW avoids the fragmentation that copy-on-write causes in disk images
rewritten in place. NoCOW also disables btrfs checksums and compression for
these files.

libvirt changes the attribute of the pool directory only when it builds the
pool (`virsh pool-build`; `virt-manager`, `virt-install` and `vagrant-libvirt`
build the `default` pool when they create it): without
a `cow` feature or with `<cow state='no'/>` it sets NoCOW, with
`<cow state='yes'/>` it clears it. For a pool with `<cow state='yes'/>` set
`libvirt_images_dir_nocow: false`, otherwise the next run sets NoCOW again on
the directory. `false` never clears an attribute that is already set; run
`chattr -C` on the empty directory for that.

On a root filesystem with a snapper rollback layout the subvolume lies below
the snapshot container, so the images survive a rollback, and the role adds an
fstab entry for it with the options of the root mount plus
`nosuid,nodev,noexec`: QEMU reads and writes the images but never executes
them. `/var/lib/libvirt/images` gets the owner (`root:root`) and mode the
packages ship (`0755` on Arch Linux, `0711` on Debian, EL and Fedora). Another
`libvirt_images_dir` keeps the owner and mode of the empty directory it
replaces; a missing one is created by `root` with the mode the umask of the run
allows (`0755` with umask `022`). Set
`storage_subvolumes_enabled: false` to keep a plain directory and fstab
unchanged; the role then only sets NoCOW (unless
`libvirt_images_dir_nocow` is `false`).

The packages create the directory empty, so a new host gets the subvolume on
the first run. A directory that already holds images is left alone and
reported on every run; NoCOW is set but only applies to files created
afterwards. To move the images onto a subvolume:

1. Shut down the guests whose disks live in the directory
   (`virsh list --all`, `virsh shutdown <guest>`). Stopping `libvirtd` or
   `virtqemud` does not stop them: the units use `KillMode=process`, so the
   QEMU processes keep running with the images open.
2. Move the directory aside:
   `mv /var/lib/libvirt/images /var/lib/libvirt/images.old`.
3. Run the role (`--tags libvirt:install`); it creates the subvolume.
4. Copy the images back:
   `cp -a --sparse=always /var/lib/libvirt/images.old/. /var/lib/libvirt/images/`.
   btrfs refuses reflinks between copy-on-write and NoCOW files, so this is a
   full copy that needs free space for all images; the copies are NoCOW
   (with `libvirt_images_dir_nocow: true`).
5. Start the guests, check them, and only then remove
   `/var/lib/libvirt/images.old`.

EL kernels do not ship btrfs, so on EL the directory always stays as it is.
Fedora (untested) gets the subvolume as well; with SELinux enabled the entry
point relabels it with `restorecon`, which gives it the policy label of the
image directory (`virt_image_t`).

## References

Related roles:

- [marcstraube.common.storage](https://github.com/marcstraube/ansible-collection-common/blob/main/roles/storage/README.md)
  — shared entry point for the image directory subvolume

External:

- [libvirt](https://libvirt.org/) — virtualization API and daemons
- [libvirt daemons](https://libvirt.org/daemons.html) — monolithic and modular daemon modes
- [libvirt networking](https://wiki.libvirt.org/VirtualNetworking.html) — virtual networks and NAT
- [vagrant-libvirt](https://vagrant-libvirt.github.io/vagrant-libvirt/) — Vagrant provider for libvirt
- [Storage pool XML format](https://libvirt.org/formatstorage.html) — pool target and the `cow` feature

## License

MIT

## Author

Marc Straube
