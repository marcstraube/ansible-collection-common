# marcstraube.common.openssh

Install and configure OpenSSH server and client with security-hardened defaults.

## Description

This role manages the OpenSSH server (`sshd`) and client configuration. It
writes `/etc/ssh/sshd_config` as a whole: all global settings of the role,
followed by `Include /etc/ssh/sshd_config.d/*.conf` as the last line. sshd
keeps the first value it reads for most keywords, so global lines in
drop-ins of the distribution, of installers or of other roles cannot change
the role's single-value settings; they add settings the role leaves unset. A
`Match` block in any drop-in still overrides the role's settings for the
connections it matches, `Match all` for every connection; the role warns
about drop-ins with `Match` blocks (see
[Match Blocks in Foreign Drop-ins](#match-blocks-in-foreign-drop-ins)). `Port`,
`ListenAddress`, `HostKey`, `HostCertificate`, `AcceptEnv`, `AllowUsers`,
`DenyUsers`, `AllowGroups` and `DenyGroups` add up over all files instead:
their values from any drop-in are added to the role's, and the role warns
about drop-ins that set them (see
[Drop-ins That Add Up](#drop-ins-that-add-up)). The role's `Match` blocks go to
`sshd_config.d/90-match.conf`. The rendered `sshd_config` is checked with
`sshd -t -f`, together with the drop-ins it includes, before it replaces the
active file; the previous file is kept as a backup next to it.

On Debian, `sshd_config` is managed by ucf. When a package upgrade brings a
new packaged version, keep the locally modified file at the ucf prompt (the
default answer), or run the role again right after the upgrade; otherwise
Debian's default configuration applies until the next run.

Host key types are configurable; algorithm lists (HostKeyAlgorithms,
CASignatureAlgorithms, PubkeyAcceptedAlgorithms) are auto-derived from the
selected key types via an algorithm map, or can be overridden explicitly.

## Requirements

- ansible-core >= 2.19
- Collections: `community.crypto`, `community.general`
- Optional: `ansible.posix` (for firewalld integration)

## Supported Platforms

| Platform                  | Notes                                    |
|---------------------------|------------------------------------------|
| Arch Linux                | OpenSSH 10.3p1, rolling, latest upstream |
| Debian Trixie             | OpenSSH 10.0p1, DSA removed              |
| EL 9 (Rocky, Alma, RHEL)  | OpenSSH 8.7p1, no penalty system         |
| EL 10 (Rocky, Alma, RHEL) | OpenSSH 9.9p1, full feature set          |

Other distributions in the same os_family (EndeavourOS, Manjaro, Ubuntu, Mint,
Fedora) should work but are not actively tested. Use distro-specific vars
overrides if needed.

### Version-Conditional Features

| Feature                 | Min Version | Rocky 9 | Rocky 10 | Debian | Arch |
|-------------------------|-------------|---------|----------|--------|------|
| RequiredRSASize         | 9.1         | no      | yes      | yes    | yes  |
| UnusedConnectionTimeout | 9.2         | no      | yes      | yes    | yes  |
| ChannelTimeout          | 9.7         | no      | yes      | yes    | yes  |
| PerSourcePenalties      | 9.8         | no      | yes      | yes    | yes  |
| PrintLastLog            | removed 9.8 | yes     | no       | no     | no   |

## Role Variables

All variables are defined in `defaults/main.yml` with secure defaults.

### Role Control

| Variable                  | Default | Description                          |
|---------------------------|---------|--------------------------------------|
| `openssh_enabled`         | `true`  | Enable the openssh role              |
| `openssh_service_enabled` | `true`  | Enable and start the openssh service |

### Network

| Variable                          | Default | Description                  |
|-----------------------------------|---------|------------------------------|
| `openssh_server_port`             | `22`    | Primary listen port          |
| `openssh_server_additional_ports` | `[]`    | Extra listen ports           |
| `openssh_server_address_family`   | `any`   | `any`, `inet`, `inet6`       |
| `openssh_server_listen_addresses` | `[]`    | Bind addresses (empty = all) |
| `openssh_server_tcp_keep_alive`   | `true`  | TCP keepalive                |

### Cryptography

| Variable                                 | Default          | Description                     |
|------------------------------------------|------------------|---------------------------------|
| `openssh_server_host_key_types`          | `[ed25519, rsa]` | Key types to generate           |
| `openssh_server_rsa_key_size`            | `4096`           | RSA key bits                    |
| `openssh_server_required_rsa_size`       | `3072`           | Min RSA size for clients (9.1+) |
| `openssh_server_kex_algorithms`          | hardened list    | KEX algorithms                  |
| `openssh_server_ciphers`                 | hardened list    | Ciphers                         |
| `openssh_server_macs`                    | hardened list    | MACs                            |
| `openssh_server_host_key_algorithms`     | `auto`           | `auto`, list, or `[]`           |
| `openssh_server_ca_signature_algorithms` | `auto`           | `auto`, list, or `[]`           |

### Authentication

| Variable                                      | Default     | Description                                       |
|-----------------------------------------------|-------------|---------------------------------------------------|
| `openssh_server_authentication_methods`       | `publickey` | Auth methods                                      |
| `openssh_server_permit_root_login`            | `no`        | Root login policy                                 |
| `openssh_server_password_authentication`      | `false`     | Password auth                                     |
| `openssh_server_pubkey_authentication`        | `true`      | Public key auth                                   |
| `openssh_server_use_pam`                      | `true`      | PAM integration                                   |
| `openssh_server_max_auth_tries`               | `3`         | Max auth attempts                                 |
| `openssh_server_authorized_keys_command`      | `''`        | Command that looks up authorized keys             |
| `openssh_server_authorized_keys_command_user` | `''`        | User the command runs as, required with a command |
| `openssh_server_userdb_authorized_keys`       | `false`     | Accept keys from systemd userdb (userdbctl)       |

The role always sets `AuthorizedKeysCommand` in `sshd_config`, ahead of the
drop-ins a distribution ships, such as systemd's `20-systemd-userdb.conf` on
Arch Linux, and sshd keeps the first value it reads. Without a command and
with userdb disabled the role writes `AuthorizedKeysCommand /usr/bin/true`
with `AuthorizedKeysCommandUser nobody`: the command returns no keys. sshd
accepts `none` there as well, but does not treat it as unset and logs an
error for every offered key that is not in an authorized keys file. With
userdb enabled, `userdbctl` runs as root and chains a configured command
after its own lookup.

The same holds for drop-ins written by installers: on a FreeIPA/SSSD client,
`ipa-client-install` writes `sshd_config.d/04-ipa.conf` with
`AuthorizedKeysCommand /usr/bin/sss_ssh_authorizedkeys`, which the role's
setting overrides. Set it in the inventory to keep the key lookup from IPA:

```yaml
openssh_server_authorized_keys_command: '/usr/bin/sss_ssh_authorizedkeys'
openssh_server_authorized_keys_command_user: 'nobody'
```

### Session and Logging

| Variable                         | Default                | Description                               |
|----------------------------------|------------------------|-------------------------------------------|
| `openssh_server_accept_env`      | distribution's         | Client environment variables (AcceptEnv)  |
| `openssh_server_syslog_facility` | `AUTH`, EL: `AUTHPRIV` | Syslog facility                           |
| `openssh_server_log_level`       | `VERBOSE`              | Log level                                 |

The defaults of `openssh_server_accept_env` and
`openssh_server_syslog_facility` are the values the distribution packages
ship: `LANG LC_* COLORTERM NO_COLOR` on Debian and no AcceptEnv elsewhere;
`AUTHPRIV` on EL, which rsyslog writes to `/var/log/secure`, and `AUTH` on
Arch Linux and Debian.

### Access Control

| Variable                      | Default | Description    |
|-------------------------------|---------|----------------|
| `openssh_server_allow_users`  | `[]`    | Allowed users  |
| `openssh_server_deny_users`   | `[]`    | Denied users   |
| `openssh_server_allow_groups` | `[]`    | Allowed groups |
| `openssh_server_deny_groups`  | `[]`    | Denied groups  |

### SFTP Chroot

| Variable                               | Default    | Description                 |
|----------------------------------------|------------|-----------------------------|
| `openssh_server_sftp_enabled`          | `true`     | Enable SFTP subsystem       |
| `openssh_server_sftp_chroot_enabled`   | `false`    | Enable SFTP chroot          |
| `openssh_server_sftp_chroot_directory` | `/home/%u` | Chroot directory            |
| `openssh_server_sftp_chroot_group`     | `sftponly` | Chroot group (auto-created) |

### Moduli Hardening

| Variable                               | Default | Description             |
|----------------------------------------|---------|-------------------------|
| `openssh_server_harden_moduli_enabled` | `true`  | Remove weak DH moduli   |
| `openssh_server_moduli_minimum_size`   | `3071`  | Minimum moduli bit size |

The filter keeps `/etc/ssh/moduli` untouched if no modulus of the minimum size
would remain, because an empty file makes sshd fall back to a built-in, smaller
group.

On Arch Linux the `openssh` package does not protect `/etc/ssh/moduli` and
restores the unfiltered file on every install or upgrade, including manual
ones. The role therefore installs a pacman hook
(`/etc/pacman.d/hooks/openssh-moduli.hook`) that runs
`/usr/local/sbin/openssh-moduli-filter` right after the transaction. New moduli
from upstream are kept, only the small ones are removed. Debian and Rocky Linux
keep the filtered file across upgrades on their own. With
`openssh_server_harden_moduli_enabled: false` the hook and script are removed.

### Penalty System (OpenSSH 9.8+)

| Variable                                   | Default | Description   |
|--------------------------------------------|---------|---------------|
| `openssh_server_per_source_penalties`      | `[]`    | Penalty rules |
| `openssh_server_per_source_net_block_size` | `''`    | CIDR grouping |

### Timeouts (OpenSSH 9.2+/9.7+)

| Variable                                   | Default | Description             |
|--------------------------------------------|---------|-------------------------|
| `openssh_server_unused_connection_timeout` | `''`    | Idle connection timeout |
| `openssh_server_channel_timeout`           | `''`    | Idle channel timeout    |

### Security Tools

| Variable                    | Default | Description              |
|-----------------------------|---------|--------------------------|
| `openssh_ssh_audit_enabled` | `true`  | Enable ssh-audit install |

### Client Configuration

| Variable                                  | Default                    | Description                        |
|-------------------------------------------|----------------------------|------------------------------------|
| `openssh_client_enabled`                  | `true`                     | Enable SSH client configuration    |
| `openssh_client_global_known_hosts`       | `/etc/ssh/ssh_known_hosts` | Global known hosts file            |
| `openssh_client_hash_known_hosts`         | `true`                     | Hash known hosts                   |
| `openssh_client_strict_host_key_checking` | `ask`                      | Strict host key checking           |
| `openssh_client_extra_config`             | `[]`                       | Extra lines for the `Host *` block |
| `openssh_client_hosts`                    | `[]`                       | System-wide `Host` blocks          |

`openssh_client_hosts` is written to `ssh_config.d/10-hosts.conf`, which is
read before the distribution and role defaults; ssh uses the first value it
reads, so these per-host settings win. The file is removed when the list is
empty. Each entry takes `name` (Host patterns, space-separated) and any of
`hostname`, `port`, `user`, `identity_file`, `identities_only`,
`identity_agent`, `proxy_jump`, plus a free-form `extra` list. `comment` (a
string or a list) is rendered as comment lines directly above the `Host` line:

```yaml
openssh_client_hosts:
  - name: 'deploy-target'
    comment: 'Deploy target, reached through the gateway'
    hostname: '10.0.0.5'
    user: 'deploy'
    identity_file: '~/.ssh/deploy_key'
    identities_only: true
    proxy_jump: 'gateway'
    extra:
      - 'ServerAliveInterval 30'
```

### Per-User Client Configuration

| Variable                          | Default   | Description                                    |
|-----------------------------------|-----------|------------------------------------------------|
| `openssh_client_users`            | `[]`      | Users receiving a block in `~/.ssh/config`     |
| `openssh_client_user_config_mode` | `initial` | Default mode: `managed`, `initial`, `disabled` |

The role owns only a marked block at the top of `~/.ssh/config`
(`# BEGIN/END ANSIBLE MANAGED — openssh client`); hosts added by hand outside
the block are kept in every mode. The block holds the user's `hosts` (same
keys as `openssh_client_hosts`) and always ends with a `Host *` section
carrying the user's `extra` lines, so global lines below the block keep
applying to all hosts. Because the block comes first, its values win over
manual entries for the same host.

- `managed` reconciles the block on every run.
- `initial` writes the block only when its marker is absent; a block edited
  by hand stays as it is.
- `disabled` skips the user.

A missing `~/.ssh` is created with mode `0700` and a new `~/.ssh/config` with
`0600`; existing modes are not changed.

When `openssh_client_users` is empty, it is derived from `users_list` entries
carrying an `ssh_client` attribute (system users excluded):

```yaml
users_list:
  - name: 'johndoe'
    ssh_client:
      mode: 'managed'
      hosts:
        - name: 'gateway'
          hostname: 'gw.example.com'
          identity_file: '~/.ssh/id_ed25519'
      extra:
        - 'AddKeysToAgent yes'
```

> **Deprecation:** deriving `openssh_client_users` from the `users_list`
> `ssh_client` attribute is deprecated and will be removed in v4.0.0. The role
> prints a warning while it derives users this way. From v4.0.0 an empty
> `openssh_client_users` means no users; set `openssh_client_users` explicitly.
> See #494.

### SSH Agent

| Variable                               | Default     | Description                                 |
|----------------------------------------|-------------|---------------------------------------------|
| `openssh_agent_global_service_enabled` | `false`     | Enable global ssh-agent service             |
| `openssh_askpass_enabled`              | `false`     | Enable SSH askpass program                  |
| `openssh_askpass`                      | `'default'` | Askpass program (see below)                 |
| `openssh_askpass_program`              | `''`        | `custom` only: path of the program          |
| `openssh_askpass_package`              | `''`        | `custom` only: package to install, optional |

With the global service enabled, `/etc/environment.d/40-ssh-agent.conf`
points `SSH_AUTH_SOCK` at `$XDG_RUNTIME_DIR/ssh-agent.socket` for every user
session, so `ssh` and tools that add keys to the agent (e.g. KeePassXC) find
it. A user-level export such as `50-gpg-ssh.conf` from
`marcstraube.common.gnupg` takes precedence. The file is removed when the
service is disabled. Debian and EL 9 ship the agent service as a static unit
that cannot be enabled, so the role neither enables it nor exports its socket
there; on Debian the agent's socket unit sets `SSH_AUTH_SOCK` itself.

ssh-agent runs the askpass program to confirm the use of a key added with a
confirmation constraint, as password managers such as KeePassXC do. Without
`SSH_ASKPASS` it uses its compiled-in default path, where only the
distribution's askpass installs its program. `openssh_askpass` selects the
program; every choice but `default` is exported as `SSH_ASKPASS` through
`/etc/environment.d/40-ssh-askpass.conf`, which is removed again for
`default` or with askpass disabled.

| Choice        | Package                | Arch Linux                      | Debian, EL                          |
|---------------|------------------------|---------------------------------|-------------------------------------|
| `default`     | distribution askpass   | compiled-in path                | compiled-in path                    |
| `lxqt`        | `lxqt-openssh-askpass` | `/usr/bin/lxqt-openssh-askpass` | `/usr/bin/lxqt-openssh-askpass`     |
| `ksshaskpass` | `ksshaskpass`          | `/usr/bin/ksshaskpass`          | `/usr/bin/ksshaskpass`              |
| `seahorse`    | `seahorse`             | `/usr/lib/seahorse/ssh-askpass` | `/usr/libexec/seahorse/ssh-askpass` |

The distribution askpass is `x11-ssh-askpass` (Arch Linux), `ssh-askpass`
(Debian) or `openssh-askpass` (EL); `ksshaskpass` on EL comes from EPEL.

`lxqt-openssh-askpass` has no EL package; the choice is a no-op there, use
`ksshaskpass`, `seahorse` or `custom` instead. `custom` takes any other
program: `openssh_askpass_program` is required, `openssh_askpass_package`
installs its package if set (or install it through `base_extra_packages` of
`marcstraube.common.base`). An unknown choice, `custom` without a program, or
a program with another choice fails the run.

```yaml
# Wayland-native askpass
openssh_askpass_enabled: true
openssh_askpass: 'lxqt'

# Any other askpass program
openssh_askpass_enabled: true
openssh_askpass: 'custom'
openssh_askpass_program: '/usr/bin/my-askpass'
openssh_askpass_package: 'my-askpass'
```

### Escape Hatch

| Variable                           | Default | Description                    |
|------------------------------------|---------|--------------------------------|
| `openssh_server_extra_sshd_config` | `[]`    | Extra global sshd_config lines |
| `openssh_server_match_blocks`      | `[]`    | Custom Match blocks            |

The extra lines go into the global part of `sshd_config`, after the session
settings and before the forwarding settings, so they win over the role's
forwarding, subsystem and logging settings. A `Match` line would capture
every setting after it and fails the run; use `openssh_server_match_blocks`
for Match blocks.

### Firewall

| Variable                    | Default  | Description            |
|-----------------------------|----------|------------------------|
| `openssh_firewalld_enabled` | `false`  | Enable firewalld rules |
| `openssh_firewalld_zone`    | `public` | Firewalld zone         |

### AppArmor

| Variable                   | Default | Description                         |
|----------------------------|---------|-------------------------------------|
| `openssh_apparmor_enabled` | `false` | Enable AppArmor profile enforcement |

### Optional SSH Client Tools

Additive tools that ship as separate packages but belong to the OpenSSH
workflow. All toggles default to `false`.

| Variable                            | Default       | Description                                  |
|-------------------------------------|---------------|----------------------------------------------|
| `openssh_tools_sshm_enabled`        | `false`       | sshm — TUI SSH connection manager (Arch/AUR) |
| `openssh_tools_mosh_enabled`        | `false`       | mosh — UDP mobile shell, survives roaming    |
| `openssh_tools_sshfs_enabled`       | `false`       | sshfs — mount remote filesystems over SFTP   |
| `openssh_tools_autossh_enabled`     | `false`       | autossh — auto-restart SSH sessions/tunnels  |
| `openssh_tools_mosh_udp_port_range` | `60000:61000` | UDP range mosh-server uses (opened in rule)  |

Distro availability:

| Tool      | Arch           | Debian | EL 9              | EL 10             |
|-----------|----------------|--------|-------------------|-------------------|
| `sshm`    | AUR (sshm-bin) | —      | —                 | —                 |
| `mosh`    | extra          | Main   | EPEL              | EPEL              |
| `sshfs`   | extra          | Main   | EPEL (fuse-sshfs) | EPEL (fuse-sshfs) |
| `autossh` | extra          | Main   | EPEL              | — (not packaged)  |

`sshm` is only packaged for Arch (via AUR); the toggle is a no-op on Debian
and EL. `autossh` is in EPEL 9 but not EPEL 10, so its toggle is a no-op on
EL 10. No-op tools are re-probed by the drift-detection workflow and restored
once packaged. When `openssh_tools_mosh_enabled` is `true` and firewalld is active,
the role opens `openssh_tools_mosh_udp_port_range` (UDP) in the configured
`openssh_firewalld_zone`.

`mosh` additionally requires a UTF-8 locale on the server, otherwise
`mosh-server` refuses to start. To propagate the client's locale, forward it
via sshd by adding `LANG` and `LC_*` to `openssh_server_accept_env` (the
Debian default already has them).
The other tools (`sshfs`, `autossh`, `sshm`) need no server-side configuration;
mount and tunnel definitions remain inventory-driven and out of role scope.

## Tags

| Tag                 | Scope                  |
|---------------------|------------------------|
| `openssh`           | All tasks              |
| `openssh:install`   | Package installation   |
| `openssh:hostkeys`  | Host key generation    |
| `openssh:configure` | Configuration + moduli |
| `openssh:client`    | Client config          |
| `openssh:tools`     | Optional client tools  |
| `openssh:service`   | Service management     |
| `openssh:firewall`  | Firewalld rules        |
| `openssh:apparmor`  | AppArmor enforcement   |

## Example Playbook

```yaml
- name: Include openssh role
  ansible.builtin.include_role:
    name: marcstraube.common.openssh
  tags:
    - openssh
  when: openssh_enabled | default(true) | bool
```

## Testing

```bash
cd roles/openssh
molecule test
molecule test -s authorized-keys-command
molecule test -s client
molecule test -s moduli
```

Driver: `podman` | Platforms: Arch Linux, Debian Trixie, Rocky 9, Rocky 10
(`authorized-keys-command`: Arch Linux only, the platform that ships systemd's
userdb drop-in by default)

## Notes

### Drop-ins That Add Up

sshd adds the values of `Port`, `ListenAddress`, `HostKey`,
`HostCertificate`, `AcceptEnv`, `AllowUsers`, `DenyUsers`, `AllowGroups`
and `DenyGroups` from all files to each other instead of keeping the first
one. A drop-in that sets them opens more ports or addresses, loads more host
keys, accepts more environment variables, or narrows or widens the role's
access lists. Before writing `sshd_config` the role reads every
`sshd_config.d/*.conf` except its own `90-match.conf`, symlinks included
(directories are left out), whoever wrote it
(installer, vendor, by hand, an earlier version of this role), and prints a
warning that names each file with the keywords it sets. The warning comes
before the validation of `sshd_config`, so it also shows when that fails.

- Only global lines count: keywords are case-insensitive and end at
  whitespace or `=`, comment lines are skipped, and a `Match` line starts a
  block that lasts to the end of its file, so keywords after it apply to the
  matched connections only. `Include` lines inside a drop-in are not
  followed.
- The role leaves the files unchanged. Remove the keywords from them, or set
  the values through the role's variables and delete the drop-in.
- A drop-in the role cannot read, including a broken symlink or one to a
  directory, fails the run with its path; sshd reads every file of the
  `Include` as root as well and rejects such a drop-in too.
- The drop-ins the distributions ship (Arch Linux `20-systemd-userdb.conf`
  and `99-archlinux.conf`, EL `50-redhat.conf` and on EL 10
  `40-redhat-crypto-policies.conf`) set none of these keywords and cause no
  warning.

### Match Blocks in Foreign Drop-ins

A `Match` block overrides the role's settings for the connections it
matches, `Match all` for every connection. A `PasswordAuthentication yes` or
`PermitRootLogin yes` inside such a block, left by an installer or written
by hand, applies while `sshd_config` shows the role's values. The role reads
the same drop-ins as for [Drop-ins That Add Up](#drop-ins-that-add-up) and
prints a warning that names each file containing a `Match` line with the
keywords set inside its `Match` blocks (or `no keywords`).

- Everything from the first `Match` line to the end of the file belongs to
  `Match` blocks. Keywords are case-insensitive and listed once each, in
  their first spelling; comment lines are skipped. `Include` lines inside a
  drop-in are not followed.
- The role leaves the files unchanged. Check the blocks, or move them into
  `openssh_server_match_blocks` and delete the drop-in.
- The role's own `Match` blocks live in `90-match.conf`, which the check
  leaves out.

### Drop-ins of Earlier Versions

Versions before this layout wrote the global settings to
`sshd_config.d/10-network.conf` … `85-logging.conf`. The role does not
remove these files and does not know their names; it does not clean up
leftovers of earlier versions. Those with additive keywords
(`10-network.conf` and `20-hostkeys.conf` always, `50-access.conf` and
`60-session.conf` depending on the inventory) get the warning of [Drop-ins That Add Up](#drop-ins-that-add-up) like any
other drop-in. They are read after the role's settings and override none of
them, but sshd adds up repeated keywords such as `Port`, `HostKey` or
`AllowUsers` from all files. Until they are removed, an `openssh_server_listen_addresses`,
`openssh_server_allow_*` or `openssh_server_deny_*` list emptied in the
inventory keeps the old limit from the leftover file, which can lock you out
(console or rescue access only). OpenSSH before 9.5 rejects the second
`Subsystem sftp` from the leftover `80-subsystems.conf`, so on such hosts
the validation of `sshd_config` fails until the files are gone.
[MIGRATION.md](https://github.com/marcstraube/ansible-collection-common/blob/main/MIGRATION.md)
has an example playbook that removes them and applies the role in one run,
without restarting sshd in between.

### rkhunter

rkhunter's `system_configs_ssh` test compares `PermitRootLogin` with its
`ALLOW_SSH_ROOT_USER`. On Arch Linux and Debian it reads `sshd_config`
alone, which holds the role's value. The EPEL package on EL also reads
`sshd_config.d/*` and uses the last `PermitRootLogin` line it finds,
including indented lines in `Match` blocks, while sshd uses the first one.
A foreign drop-in or a `Match` block in `openssh_server_match_blocks` that
sets `PermitRootLogin` makes rkhunter warn there, although `sshd -T` shows
the role's value.

### fail2ban Integration

SSH uses a built-in fail2ban filter. The `marcstraube.common.fail2ban` role
manages the sshd jail centrally via `fail2ban_sshd_enabled`. No fail2ban
configuration is needed in this role.

## References

- [OpenSSH](https://www.openssh.com/) — secure shell connectivity tools
- [sshd_config(5)](https://man.openbsd.org/sshd_config) — OpenSSH daemon configuration reference

## License

MIT

## Author

Marc Straube
