# marcstraube.common.multiplexer

Install and configure terminal multiplexers (tmux, zellij).

## Description

This role installs terminal multiplexers and deploys global system-wide
configurations. Per-user configuration supports the `_users` list pattern with
managed/initial/disabled modes.

- Install tmux and/or zellij (each individually toggleable)
- Deploy global configurations (`/etc/tmux.conf`, `/etc/zellij/config.kdl`)
- Per-user config deployment with config merge support
- Optional TPM (tmux Plugin Manager) clone for per-user tmux configs
- Skip config deployment per multiplexer (for environments with custom dotfiles)
- Start a tmux server per user with systemd, as a system service from boot or
  in the user's systemd instance (see [tmux Autostart](#tmux-autostart))

## Requirements

- ansible-core >= 2.19
- `git` on target hosts (only when TPM is enabled for a user)
- systemd (only for tmux autostart); the role installs `libpam-systemd` on
  Debian for users with `tmux_autostart: 'user'`

## Supported Platforms

| Platform                    | tmux | zellij | tmux socket activation |
|-----------------------------|------|--------|------------------------|
| Arch Linux                  | yes  | yes    | yes                    |
| Debian Trixie               | yes  | no     | yes                    |
| EL 9 (Rocky, Alma, RHEL)    | yes  | no     | no (tmux 3.2a)         |
| EL 10 (Rocky, Alma, RHEL)   | yes  | no     | yes                    |

Other distributions in the same os_family (EndeavourOS, Manjaro, Ubuntu, Mint,
Fedora) should work but are not actively tested. Use distro-specific vars
overrides if needed.

## Role Variables

### Role Control

| Variable               | Default | Description                    |
|------------------------|---------|--------------------------------|
| `multiplexer_enabled`  | `true`  | Enable the multiplexer role    |

### Multiplexers

| Variable                      | Default | Description                             |
|-------------------------------|---------|-----------------------------------------|
| `multiplexer_tmux_enabled`    | `true`  | Enable tmux terminal multiplexer        |
| `multiplexer_zellij_enabled`  | `false` | Enable zellij (Arch only)               |

### Configuration Management

| Variable                            | Default | Description                              |
|-------------------------------------|---------|------------------------------------------|
| `multiplexer_tmux_config_enabled`   | `true`  | Enable global tmux config deployment     |
| `multiplexer_zellij_config_enabled` | `true`  | Enable global zellij config deployment   |

### tmux Configuration

`multiplexer_tmux_config` dict with sensible defaults:

| Key                | Default            | Description                          |
|--------------------|--------------------|--------------------------------------|
| `prefix`           | `'C-a'`            | Prefix key                           |
| `mouse`            | `true`             | Enable mouse support                 |
| `base_index`       | `1`                | Start window numbering at            |
| `pane_base_index`  | `1`                | Start pane numbering at              |
| `history_limit`    | `10000`            | Scrollback buffer size               |
| `escape_time`      | `10`               | Escape time in ms                    |
| `default_terminal` | `'tmux-256color'`  | Terminal type                        |
| `renumber_windows` | `true`             | Renumber windows on close            |

### zellij Configuration

`multiplexer_zellij_config` dict with sensible defaults:

| Key                  | Default     | Description                |
|----------------------|-------------|----------------------------|
| `theme`              | `'default'` | Color theme                |
| `default_layout`     | `'default'` | Default layout             |
| `mouse_mode`         | `true`      | Enable mouse mode          |
| `simplified_ui`      | `false`     | Simplified UI              |
| `pane_frames`        | `true`      | Show pane frames           |
| `copy_on_select`     | `true`      | Copy on select             |
| `scrollback_editor`  | `''`        | External scrollback editor |

### Per-User Configuration

| Variable                          | Default     | Description                                  |
|-----------------------------------|-------------|----------------------------------------------|
| `multiplexer_users`               | `[]`        | Per-user multiplexer config entries          |
| `multiplexer_user_config_mode`    | `'initial'` | Default mode when user entry has no 'mode'   |
| `multiplexer_user_config_merge`   | `true`      | Default config_merge behavior                |
| `multiplexer_user_tpm_enabled`    | `false`     | Default TPM setting for per-user tmux config |
| `multiplexer_user_tmux_autostart` | `''`        | Default `tmux_autostart` of a user entry     |

User entry options:

| Key              | Description                                               |
|------------------|-----------------------------------------------------------|
| `username`       | System username (required)                                |
| `mode`           | `managed` / `initial` / `disabled`                        |
| `config_merge`   | Merge with global config (`true`) or standalone (`false`) |
| `tpm_enabled`    | Clone TPM and add run line to user tmux.conf              |
| `tmux_config`    | Per-user tmux config overrides                            |
| `zellij_config`  | Per-user zellij config overrides                          |

tmux autostart options of a user entry (`mode` does not apply to them; see
[tmux Autostart](#tmux-autostart)):

| Key                | Default                           | Description                                          |
|--------------------|-----------------------------------|------------------------------------------------------|
| `tmux_autostart`   | `multiplexer_user_tmux_autostart` | `''` (off), `'system'` or `'user'`                   |
| `tmux_session`     | see below                         | Session name (`system`) or socket name (`user`)      |
| `tmux_config_file` | `''`                              | Configuration file of this server (absolute path)    |
| `linger`           | `false`                           | With `user`: enable lingering, server starts at boot |

`tmux_session` defaults to the user name with `system` and to `'default'` with
`user`. Session and socket names may contain letters, digits, `_` and `-`. With
`system`, the user name is the instance name of `tmux-autostart@<user>.service` and the
default session name; set `tmux_session` for a user name with other
characters. `tmux_config_file` is passed as `-f`: the server reads only this
file, neither `/etc/tmux.conf` nor the user's own file (add `source-file`
lines to it for those). The path may not contain spaces, quotes or `%`.

## Tags

| Tag                     | Scope                           |
|-------------------------|---------------------------------|
| `multiplexer`           | All tasks                       |
| `multiplexer:install`   | Package installation            |
| `multiplexer:tmux`      | tmux configuration              |
| `multiplexer:zellij`    | zellij configuration            |
| `multiplexer:users`     | Per-user config deployment      |
| `multiplexer:autostart` | tmux servers started by systemd |

## Example Playbook

```yaml
- name: Include multiplexer role
  ansible.builtin.include_role:
    name: marcstraube.common.multiplexer
  tags:
    - multiplexer
  when: multiplexer_enabled | default(true) | bool
```

## Testing

```bash
cd roles/multiplexer
molecule test
```

Driver: `podman` | Platforms: Arch Linux, Debian Trixie, Rocky 9, Rocky 10

## Notes

Example inventory configuration:

```yaml
# Install tmux with custom prefix, skip zellij
multiplexer_enabled: true
multiplexer_zellij_enabled: false
multiplexer_tmux_config:
  prefix: 'C-b'
  mouse: true
  base_index: 1

# Per-user config with TPM
multiplexer_users:
  - username: 'johndoe'
    mode: 'managed'
    tpm_enabled: true
    tmux_config:
      prefix: 'C-a'
```

### tmux Autostart

A tmux server started by systemd is already running when the user attaches and
keeps its sessions when an SSH connection drops. Each user entry chooses one of
two scopes with `tmux_autostart`:

`system`:

- Units: `/etc/systemd/system/tmux-autostart@.service`, instance `tmux-autostart@<user>.service`
- Runs from boot, without a login
- Server: `tmux new-session -d -s <session>` as the user (`Type=forking`)
- Socket: the default socket, `/tmp/tmux-<uid>/default`
- Attach: `tmux attach -t <session>` (session = user name by default)
- Sessions: the one the unit creates, plus those of the configuration

`user`:

- Units: `/etc/systemd/user/tmux-autostart@.socket` and `tmux-autostart@.service`, instance
  `tmux-autostart@<session>` in the user's systemd instance
- Runs while the user's systemd instance runs: from the first login to the
  last logout, from boot to shutdown with `linger: true`
- Server: `tmux -L <session> -D` in `app-tmux.slice`, socket-activated (EL 9:
  started without socket activation)
- Socket: `/tmp/tmux-<uid>/<session>` (`default` unless `tmux_session` is set)
- Attach: `tmux -L <session> attach` (plain `tmux attach` for `default`)
- Sessions: those of the configuration file (`new-session -d …`); the server
  keeps running without sessions

The role enables the units without a running session: for `user` it writes the
links `systemctl --user enable` would write into
`~/.config/systemd/user/{sockets,default}.target.wants/`, as the user. When the
user's systemd instance already runs (logged in or lingering), the role reloads
it if a unit changed and starts the units; otherwise they start with the
instance. Lingering is only ever enabled, never disabled, since other roles or
the user may need it (`loginctl disable-linger <user>` by hand).

A different configuration per server goes into a drop-in with one
`Environment=` line: `/etc/systemd/system/tmux-autostart@<user>.service.d/ansible.conf`
for `system` (which also carries a `tmux_session` other than the user name) and
`~/.config/systemd/user/tmux-autostart@<session>.service.d/ansible.conf` for `user` (a
drop-in below `/etc/systemd/user` would apply to every user). The role writes it
while `tmux_config_file` is set and removes it otherwise.

The role never restarts a running server, because that ends all its sessions.
Changed settings apply at the next start of the server
(`systemctl restart tmux-autostart@<user>.service`, or
`systemctl --user restart tmux-autostart@<session>.service` as the user).

The role owns only what carries its name `tmux-autostart`:

- the template units `/etc/systemd/system/tmux-autostart@.service`,
  `/etc/systemd/user/tmux-autostart@.socket` and `tmux-autostart@.service`,
  recognised by a fixed comment line the role writes into them
- their instances, the enablement links that point at these template units,
  and the drop-ins `tmux-autostart@*.service.d/ansible.conf` with that line

Units written by hand, such as a `tmux@.service`, and a user's own links are
never stopped, disabled or removed. A file without the role's line at one of
the template paths stops the run with an error instead of being replaced.

Switching `tmux_autostart` off for a listed user stops and disables that
user's instances (also one under a `tmux_session` dropped in the same change)
and removes its drop-ins and links. A system instance of a user removed from
`multiplexer_users` is stopped and disabled too. In the user's systemd
instance, the role only sees the home directories of listed users: remove a
user from the list after switching `tmux_autostart` off, not in the same
change. Instances are disabled before their template unit goes; the template
units are removed once no listed user uses them.

Things to know about a server started by systemd:

- **Audit and locked accounts:** a `system` server runs without a PAM session
  (no `PAMName=`): no `pam_loginuid`, so the audit trail shows its processes
  without the user's login UID (`auid` unset), and no account check applies:
  a locked (`passwd -l`) or expired account keeps its server, which starts
  again at boot. Switch `tmux_autostart` off when locking an account. On hosts
  where every action must carry the login UID, use `user`: the user's systemd
  instance runs through the PAM stack `systemd-user`, including
  `pam_loginuid`.
- **Account lookup and network homes:** the `system` unit starts after
  `nss-user-lookup.target` and `remote-fs.target`, so accounts from LDAP or
  SSSD and home directories on network file systems are available.

- **Environment:** the server and every new pane inherit the environment of
  the unit, not of a login: no graphical session variables (`DISPLAY`,
  `WAYLAND_DISPLAY`), no `SSH_AUTH_SOCK` of a forwarded agent. With `system`
  there is also no `XDG_RUNTIME_DIR` and no user D-Bus; `systemd` sets `HOME`,
  `USER` and `SHELL`. A `user` server has the environment of the user's
  systemd instance (`systemctl --user show-environment`,
  `environment.d(5)`). tmux's `update-environment` refreshes the listed
  variables when a client attaches.
- **Logout:** a `system` server is independent of logins. A `user` server is
  not part of the login session, so `KillUserProcesses=yes` in `logind.conf`
  does not end it, but without lingering the user's systemd instance and the
  server with it stop after the last logout.
- **Closing the last window** ends a `system` server and its unit (inactive,
  not failed); the next role run (or `systemctl start tmux-autostart@<user>.service`)
  starts it again. A `user` server keeps
  running without sessions.
- **A server started by hand:** when the user already runs a tmux server on
  the socket the units would use (the default socket for `system`,
  `/tmp/tmux-<uid>/<session>` for `user`), the role enables the units but does
  not start them and prints a warning; starting them would take the socket
  from that server or create the session inside it. They start at the next
  boot (`system`) or the next start of the user's systemd instance (`user`), or
  with the next role run once the user ended that server.
- **`TMUX_TMPDIR`:** the units use the default socket directory `/tmp`; a
  `TMUX_TMPDIR` set in the user's shell makes `tmux` look elsewhere.
- **Home directory:** `user` links live in `~/.config/systemd/user`. A home
  directory that is not mounted at boot (encrypted, network) keeps a lingering
  instance from seeing them until it is.
- **EL 9:** tmux 3.2a there is built without systemd support, so the `user`
  scope runs the service without a socket unit; tmux creates the socket itself
  when the service starts.

Starting tmux automatically when a user logs in (an `exec tmux attach` in the
shell profile) is not part of the role; such a line belongs in the user's own
shell configuration.

**With mosh:** mosh (`openssh_tools_mosh_enabled` in
[`marcstraube.common.openssh`](https://github.com/marcstraube/ansible-collection-common/blob/main/roles/openssh/README.md))
keeps a connection across roaming and suspend; the systemd-started tmux server
keeps the session when the mosh client ends or the user switches devices.
Attach with `mosh <host> -- tmux attach -t <session>` (`system`) or
`mosh <host> -- tmux -L <session> attach` (`user`).

```yaml
multiplexer_users:
  # Server from boot, session 'main'
  - username: 'ops'
    mode: 'disabled'
    tmux_autostart: 'system'
    tmux_session: 'main'
  # Server in the user's systemd instance, from boot through lingering,
  # with sessions from its own configuration file
  - username: 'johndoe'
    tmux_autostart: 'user'
    linger: true
    tmux_config_file: '/home/johndoe/.config/tmux/server.conf'
```

## References

Related roles:

- [marcstraube.common.openssh](https://github.com/marcstraube/ansible-collection-common/blob/main/roles/openssh/README.md)
  — mosh for roaming connections to the tmux server
- [marcstraube.common.users](https://github.com/marcstraube/ansible-collection-common/blob/main/roles/users/README.md)
  — creates the user accounts the tmux servers run as

External:

- [tmux manual](https://man.openbsd.org/tmux)
- [tmux GitHub](https://github.com/tmux/tmux)
- [TPM — tmux Plugin Manager](https://github.com/tmux-plugins/tpm)
- [zellij documentation](https://zellij.dev/documentation/)
- [zellij GitHub](https://github.com/zellij-org/zellij)
- [zellij configuration reference](https://zellij.dev/documentation/configuration)
- [systemd.socket(5)](https://www.freedesktop.org/software/systemd/man/latest/systemd.socket.html)
- [systemd.special(7) — app.slice](https://www.freedesktop.org/software/systemd/man/latest/systemd.special.html)
- [loginctl(1) — enable-linger](https://www.freedesktop.org/software/systemd/man/latest/loginctl.html)

## License

MIT

## Author

Marc Straube
