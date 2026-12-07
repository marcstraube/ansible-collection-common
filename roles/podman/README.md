# marcstraube.common.podman

Install and configure Podman container runtime with rootless support and Docker compatibility.

## Requirements

- ansible-core >= 2.19
- `kewlfft.aur` collection (for AUR packages on Arch Linux)

## Supported Platforms

| Platform                    | Notes |
|-----------------------------|-------|
| Arch Linux                  |       |
| Debian Trixie               |       |
| EL 9 (Rocky, Alma, RHEL)    |       |
| EL 10 (Rocky, Alma, RHEL)   |       |

Other distributions in the same os_family (EndeavourOS, Manjaro, Ubuntu, Mint,
Fedora) should work but are not actively tested. Use distro-specific vars
overrides if needed.

## Role Variables

### Role Control

| Variable         | Default | Description             |
|------------------|---------|-------------------------|
| `podman_enabled` | `true`  | Enable the podman role  |

### Installation

| Variable                 | Default             | Description                                             |
|--------------------------|---------------------|---------------------------------------------------------|
| `podman_compose_enabled` | `true`              | Install podman-compose                                  |
| `podman_docker_enabled`  | `true`              | Install podman-docker package                           |
| `podman_podlet_enabled`  | `false`             | Install podlet (generate Quadlet files from containers) |
| `podman_desktop_enabled` | `false`             | Install Podman Desktop GUI (Arch Linux only, AUR)       |
| `podman_tools`           | `[buildah, skopeo]` | Additional container tools                              |

### Docker Compatibility

| Variable                                 | Default | Description                                |
|------------------------------------------|---------|--------------------------------------------|
| `podman_docker_alias_enabled`            | `true`  | Enable docker/docker-compose shell aliases |
| `podman_docker_socket_symlink_enabled`   | `true`  | Enable docker.sock symlink                 |

### Rootless Configuration

| Variable                                  | Default | Description                                             |
|-------------------------------------------|---------|---------------------------------------------------------|
| `podman_rootless_users`                   | `[]`    | Users to configure for rootless podman                  |
| `podman_subid_count`                      | `65536` | Default subuid/subgid range size                        |
| `podman_rootless_btrfs_subvolume_enabled` | `true`  | NoCOW subvolume for `~/.local/share/containers` (BTRFS) |

On a BTRFS home the role turns `~/.local/share/containers` of every listed user
into its own subvolume with the NoCOW attribute, the same treatment
`podman_storage_root` gets. Both go through the shared entry point of
[`marcstraube.common.storage`](https://github.com/marcstraube/ansible-collection-common/blob/main/roles/storage/README.md):
on a root filesystem with a snapper rollback layout, `podman_storage_root`
becomes a subvolume below the snapshot container, mounted through fstab without
`nosuid` and `nodev` (container volumes and bind mounts inherit the mount
options), so it survives a rollback; the rootless storage stays nested in the
home. A nested subvolume is not part of snapshots of the home, so container
images and layers stay out of them, and NoCOW removes the copy-on-write overhead
from the overlay writes. As with `graphroot`, NoCOW disables BTRFS checksums for
these files.

The subvolume is created only when the directory is missing or empty. An
existing user with populated storage keeps a plain directory; to move such a
user onto a subvolume, run `podman system reset` as that user (or move the
directory aside, run the role, and move the contents back). Homes on other
filesystems are left as they are, and so is a user whose own
`~/.config/containers/storage.conf` points `graphroot` elsewhere; that layout
stays with the user.

With a custom `podman_storage_root` the role also writes
`~/.config/containers/storage.conf` for each listed user, see
[Storage](#storage-storageconf).

### Passwordless sudo

| Variable                     | Default | Description                                         |
|------------------------------|---------|-----------------------------------------------------|
| `podman_nopasswd_sudo_users` | `[]`    | Users allowed to run `sudo podman` without password |

Some tools call `sudo podman` non-interactively and stop at a password
prompt otherwise, for example minikube's podman driver. Listed users get
`NOPASSWD: /usr/bin/podman` in `/etc/sudoers.d/60-role-podman`, validated
with `visudo`. An empty list removes the file. The `NN-role-<role>` name
keeps the file in place when the `sudo` role purges unmanaged drop-ins.

> **Warning:** this grants effective root. podman can start privileged
> containers with host mounts, so every listed user can reach root. Prefer
> rootless podman (`podman_rootless_users`) where the tool supports it.

### Registries (registries.conf V2)

| Variable                    | Default                          | Description                          |
|-----------------------------|----------------------------------|--------------------------------------|
| `podman_registries_search`  | `[docker.io, quay.io, ghcr.io]`  | Unqualified search registries        |
| `podman_short_name_mode`    | `permissive`                     | Short-name resolution mode           |
| `podman_registries`         | `[]`                             | Registry configurations with mirrors |
| `podman_registries_blocked` | `[]`                             | Blocked registries                   |
| `podman_registries_auth`    | `[]`                             | Registry authentication credentials  |

### Storage (storage.conf)

| Variable                 | Default                       | Description                               |
|--------------------------|-------------------------------|-------------------------------------------|
| `podman_storage_driver`  | `overlay`                     | Storage driver (overlay, vfs, btrfs, zfs) |
| `podman_storage_root`    | `/var/lib/containers/storage` | Root storage location                     |
| `podman_storage_runroot` | `/run/containers/storage`     | Temporary storage location                |
| `podman_storage_options` | `{overlay: {mountopt: ...}}`  | Storage driver options                    |

How `graphroot` and `runroot` reach `/etc/containers/storage.conf` depends on
the podman version. Podman before 6 requires both keys once the file exists
and does not apply them to rootless users, so the role always writes them
there. Podman 6 applies a `graphroot` or `runroot` from the system file to
rootless users as well, so from podman 6 on the role writes them only when
they differ from the defaults above; podman then uses its built-in values for
root and the per-user paths for rootless users. With a custom
`podman_storage_root` the role writes
`~/.config/containers/storage.conf` for every user in `podman_rootless_users`,
pointing at `~/.local/share/containers/storage`. An existing per-user file is
never overwritten, so a user's own `graphroot` stays in place. Rootless users
outside that list, and every rootless user on a system with a custom
`podman_storage_runroot`, need their own `~/.config/containers/storage.conf`.

### Network

| Variable                      | Default        | Description                                           |
|-------------------------------|----------------|-------------------------------------------------------|
| `podman_network_backend`      | `netavark`     | Network backend (netavark, cni)                       |
| `podman_default_subnet`       | `10.88.0.0/16` | Default subnet                                        |
| `podman_firewall_driver`      | `firewalld`    | Firewall driver (firewalld, nftables, iptables, none) |
| `podman_rootless_network_cmd` | `pasta`        | Rootless network command (pasta, slirp4netns)         |

### Container Defaults

| Variable                      | Default         | Description                      |
|-------------------------------|-----------------|----------------------------------|
| `podman_runtime`              | `crun`          | OCI runtime (crun, runc)         |
| `podman_default_capabilities` | Podman defaults | Default container capabilities   |
| `podman_default_ulimits`      | `{nofile: ...}` | Default ulimits                  |
| `podman_default_pids_limit`   | `2048`          | PID limit per container          |
| `podman_log_driver`           | `journald`      | Container log driver             |
| `podman_userns_mode`          | `auto`          | User namespace mode (see below)  |
| `podman_label`                | `true`          | SELinux/MAC container separation |
| `podman_seccomp_enabled`      | `true`          | Enable seccomp profile           |

### User Namespace Modes (`podman_userns_mode`)

Controls UID/GID mapping between host and containers via `userns` in
`containers.conf`. Available modes:

| Mode      | Description                                                     |
|-----------|-----------------------------------------------------------------|
| `auto`    | Automatic UID remapping per container, best isolation (default) |
| `host`    | No remapping, container root = host root (or host user)         |
| `keep-id` | Map host UID into container (rootless only)                     |
| `nomap`   | Do not map additional UIDs into the user namespace              |

**When to override per container:** Some images (e.g., Uptime Kuma) run `chown`
in their entrypoint, which fails under `auto` because container root is mapped
to a high subuid on the host. These containers need `--userns=host` at runtime,
passed via Quadlet or `podman run`. The system-wide default should remain `auto`
for security — override only per container where required.

### Systemd Integration

| Variable                     | Default  | Description                 |
|------------------------------|----------|-----------------------------|
| `podman_socket_enabled`      | `true`   | Enable podman API socket    |
| `podman_auto_update_enabled` | `false`  | Enable auto-update timer    |
| `podman_prune_enabled`       | `false`  | Enable system prune timer   |
| `podman_prune_schedule`      | `weekly` | Prune schedule (OnCalendar) |

## Tags

| Tag                | Scope                          |
|--------------------|--------------------------------|
| `podman`           | All podman tasks               |
| `podman:install`   | Package installation and BTRFS |
| `podman:configure` | Configuration files            |
| `podman:rootless`  | Rootless user setup and BTRFS  |
| `podman:sudo`      | Passwordless sudo for podman   |
| `podman:service`   | Systemd services and timers    |

## Example Playbook

```yaml
- name: Configure podman
  hosts: all
  become: true
  tasks:
    - name: Include podman role
      ansible.builtin.include_role:
        name: marcstraube.common.podman
      tags:
        - podman
      when: podman_enabled | default(true) | bool
```

## Testing

```bash
cd roles/podman
molecule test
```

Driver: `podman` | Platforms: Arch Linux, Debian Trixie, Rocky 9, Rocky 10

## References

Related roles:

- [marcstraube.common.storage](https://github.com/marcstraube/ansible-collection-common/blob/main/roles/storage/README.md)
  — shared entry point for the storage subvolumes

External:

- [Podman](https://podman.io/) — daemonless container engine
- [Podman Documentation](https://docs.podman.io/) — official documentation and tutorials

## License

MIT

## Author

Marc Straube
