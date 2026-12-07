# Migration Guide

Upgrade guide for users of `marcstraube.common`. Each release with
breaking changes adds a section here with before/after inventory
snippets. For the full list of changes per release, see
[CHANGELOG.md](CHANGELOG.md).

Following the [Keep a Changelog](https://keepachangelog.com/) convention,
the file always carries a persistent `## Unreleased` section at the top.
Breaking-change PRs append their entries under that section; the release
workflow dates it to `## v<X.Y.Z> - YYYY-MM-DD` at release time and
inserts a fresh empty `## Unreleased` above it. A release without
entries under `## Unreleased` gets no section of its own. Do not delete the
heading or rename it to a concrete version — the workflow handles that.

## Unreleased

## v3.3.0 - 2026-12-07

### `openssh` — the role writes `sshd_config` as a whole

The role now templates `/etc/ssh/sshd_config` (mode `0600`) with all of its
global settings, followed by `Include /etc/ssh/sshd_config.d/*.conf` as the
last line. The previous file is kept as a backup next to it
(`sshd_config.<number>.<date>~`), the reference for a rollback. The role no
longer writes `10-network.conf`, `15-authorized-keys.conf`,
`20-hostkeys.conf`, `30-crypto.conf`, `40-authentication.conf`,
`50-access.conf`, `60-session.conf`, `70-forwarding.conf`,
`80-subsystems.conf` and `85-logging.conf` in `sshd_config.d`; the `Match`
blocks stay in `sshd_config.d/90-match.conf`. Tools that read `sshd_config`
alone, such as rkhunter, now see the role's values.

sshd keeps the first value it reads for most keywords, so a global line in a
drop-in can no longer change a single-value setting of the role. A `Match`
block in any drop-in still overrides the role's settings for the
connections it matches, `Match all` (e.g. with `PasswordAuthentication yes`)
for every connection. It still adds settings the
role leaves unset, and `Port`, `ListenAddress`, `HostKey`, `HostCertificate`,
`AcceptEnv`, `AllowUsers`, `DenyUsers`, `AllowGroups` and `DenyGroups` add up
over all files: their values from any drop-in are added to the role's.
The role now warns about every drop-in in `sshd_config.d` it does not write
whose global lines set one of these keywords, naming the file and the
keywords; it leaves the files unchanged.

What changes on existing hosts:

- Any drop-in that sorted before the role's files and set one of the role's
  single-value settings (written by an installer such as cloud-init,
  `ipa-client-install` or realmd, by a vendor or by hand, e.g. `00-*.conf`
  to `09-*.conf`) used to win and is now overridden by the role.
- FreeIPA/SSSD clients: `ipa-client-install` writes `04-ipa.conf` with
  `AuthorizedKeysCommand /usr/bin/sss_ssh_authorizedkeys`,
  `AuthorizedKeysCommandUser nobody`, `ChallengeResponseAuthentication yes`
  (an alias of `KbdInteractiveAuthentication`), `GSSAPIAuthentication yes`,
  `PubkeyAuthentication yes`, `KerberosAuthentication no` and `UsePAM yes`.
  It sorted before `15-authorized-keys.conf` and `40-authentication.conf`,
  so SSSD looked up the users' public keys and keyboard-interactive logins
  were on. Now the role's `AuthorizedKeysCommand /usr/bin/true`, which
  returns no keys, and `KbdInteractiveAuthentication no` apply: keys stored
  in IPA are no longer accepted, and keyboard-interactive logins (password,
  OTP) are refused. `GSSAPIAuthentication yes` still applies, the role
  leaves it unset.
- EL: the package's `50-redhat.conf` sorted before `70-forwarding.conf`, so
  its `X11Forwarding yes` was effective instead of the role's
  `openssh_server_x11_forwarding` (default `false`). X11 forwarding is now
  off on EL unless the inventory enables it. `SyslogFacility AUTHPRIV` from
  the same file was effective as well: `openssh_server_syslog_facility` now
  defaults to `AUTHPRIV` on EL (`AUTH` elsewhere), so the facility stays the
  same unless the inventory sets it.
- Debian: `AcceptEnv LANG LC_* COLORTERM NO_COLOR` came from the packaged
  `sshd_config`; it is now the Debian default of the new variable
  `openssh_server_accept_env`.
- Changes made by hand in `sshd_config` are overwritten.
- `openssh_server_extra_sshd_config` is written into the global part of
  `sshd_config`; a `Match` line there now fails the run, use
  `openssh_server_match_blocks`. A string in `openssh_server_accept_env`
  fails the run as well, it takes a list.

#### Required action

- Before the upgrade, save the effective settings on each host and compare
  them after the run; only the changes above are expected:

  ```bash
  sshd -T > /root/sshd-T.before
  # after the run
  sshd -T | diff /root/sshd-T.before -
  ```

- Look for early drop-ins whose settings must stay effective
  (`grep -H . /etc/ssh/sshd_config.d/0*.conf`) and move their single-value
  settings into the inventory before the upgrade.
- FreeIPA/SSSD clients, before the upgrade:

  ```yaml
  openssh_server_authorized_keys_command: '/usr/bin/sss_ssh_authorizedkeys'
  openssh_server_authorized_keys_command_user: 'nobody'
  # only for keyboard-interactive logins (password, OTP); they also need
  # openssh_server_authentication_methods to allow keyboard-interactive,
  # the default 'publickey' refuses them
  openssh_server_kbd_interactive_authentication: true
  ```

  Check before and after the run:
  `sshd -T | grep -i -E 'authorizedkeyscommand|kbdinteractive'` must show the
  same values.
- Remove the drop-ins of the earlier versions in the same run that applies
  the new version. Hosts with OpenSSH before 9.5 (e.g. EL 9 hosts still on
  8.7p1, check with `ssh -V`) reject a second `Subsystem sftp` as already
  defined: there the leftover `80-subsystems.conf` makes the validation of
  the new `sshd_config` fail, and the run stops without changing the active
  file. The example playbook removes the files and then applies the role in
  one play, on all platforms alike. sshd is restarted once, by the role's
  handler at the end of the play, after the new `sshd_config` passed
  `sshd -t`. Keep the removal in `tasks` directly before the role: handlers
  notified in `pre_tasks` run before the role, and a restart between the
  removal and the new `sshd_config` starts sshd with the distribution's
  defaults only. If the role fails after the removal, the running sshd keeps
  its settings; fix the cause and run the playbook again before sshd is
  restarted. Do not run the example with `--force-handlers` or
  `force_handlers = true`: a failed role run would then still restart sshd,
  with the distribution's defaults only (e.g. port 22 instead of the
  configured port).

  ```yaml
  - name: Remove the sshd drop-ins of earlier openssh role versions
    hosts: all
    become: true
    tasks:
      - name: Remove the drop-ins the role no longer writes
        ansible.builtin.file:
          path: '/etc/ssh/sshd_config.d/{{ item }}'
          state: absent
        loop:
          - 10-network.conf
          - 15-authorized-keys.conf
          - 20-hostkeys.conf
          - 30-crypto.conf
          - 40-authentication.conf
          - 50-access.conf
          - 60-session.conf
          - 70-forwarding.conf
          - 80-subsystems.conf
          - 85-logging.conf
        notify: 'restart sshd'

      - name: Apply the openssh role
        ansible.builtin.import_role:
          name: marcstraube.common.openssh
  ```

  Limit the play to the hosts that run the role (`--limit` or `hosts:`).

  The role does not remove them. Like any other drop-in with these
  keywords, `10-network.conf`, `20-hostkeys.conf` and, depending on the
  inventory, `50-access.conf` and `60-session.conf` get the role's warning
  about drop-ins that add up; the role does not know them as files of
  earlier versions. They are read after the role's settings and override
  none of them, but their `Port`, `ListenAddress`, `HostKey`, `AllowUsers`,
  `DenyUsers`, `AllowGroups`, `DenyGroups` and `AcceptEnv` values add up
  with the role's. Until they are removed, sshd logs `Bind to port 22 ...
  failed: Address already in use` for the repeated port, a port, host key or
  user dropped from the inventory stays active, and the reverse: an
  `openssh_server_listen_addresses`, `openssh_server_allow_*` or
  `openssh_server_deny_*` list emptied in the inventory keeps the old limit
  from the leftover file. A narrowed listen address or allow list can then
  lock you out, leaving only console or rescue access. Remove the files
  before changing these lists.
- EL hosts that need X11 forwarding: set
  `openssh_server_x11_forwarding: true`.
- Settings made by hand in `sshd_config`: move them to
  `openssh_server_extra_sshd_config` or, for settings the role leaves unset,
  to a drop-in in `sshd_config.d`. The backup of the previous file shows
  what was there.

### `aide`, `auditd`, `clamav`, `docker`, `fail2ban`, `podman` — data subvolumes survive a snapper rollback

These roles now create the subvolume for their data directory through the
shared entry point of `storage` (`tasks_from: subvolume.yml`). Earlier
versions ran `btrfs subvolume create` on the mounted path. With a snapper
rollback layout the root filesystem is a snapshot such as
`@/.snapshots/<n>/snapshot`, so the subvolume ended up inside that snapshot:
on `snapper rollback` it stays behind with the old snapshot, and the
directory is empty on the restored system.

A new subvolume on the root filesystem is now created below the container of
the snapshots with the same relative path (`@/var/lib/docker`), at the top
level when the root is a subvolume directly below it (`/@`), and mounted
through fstab with the options of the root mount plus `nosuid,nodev`
(`noexec` for `aide`, `auditd`, `clamav` and `fail2ban`; neither `nosuid` nor
`nodev` for `docker` and `podman`, whose bind mounts and volumes inherit the
options). Paths on other mounts, a deeper root subvolume (LXC, nspawn) and
container guests keep a nested subvolume, and the `~/.cache` subvolume of
`users` and the rootless storage of `podman` stay nested in the home.

#### Required action

- None on hosts without btrfs, and none for directories that are not a
  subvolume yet: a populated directory is never converted.
- A subvolume created by an earlier version inside the root snapshot keeps
  working, and the role reports it on every run. Move it once by hand.

  First check that the subvolume holds no subvolumes of its own: btrfs
  snapshots are not recursive, so nested subvolumes would arrive as empty
  directories. `btrfs subvolume list -o /var/lib/docker` must print nothing.
  Docker with the btrfs storage driver (`docker info --format
  '{{.Driver}}'` shows `btrfs`) and podman with the btrfs driver keep every
  image layer as a subvolume; for them the steps below do not apply. Export
  the data or re-pull the images, or switch to the `overlay2`/`overlay`
  driver first.

  For `docker` (the other roles work the same way with their directory:
  `aide` `/var/lib/aide`, `auditd` `/var/log/audit`, `clamav`
  `/var/lib/clamav`, `fail2ban` `/var/lib/fail2ban`, `podman`
  `/var/lib/containers/storage`). Stop what writes to it: `auditd` refuses
  `systemctl stop` (`RefuseManualStop=yes`), use `service auditd stop` or
  `auditctl --signal stop`; `podman` has no service, stop all containers
  with `podman stop --all` (and the `podman.socket` if used).

  ```bash
  systemctl stop docker.socket docker.service
  mv /var/lib/docker /var/lib/docker.old
  # Snapshot the old subvolume below the container; no data is copied
  mount -o subvolid=5 UUID=$(findmnt -n -o UUID /) /mnt
  findmnt -n -o FSROOT /    # e.g. /@/.snapshots/1/snapshot: container /@
  mkdir -p /mnt/@/var/lib
  btrfs subvolume snapshot /var/lib/docker.old /mnt/@/var/lib/docker
  umount /mnt
  ```

  Then run only the install part of the role (`--tags docker:install`), which
  does not start the service: it finds the subvolume below the container,
  writes the fstab entry and mounts it. Start the service
  (`systemctl start docker.socket docker.service`; `service auditd start`;
  `podman start <container>` for each stopped container) and check that it
  sees its data (`findmnt /var/lib/docker`, images and
  containers listed) before you delete the old subvolume with
  `btrfs subvolume delete /var/lib/docker.old`.
  With a plain subvolume as root (`/@`), the container is the top level:
  snapshot to `/mnt/var/lib/docker` instead.
- Hosts whose subvolume layout and fstab are managed by hand set
  `storage_subvolumes_enabled: false`; the roles then only create the
  directory and set NoCOW.

### `package_management` — the AUR clone directories belong to aur_builder only

The paru and yay clone directories and the paru `path` PKGBUILD repositories
used to be owned by `aur_builder` and the group `aur_shared_group`
(`aur_shared`) with mode `2775`, so every member of the group could create,
rename and delete entries in their top directories. The wrappers have run
every manual paru and yay call as `aur_builder` for a while, so the group
granted nothing a user needed any more, only the write access that let each
member swap a package directory that is later built and installed as root.

The role now gives these trees to user and group `aur_builder` with mode
`0755` and no SGID bit, and removes group write access and the SGID bit from
existing entries. The next run converts an existing tree and reports it as
changed. The role no longer creates the group, no longer adds
`aur_shared_users` (by default the `wheel` members of `users_list`) to it and
no longer writes `buildDir` into their yay `config.json`; the yay wrapper
passes `--builddir` itself. `aur_shared_group` and `aur_shared_users` are
deprecated, have no effect and will be removed in the next major version;
the role warns while either is set.

#### Required action

Optionally, review the tree before the converting run: until now every group
member could swap a package directory, and the run hands everything to
`aur_builder` as it is. List the entries of other owners, for example
`find <paru_clone_dir> -maxdepth 2 ! -user aur_builder`, or empty the clone
directory so the next build fetches its sources fresh.

Make manual changes in the clone directories and `path` repositories as
`aur_builder`, for example `sudo -u aur_builder git -C <path> pull <remote>`;
login users can no longer write there. `paru` and `yay` through the wrappers
work as before.

Remove `aur_shared_group` and `aur_shared_users` from the inventory. The role
leaves the group and its memberships in place; remove it once the converting
run is through:

```bash
groupdel <aur_shared_group>   # default: aur_shared
```

A `buildDir` that earlier runs wrote into a login user's
`~/.config/yay/config.json` stays and does no harm.

## v3.2.7 - 2026-12-03

### `clamav` — clamd listens on `clamav_socket` on Arch Linux and Debian

On Arch Linux and Debian clamd is started through the packaged socket unit
`clamav-daemon.socket`, which listens on `/run/clamav/clamd.ctl`; clamd then
ignores `LocalSocket` from `clamd.conf`, so `clamav_socket` (default
`/run/clamav/clamd.sock`) never existed and clients configured with it, such
as rspamd, could not reach clamd. The role now deploys the drop-in
`/etc/systemd/system/clamav-daemon.socket.d/10-listen.conf`, and the socket
unit listens on `clamav_socket` (plus `clamav_tcp_addr`:`clamav_tcp_socket`
when set) with `clamav_socket_mode` and the clamav group or
`clamav_socket_group`.

#### Required action

- Clients that connect to `/run/clamav/clamd.ctl` lose the socket: point them
  to `clamav_socket`, or set `clamav_socket: '/run/clamav/clamd.ctl'`.
- `clamav_tcp_socket` had no effect on Arch Linux and Debian so far. When it
  is set, clamd now listens on `clamav_tcp_addr`:`clamav_tcp_socket`: check
  the bind address and `clamav_firewalld_enabled` before the update.
- With `clamav_daemon_enabled: false` the socket unit is now stopped and
  disabled as well.
- The socket mode changes from the unit default `0666` to
  `clamav_socket_mode` (`0660`): users of the socket need the clamav group or
  `clamav_socket_group` (`clamav_postfix_integration_enabled` and
  `clamav_rspamd_integration_enabled` add postfix and rspamd).

## v3.2.6 - 2026-12-03

### `apparmor` — no profile is enforced by default

`apparmor_enforce_profiles` now defaults to `[]`; it was `['/usr/bin/man']`.
On Arch Linux the role copied the upstream extra profile `usr.bin.man` to
`/etc/apparmor.d/` and enforced it, which stops `man` from reading
`/etc/man_db.conf` and breaks every `man` call.

#### Required action

- Arch Linux hosts that already ran the role keep the copied profile in
  enforce mode. Disable it once by hand with
  `aa-disable /etc/apparmor.d/usr.bin.man`, or list it in the Arch-only
  host or group vars for one run:

  ```yaml
  apparmor_disable_profiles:
    - '/usr/bin/man'
  ```

  The role only disables a loaded profile. On a host where AppArmor is not
  active yet, delete `/etc/apparmor.d/usr.bin.man` instead.
- Debian hosts need no action: the role never copied `usr.bin.man` there,
  man-db ships its own maintained profile. Do not disable it.
- To keep enforcing a profile, list it in `apparmor_enforce_profiles` in the
  inventory.

## v3.2.5 - 2026-11-26

### `aide` — changes no longer fail `aide-check.service`

`aide-check.sh` exits with the exit code of `aide --check`. Exit codes 1 to 7
report changes, which is the normal result after package updates, but they used
to leave `aide-check.service` failed; errors of AIDE itself (14 and above, e.g.
a missing database) were mailed as changes. Now:

- Changes (exit codes 1 to 7) count as success of the unit
  (`SuccessExitStatus=1 2 3 4 5 6 7`). Only errors of AIDE and of the script
  fail it.
- The change mail subject is now `<aide_email_subject>: changes detected on <host>`,
  with the default `[AIDE] File Integrity Check Report: changes detected on <host>`.
  It was `AIDE Alert: File system changes detected on <host>`. Errors get their
  own mail, `AIDE Error: integrity check failed on <host> (exit code <N>)`.
- With `aide_email_enabled: true`, a missing or failing mail(1) now fails the unit
  with exit code 70. It used to be skipped without a notice.

#### Required action

- Monitoring that watched for a failed `aide-check.service` to learn about
  changes no longer sees them. Enable the mail, or watch the journal for the
  line `AIDE detected changes! Exit code: <N>` or the reports in `aide_log_dir`
  (default `/var/log/aide`).
- Mail filters on the old subject: adjust them, or set `aide_email_subject`.
- Hosts with `aide_email_enabled: true` need mail(1) and a working MTA; the role
  installs neither.

### `rkhunter` — warnings no longer fail `rkhunter-check.service`

`rkhunter-check.service` used to end as failed whenever rkhunter exited with 1,
which it does for warnings. Warnings now count as success of the unit
(`SuccessExitStatus=1`); rkhunter reports them itself. The unit fails with exit
code 2 when the check itself fails: a configuration error, or a run that exits
with 1 without completing the scan (a database file replaced by a link, missing
file properties, a lock timeout).

`rkhunter_allow_ssh_prot_v1` now defaults to `2` instead of `0`: no warning for
an `sshd_config` without the `Protocol` option, which OpenSSH 7.6 and later no
longer has. An explicit `Protocol 2` line now warns.

The generated `rkhunter.conf` gains the scripts and hidden files of the
distribution (`SCRIPTWHITELIST`, `ALLOWHIDDENFILE`) and the new SSH default, so
the first run of the role changes it on every host and runs
`rkhunter --propupd`. On EL the role now also installs `file`, without which
rkhunter skipped the script and hidden file checks; expect new warnings there.

#### Required action

- Monitoring that relied on a failed `rkhunter-check.service` for warnings
  misses them now. Set `rkhunter_mail_on_warning`, or watch syslog
  (`rkhunter_syslog_facility`, default `authpriv.warning`), the journal of
  `rkhunter-check.service` or `/var/log/rkhunter.log`. A failed unit now means
  the check did not run to completion.
- `--propupd` accepts the current file properties as the new baseline. Review
  the open warnings of the last scan (`/var/log/rkhunter.log`) before the
  rollout, so a changed file is not accepted unseen.
- Hosts whose `sshd_config` sets `Protocol 2`: remove the line (OpenSSH ignores
  it) or set `rkhunter_allow_ssh_prot_v1: 0`.

## v3.0.0 - 2026-10-19

### `firejail` — the cleanup path is gone

With `firejail_enabled: false` the role used to run cleanup tasks: it removed
the firecfg symlinks, the pacman hook, `globals.local`, the role-managed
profile overrides and, with `firejail_remove_package: true`, the package. That
path was added in 2.x together with the default change to `false`, to migrate
hosts that had received firejail while the role was enabled by default.

The role now behaves like every other role: with `firejail_enabled: false` it is
skipped. `firejail_remove_package` and the `firejail:cleanup` tag are gone.

#### Required action

None for hosts that never had firejail, and none for hosts with
`firejail_enabled: true`.

A host that still carries a firejail setup from the enabled-by-default era and
has not run a 2.x release with `firejail_enabled: false` since cleans up by hand,
in this order:

```bash
firecfg --clean                      # first: the /usr/local/bin symlinks
rm -f /etc/pacman.d/hooks/firejail-firecfg.hook   # Arch Linux
rm -f /etc/firejail/globals.local /etc/firejail/<app>.local   # the overrides the role deployed
pacman -Rns firejail                 # or apt purge / dnf remove
```

The firecfg symlinks in `/usr/local/bin` take precedence over `/usr/bin`.
Removing the package while they exist leaves every wrapped program unable to
start, so `firecfg --clean` has to come first.

### `podman` — `podman_storage_rootless` removed

`/etc/containers/storage.conf` set both `graphroot` and
`rootless_storage_path`. Current podman treats `rootless_storage_path` as
deprecated and, when both keys are present, uses `graphroot` for rootless users
as well:

```text
level=warning msg="Both rootless_storage_path and graphroot are set, using graphroot setting only,
  rootless_storage_path is deprecated and should be removed from the config"
Error: creating runtime static files directory "/var/lib/containers/storage/libpod": mkdir /var/lib/containers/storage: permission denied
```

Every rootless `podman pull` by a service user then failed. The role no longer
writes `rootless_storage_path`, and `podman_storage_rootless` is gone. From
podman 6 on the system file sets `graphroot` and `runroot` only when they
differ from the podman defaults, so rootless users get
`$HOME/.local/share/containers/storage`; podman before 6 still gets both keys,
which it requires and does not apply to rootless users. With a custom
`podman_storage_root` the role writes `~/.config/containers/storage.conf` for
the users in `podman_rootless_users`.

#### Required action

Remove `podman_storage_rootless` from the inventory. A rootless storage
location other than the podman default is no longer configurable through the
role; set `graphroot` in the user's own `~/.config/containers/storage.conf` for
that. The role never overwrites an existing per-user file.

### `ansible` — the role is now `ansible_tools`

The role that installs Ansible, Molecule and the linters was named `ansible`,
but every variable it defines carries the prefix `ansible_tools_`
(`ansible_tools_enabled`, `ansible_tools_molecule_enabled`, ...), because
`ansible_` is the namespace Ansible reserves for connection variables and
facts. With name and prefix apart, the `<role>_enabled` convention did not
hold: `playbooks/tasks/base_system.yml` gated the import on `ansible_enabled`,
a variable the role never defines.

The role is renamed to `ansible_tools`. Its variables and the `ansible-tools`
tag keep their names. `base_system.yml` imports
`marcstraube.common.ansible_tools` gated on `ansible_tools_enabled | bool`.

#### Required action

Replace references to the old role name:

```yaml
# Before
- name: Include ansible role
  ansible.builtin.include_role:
    name: marcstraube.common.ansible

# After
- name: Include ansible_tools role
  ansible.builtin.include_role:
    name: marcstraube.common.ansible_tools
```

Inventories that set `ansible_enabled` to switch the import off move to
`ansible_tools_enabled`; `ansible_enabled` is no longer read anywhere.

### `php` — PHP errors now have a defined log destination

`log_errors` was already `On`, but the role never wrote an `error_log`
directive, so where those errors ended up — if anywhere — depended on the
distribution's own `php.ini`. On the RHEL family that ships commented out, and
FPM discards worker output unless `catch_workers_output` is enabled, so hosts
could run with error logging switched on and no log at all.

`php_ini_error_log` now defaults to `syslog`. PHP errors from every SAPI,
including CLI, are written to the system log from this release on. A file path is
deliberately not the default: the drop-in applies to CLI as well, where a file
under `/var/log` is not writable by ordinary users.

#### Required action

None for hosts that are content with syslog. To keep errors out of the system
log, or to collect them in a file per pool instead:

```yaml
# Send the pool's errors to a dedicated file
php_fpm_pool_admin_values:
  error_log: '/var/log/php-fpm/www-error.log'

# Or restore the previous behavior and omit the directive entirely
php_ini_error_log: ''
```

Two further pool variables are new: `php_fpm_pool_catch_workers_output`
(default `no`, the FPM default) and `php_fpm_pool_admin_flags`, the companion to
`php_fpm_pool_admin_values` for boolean directives.

### `package_management` — `paru_shared_users` becomes `aur_shared_users`

The shared AUR build infrastructure — the group and its member list — is not
specific to one helper, so the variables describing it lost their `paru_`
prefix. `yay` now provides the same shared clone directory and group sharing
that `paru` already had, and both use these variables.

The clone directories stay per-helper. `paru_clone_dir` is unchanged and
`yay_clone_dir` (`/var/cache/yay/clone`) is new, because paru and yay track
VCS state differently and must not build in the same tree.

#### Required action

Rename the variable in your inventory:

```yaml
# Before
paru_shared_users:
  - 'johndoe'

# After
aur_shared_users:
  - 'johndoe'
```

The group name is now configurable through `aur_shared_group` and still
defaults to `aur_shared`, so hosts that do not set it keep their existing
group.

### `package_management` — `apt_custom_repos` entries move to deb822 fields

`ansible.builtin.apt_repository` is deprecated and will be removed in
ansible-core 2.25. Every repository this collection manages on Debian
and Ubuntu is now written with `ansible.builtin.deb822_repository`.

`apt_custom_repos` carried a one-line `sources.list` string in `repo:`.
The deb822 module takes the parts separately, so entries now specify
`uris`, `suites` and `components`. The optional `gpg_key` becomes the
repository's `signed_by` key, which the module downloads and stores
itself — the role no longer writes `/etc/apt/keyrings/<name>.asc`.

`apt_ppas` is unaffected: `ppa:owner/name` entries stay valid. The role
expands them and resolves each PPA's signing key through Launchpad.

The role removes the `.list` files and keyrings written by earlier
versions, so a repository is not configured twice after the upgrade.

#### Required action

Rewrite `apt_custom_repos` entries:

```yaml
# Before
apt_custom_repos:
  - name: 'myrepo'
    repo: 'deb [signed-by=/etc/apt/keyrings/myrepo.asc] https://repo.example.com stable main'
    gpg_key: 'https://repo.example.com/gpg.key'

# After
apt_custom_repos:
  - name: 'myrepo'
    uris: 'https://repo.example.com'
    suites: 'stable'
    components: 'main'
    gpg_key: 'https://repo.example.com/gpg.key'
```

`types` (default `deb`) and `architectures` are accepted as optional
fields for `deb-src` entries or architecture-scoped repositories.

### `editors`, `git`, `gnupg`, `multiplexer`, `package_management`, `shell` — `initial` now gates on config existence

The `initial` value of `<role>_user_config_mode` previously acted only
on users that `marcstraube.common.users` had created in the same run,
via the internal `__users_newly_created` fact. It now decides per
artifact: a config file is written when it is absent and left alone
when it is present. `shell` writes into rc files that every
distribution ships, so it tests for its own `blockinfile` marker
instead of the file itself.

This removes a silent failure: because the fact is only populated when
the `users` role runs earlier in the same play, a tag-scoped or
standalone run such as `--tags shell` left it empty, and `initial` —
the default — deployed nothing at all.

The three modes now form a spectrum: `managed` reconciles on every
run, `initial` seeds once and preserves afterwards, `disabled` never
writes.

With no consumers left, `marcstraube.common.users` no longer sets the
internal `__users_newly_created` fact. Playbooks or roles that read it
must gate on the config artifact themselves.

#### Required action

On existing fleets, roles in `initial` mode now deploy config for
established users that lack it, where the previous gating skipped
them. Inventories that relied on `initial` never touching established
users must pin the affected role explicitly:

```yaml
# never write, not even a missing config
editors_user_config_mode: 'disabled'

# or reconcile on every run
editors_user_config_mode: 'managed'
```

The same applies to `git_user_config_mode`, `gnupg_user_config_mode`,
`multiplexer_user_config_mode`, `makepkg_user_config_mode` and
`shell_user_config_mode`.

### `base` — `zip` and `unzip` removed from the default packages

`zip` and `unzip` were carried in `__base_default_packages` for all
three distributions while also being available through
`utils_archive_zip_enabled` / `utils_archive_unzip_enabled`, which
v2.1.0 introduced and where the duplication was marked deprecated.
`base` no longer installs the two packages; the `utils` archive
toggles are the only path.

Deployments that run `utils` with its defaults are unaffected — both
toggles default to `true`, so the same two packages are still
installed.

#### Required action

Inventories that disable `utils` must add the packages to
`base_extra_packages`:

```yaml
# Required only if you set utils_enabled: false
base_extra_packages:
  - zip
  - unzip
```

### `nodejs` — `pnpm` and `yarn` come from the distribution on Arch Linux

On Arch Linux `nodejs_package_managers` now installs `pnpm` and `yarn` from the
official repositories instead of npm. Both packages own the paths an npm-global
install writes to (`/usr/bin/<tool>`, `/usr/lib/node_modules/<tool>`), and pacman
refuses to install them while those unowned files exist. The role removes an
existing npm copy before it installs the package. Debian and Rocky Linux keep
installing both through npm.

#### Required action

None if the `nodejs` role runs before anything else pulls in `pnpm` or `yarn`.

If your play upgrades AUR packages earlier, for example a full system update in
`pre_tasks`, that upgrade can pull `pnpm` in as a make dependency and fails with
`conflicting files` before the `nodejs` role gets to remove the npm copy. Run
the role once on its own on affected hosts, then run the full play:

```bash
ansible-playbook site.yml -l <host> --tags nodejs
```

### `openssh` — the role now owns `AuthorizedKeysCommand`

systemd (since v256) ships `/etc/ssh/sshd_config.d/20-systemd-userdb.conf`,
which sets `AuthorizedKeysCommand` to `userdbctl ssh-authorized-keys`. sshd
keeps the first value it reads, and that file sorted before the role's own
setting, so a configured `openssh_server_authorized_keys_command` was silently
ignored, and without one `userdbctl` ran as root on every public key login.

The role now writes the directive to `15-authorized-keys.conf`, ahead of
distribution drop-ins. Without a configured command it sets
`AuthorizedKeysCommand none`. The drop-in ships with `systemd` on Arch Linux
and with the optional `systemd-userdbd` package on Debian; Rocky Linux does not
ship it.

#### Required action

None unless SSH keys come from systemd userdb records, for example
systemd-homed accounts. Those keys are no longer accepted; to keep them:

```yaml
openssh_server_userdb_authorized_keys: true
```

With a command configured as well, `userdbctl` chains it, and it then runs as
root instead of `openssh_server_authorized_keys_command_user`.

### `package_management` — the AUR builder sudoers drop-in is renamed

On Arch Linux, the role wrote the AUR builder's sudoers rules to
`/etc/sudoers.d/99-<aur_builder_user>`. The `sudo` role's purge
(`sudo_purge_sudoers_d_enabled`) did not recognize that file and removed it on
every run.

The rules now live in `/etc/sudoers.d/99-role-package_management`. The `sudo`
role keeps every drop-in named `NN-role-<role>` when it purges. The role does
not remove the old file: its name depended on `aur_builder_user`, so earlier
renames may have left more than one.

#### Required action

Remove the old drop-ins once the role has written the new file. With the
default builder user:

```bash
sudo rm /etc/sudoers.d/99-aur_builder
```

Also remove files named after builder users you used before. If you listed the
old file in `sudo_keep_sudoers_files` to protect it from the purge, drop that
entry:

```yaml
# Before
sudo_keep_sudoers_files:
  - 'README'
  - '99-aur_builder'

# After
sudo_keep_sudoers_files:
  - 'README'
```

With `sudo_purge_sudoers_d_enabled: true` and no such entry, the `sudo` role
already removes the old file.

## v2.1.0 - 2026-06-11

### `php` — RHEL default switched from Remi to AppStream

Previously `roles/php/vars/RedHat.yml` shipped unconditional Remi-SCL
package patterns (`php<XX>-php-cli`, `/etc/opt/remi/php<XX>/...`), but
the role did not deploy the Remi repository. On any RHEL-family host
without Remi pre-installed, the role failed with
`No package php<XX>-php-cli available`.

v2.0.1 introduces `php_redhat_repo` (`'appstream'` default, `'remi'`
opt-in). AppStream uses the distro module streams and unversioned
package names. Remi keeps the versioned `php<XX>-php-*` packages and
`/etc/opt/remi/` paths for side-by-side installs.

The Remi repository itself is not managed by the `php` role — it is
multi-purpose (PHP, MariaDB, Redis, …) and lives in
`marcstraube.common.package_management` under `dnf_remi_enabled`. The
`php` role asserts the repo is on the host when
`php_redhat_repo: 'remi'` is requested and fails with a hint otherwise.

AppStream's `dnf module` streams are exclusive, so on `appstream` the
role only accepts a single entry in `php_versions` (multi-version
side-by-side requires `remi`). The role also asserts that the
requested PHP version matches the active stream and fails with a hint
otherwise.

#### Required action

Hosts that already had Remi installed and relied on the previous
behaviour need both flags:

```yaml
# inventory: group_vars / host_vars
dnf_remi_enabled: true            # marcstraube.common.package_management
php_redhat_repo: 'remi'           # marcstraube.common.php
```

Hosts on AppStream get the default and need no inventory change, but
the active module stream must match `php_versions[0].version`. To
switch the active stream:

```bash
sudo dnf module reset -y php
sudo dnf module enable -y php:8.2
```

### `hardening` — `/tmp` is no longer auto-converted to tmpfs

The `/tmp` entry in `hardening_fs_mounts` is now only applied when the
current `/tmp` is already a tmpfs. On hosts where `/tmp` lives on the
root filesystem, on a BTRFS subvolume, or on another non-tmpfs mount,
the entry is skipped instead of silently masking the existing `/tmp`
contents with a fresh tmpfs.

The previous default could break running services (`noexec` on `/tmp`
prevents tools like `npm` from executing scripts there) and would
hide files already on `/tmp` from any process that opened them after
the remount.

#### Required action

Hosts that should still get `/tmp` converted to tmpfs — typically
fresh-install or installer workflows where `/tmp` is known to be
empty — need to opt in:

```yaml
# inventory: group_vars / host_vars
hardening_fs_tmp_force_tmpfs: true
```

Hosts where `/tmp` is already tmpfs (e.g. Arch Linux with the
default systemd `tmp.mount`) are unaffected — the hardened mount
options are still applied.

## v2.0.0 - 2026-05-22

### Minimum ansible-core bumped from 2.17 to 2.19 (#173)

v2.0.0 unifies and raises the supported ansible-core floor. Previous
v1.x state was inconsistent across surfaces (`meta/runtime.yml` declared
`>=2.15.0` while READMEs and `galaxy.yml` claimed 2.17+); v2.0.0 aligns
everything on **2.19.0** and bumps the CI forward-compat job to track
2.21 (latest stable) so it stays two versions above the floor.

The floor stops at 2.19 rather than 2.20 because ansible-lint v26.4.0
(latest at v2.0.0 release time) does not yet accept `>=2.20.0` in
`meta/runtime.yml` — its `meta-runtime` rule only knows about 2.15
through 2.19. Once ansible-lint catches up, a follow-up minor release
will bump the floor to 2.20.

The 2.17 → 2.19 step does not change the install path for users on
RHEL 9 or Debian Bookworm — those distros' system `ansible-core` is
older than 2.17 anyway, so a `pip install --user ansible-core` (or
`pipx`) is the established workflow there. The bump just makes the
actually-supported floor honest.

#### Required action

Upgrade `ansible-core` to 2.19 or newer before installing this
collection's v2.0.0 release:

```bash
# pip (system Python or venv)
pip install --upgrade 'ansible-core>=2.19,<2.22'

# pipx
pipx upgrade --pip-args='--upgrade' ansible-core
```

Distro packages currently shipping `ansible-core >= 2.19`:

- Arch Linux: `extra/ansible-core`
- Debian Trixie: `main/ansible-core`
- EPEL 10: `epel/ansible-core`
- Fedora 41+: `fedora/ansible-core`

If you pin `ansible-core` in a requirements file, set:

```text
ansible-core>=2.19,<2.22
```

### Deprecated v1.x variable renames removed (#60)

27 roles had v1.x variable names kept as deprecated aliases throughout
the v1.2.x series. All of those aliases (and their `set_fact`
fallback handlers) are removed in v2.0.0. Inventories that still use
the old names must be updated to the new `_enabled`-suffixed forms
listed below.

#### Before

```yaml
# Old v1.x inventory variable names
aide_monitor_binaries: true
ansible_tools_install_molecule: true
openssh_server_enabled: true
utils_fun_cowsay: true
```

#### After

```yaml
# New v2.0.0 variable names
aide_monitor_binaries_enabled: true
ansible_tools_molecule_enabled: true
openssh_enabled: true
utils_fun_cowsay_enabled: true
```

#### Complete rename table by role

##### `aide`

| Old name                    | New name                            |
|-----------------------------|-------------------------------------|
| `aide_monitor_binaries`     | `aide_monitor_binaries_enabled`     |
| `aide_monitor_libraries`    | `aide_monitor_libraries_enabled`    |
| `aide_monitor_boot`         | `aide_monitor_boot_enabled`         |
| `aide_monitor_configs`      | `aide_monitor_configs_enabled`      |
| `aide_monitor_system_dirs`  | `aide_monitor_system_dirs_enabled`  |
| `aide_monitor_home_dirs`    | `aide_monitor_home_dirs_enabled`    |
| `aide_monitor_logs`         | `aide_monitor_logs_enabled`         |
| `aide_init_db`              | `aide_init_db_enabled`              |
| `aide_force_init`           | `aide_force_init_enabled`           |

##### `ansible`

| Old name                         | New name                         |
|----------------------------------|----------------------------------|
| `ansible_tools_install_ansible`  | `ansible_tools_ansible_enabled`  |
| `ansible_tools_install_molecule` | `ansible_tools_molecule_enabled` |
| `ansible_tools_install_lint`     | `ansible_tools_lint_enabled`     |

##### `apparmor`

| Old name                  | New name                          |
|---------------------------|-----------------------------------|
| `apparmor_extra_profiles` | `apparmor_extra_profiles_enabled` |
| `apparmor_notify_package` | `apparmor_notify_enabled`         |

##### `auditd`

| Old name                  | New name                          |
|---------------------------|-----------------------------------|
| `auditd_pci_dss`          | `auditd_pci_dss_enabled`          |
| `auditd_hipaa`            | `auditd_hipaa_enabled`            |
| `auditd_nist`             | `auditd_nist_enabled`             |
| `auditd_stig`             | `auditd_stig_enabled`             |
| `auditd_time_change`      | `auditd_time_change_enabled`      |
| `auditd_identity_change`  | `auditd_identity_change_enabled`  |
| `auditd_network_change`   | `auditd_network_change_enabled`   |
| `auditd_system_locale`    | `auditd_system_locale_enabled`    |
| `auditd_mac_policy`       | `auditd_mac_policy_enabled`       |
| `auditd_logins`           | `auditd_logins_enabled`           |
| `auditd_session`          | `auditd_session_enabled`          |
| `auditd_perm_mod`         | `auditd_perm_mod_enabled`         |
| `auditd_access`           | `auditd_access_enabled`           |
| `auditd_delete`           | `auditd_delete_enabled`           |
| `auditd_scope`            | `auditd_scope_enabled`            |
| `auditd_actions`          | `auditd_actions_enabled`          |
| `auditd_modules`          | `auditd_modules_enabled`          |
| `auditd_remote_logging`   | `auditd_remote_logging_enabled`   |
| `auditd_plugin_syslog`    | `auditd_plugin_syslog_enabled`    |

##### `avahi`

| Old name          | New name                  |
|-------------------|---------------------------|
| `avahi_nss_mdns`  | `avahi_nss_mdns_enabled`  |

##### `base`

| Old name       | New name              |
|----------------|-----------------------|
| `base_dialog`  | `base_dialog_enabled` |

##### `clamav`

| Old name                       | New name                               |
|--------------------------------|----------------------------------------|
| `clamav_postfix_integration`   | `clamav_postfix_integration_enabled`   |
| `clamav_rspamd_integration`    | `clamav_rspamd_integration_enabled`    |

##### `editors`

| Old name                        | New name                         |
|---------------------------------|----------------------------------|
| `editors_nano`                  | `editors_nano_enabled`           |
| `editors_vim`                   | `editors_vim_enabled`            |
| `editors_neovim`                | `editors_neovim_enabled`         |
| `editors_nano_config_manage`    | `editors_nano_config_enabled`    |
| `editors_vim_config_manage`     | `editors_vim_config_enabled`     |
| `editors_neovim_config_manage`  | `editors_neovim_config_enabled`  |
| `editors_neovim_binary_install` | `editors_neovim_binary_enabled`  |

##### `energy_management`

| Old name                              | New name                                      |
|---------------------------------------|-----------------------------------------------|
| `energy_management_battery_tp_smapi`  | `energy_management_battery_tp_smapi_enabled`  |

##### `fail2ban`

| Old name                          | New name                                  |
|-----------------------------------|-------------------------------------------|
| `fail2ban_bantime_increment`      | `fail2ban_bantime_increment_enabled`      |
| `fail2ban_bantime_overalljails`   | `fail2ban_bantime_overalljails_enabled`   |

##### `firejail`

| Old name                | New name                        |
|-------------------------|---------------------------------|
| `firejail_apparmor`     | `firejail_apparmor_enabled`     |
| `firejail_pacman_hook`  | `firejail_pacman_hook_enabled`  |

##### `fonts`

| Old name                       | New name                               |
|--------------------------------|----------------------------------------|
| `fonts_base`                   | `fonts_base_enabled`                   |
| `fonts_dejavu`                 | `fonts_dejavu_enabled`                 |
| `fonts_liberation`             | `fonts_liberation_enabled`             |
| `fonts_noto`                   | `fonts_noto_enabled`                   |
| `fonts_noto_emoji`             | `fonts_noto_emoji_enabled`             |
| `fonts_noto_cjk`               | `fonts_noto_cjk_enabled`               |
| `fonts_coding`                 | `fonts_coding_enabled`                 |
| `fonts_nerd`                   | `fonts_nerd_enabled`                   |
| `fonts_fontconfig_antialias`   | `fonts_fontconfig_antialias_enabled`   |
| `fonts_rebuild_cache`          | `fonts_rebuild_cache_enabled`          |

##### `gnupg`

| Old name                  | New name                  |
|---------------------------|---------------------------|
| `gnupg_install_gui`       | `gnupg_gui_enabled`       |
| `gnupg_install_tools`     | `gnupg_tools_enabled`     |
| `gnupg_agent_enable_ssh`  | `gnupg_agent_ssh_enabled` |

##### `graphics`

| Old name                                  | New name                                          |
|-------------------------------------------|---------------------------------------------------|
| `graphics_intel_mesa`                     | `graphics_intel_mesa_enabled`                     |
| `graphics_intel_vulkan`                   | `graphics_intel_vulkan_enabled`                   |
| `graphics_intel_vaapi`                    | `graphics_intel_vaapi_enabled`                    |
| `graphics_intel_guc_huc`                  | `graphics_intel_guc_huc_enabled`                  |
| `graphics_intel_32bit`                    | `graphics_intel_32bit_enabled`                    |
| `graphics_amd_mesa`                       | `graphics_amd_mesa_enabled`                       |
| `graphics_amd_vulkan`                     | `graphics_amd_vulkan_enabled`                     |
| `graphics_amd_32bit`                      | `graphics_amd_32bit_enabled`                      |
| `graphics_nvidia_32bit`                   | `graphics_nvidia_32bit_enabled`                   |
| `graphics_nvidia_cuda`                    | `graphics_nvidia_cuda_enabled`                    |
| `graphics_vulkan_tools`                   | `graphics_vulkan_tools_enabled`                   |
| `graphics_vaapi_tools`                    | `graphics_vaapi_tools_enabled`                    |
| `graphics_vdpau_tools`                    | `graphics_vdpau_tools_enabled`                    |
| `graphics_mesa_utils`                     | `graphics_mesa_utils_enabled`                     |
| `graphics_hybrid_switcheroo`              | `graphics_hybrid_switcheroo_enabled`              |
| `graphics_hybrid_prime_run`               | `graphics_hybrid_prime_run_enabled`               |
| `graphics_hybrid_nvidia_rtd3`             | `graphics_hybrid_nvidia_rtd3_enabled`             |
| `graphics_hybrid_nvidia_persistenced`     | `graphics_hybrid_nvidia_persistenced_enabled`     |

##### `hardening`

| Old name                                | New name                                        |
|-----------------------------------------|-------------------------------------------------|
| `hardening_kernel_perf_event_paranoid`  | `hardening_kernel_perf_event_paranoid_enabled`  |
| `hardening_fs_vartmp_bind`              | `hardening_fs_vartmp_bind_enabled`              |

##### `hardware_tokens`

| Old name                                   | New name                                       |
|--------------------------------------------|------------------------------------------------|
| `hardware_tokens_nitrokey`                 | `hardware_tokens_nitrokey_enabled`             |
| `hardware_tokens_nitrokey_app`             | `hardware_tokens_nitrokey_app_enabled`         |
| `hardware_tokens_yubikey`                  | `hardware_tokens_yubikey_enabled`              |
| `hardware_tokens_yubikey_manager`          | `hardware_tokens_yubikey_manager_enabled`      |
| `hardware_tokens_fido2`                    | `hardware_tokens_fido2_enabled`                |
| `hardware_tokens_smartcard`                | `hardware_tokens_smartcard_enabled`            |
| `hardware_tokens_opensc`                   | `hardware_tokens_opensc_enabled`               |
| `hardware_tokens_pcscd`                    | `hardware_tokens_pcscd_socket_enabled`         |
| `hardware_tokens_pcscd_enabled`            | `hardware_tokens_pcscd_socket_enabled`         |
| `hardware_tokens_pam_u2f`                  | `hardware_tokens_pam_u2f_enabled`              |
| `hardware_tokens_pam_u2f_pin`              | `hardware_tokens_pam_u2f_pin_enabled`          |
| `hardware_tokens_pam_u2f_nouserok`         | `hardware_tokens_pam_u2f_nouserok_enabled`     |
| `hardware_tokens_pam_u2f_system_auth`      | `hardware_tokens_pam_u2f_system_auth_enabled`  |
| `hardware_tokens_udev_rules`               | `hardware_tokens_udev_rules_enabled`           |
| `hardware_tokens_lock_on_removal`          | `hardware_tokens_lock_on_removal_enabled`      |

##### `multiplexer`

The multiplexer role was extracted from `utils` in v1.2.x. Variables
were renamed when the role split out.

| Old name (`utils` role)     | New name (`multiplexer` role)  |
|-----------------------------|--------------------------------|
| `utils_mux_tmux_enabled`    | `multiplexer_tmux_enabled`     |
| `utils_mux_zellij_enabled`  | `multiplexer_zellij_enabled`   |

##### `networkmanager`

| Old name                            | New name                          |
|-------------------------------------|-----------------------------------|
| `networkmanager_install_applet`     | `networkmanager_applet_enabled`   |
| `networkmanager_configure_timezone` | `networkmanager_timezone_enabled` |
| `networkmanager_polkit`             | `networkmanager_polkit_enabled`   |

##### `openssh`

| Old name                                | New name                                        |
|-----------------------------------------|-------------------------------------------------|
| `openssh_server_enabled`                | `openssh_enabled`                               |
| `openssh_server_state`                  | replaced by `openssh_service_enabled` (ternary) |
| `openssh_server_harden_moduli`          | `openssh_server_harden_moduli_enabled`          |
| `openssh_agent_global_service`          | `openssh_agent_global_service_enabled`          |
| `openssh_server_generate_sshfp_records` | `openssh_server_generate_sshfp_records_enabled` |
| `openssh_install_ssh_audit`             | `openssh_ssh_audit_enabled`                     |

`openssh_server_state` was previously a string (`started` / `stopped`).
Set `openssh_service_enabled: true` / `false` instead — the role uses a
ternary to manage the service state.

##### `package_management`

| Old name                          | New name                          |
|-----------------------------------|-----------------------------------|
| `pacman_testing_repos`            | `pacman_testing_repos_enabled`    |
| `pacman_multilib`                 | `pacman_multilib_enabled`         |
| `pacman_multilib_testing`         | `pacman_multilib_testing_enabled` |
| `makepkg_distcc`                  | `makepkg_distcc_enabled`          |
| `makepkg_ccache`                  | `makepkg_ccache_enabled`          |
| `makepkg_sccache`                 | `makepkg_sccache_enabled`         |
| `paccache_enabled`                | `paccache_timer_enabled`          |
| `pacman_install_rebuild_detector` | `pacman_rebuild_detector_enabled` |
| `pacman_install_pkgfile`          | `pacman_pkgfile_enabled`          |
| `pacman_install_informant`        | `pacman_informant_enabled`        |
| `apt_unattended_upgrades`         | `apt_unattended_upgrades_enabled` |
| `apt_install_apt_file`            | `apt_apt_file_enabled`            |
| `apt_install_needrestart`         | `apt_needrestart_enabled`         |
| `apt_install_debsums`             | `apt_debsums_enabled`             |
| `apt_install_debian_goodies`      | `apt_debian_goodies_enabled`      |
| `dnf_makecache_timer`             | `dnf_makecache_timer_enabled`     |
| `dnf_rpmfusion_free`              | `dnf_rpmfusion_free_enabled`      |
| `dnf_rpmfusion_nonfree`           | `dnf_rpmfusion_nonfree_enabled`   |
| `dnf_install_utils`               | `dnf_utils_enabled`               |
| `dnf_install_needs_restarting`    | `dnf_needs_restarting_enabled`    |
| `dnf_install_rpmbuild`            | `dnf_rpmbuild_enabled`            |
| `dnf_install_mock`                | `dnf_mock_enabled`                |

Software-specific repo variables (`apt_docker_repo`, `apt_postgresql_repo`,
`apt_php_sury_repo`, `apt_grafana_repo`, `apt_kubernetes_repo`,
`dnf_docker_repo`, `dnf_postgresql_repo`, `dnf_grafana_repo`,
`dnf_kubernetes_repo`) are removed entirely — see #61 below.

##### `pki`

| Old name              | New name                    |
|-----------------------|-----------------------------|
| `pki_configure_system`| `pki_system_config_enabled` |
| `pki_disable_legacy`  | `pki_disable_legacy_enabled`|
| `pki_create_dirs`     | `pki_create_dirs_enabled`   |

##### `podman`

| Old name                       | New name                                     |
|--------------------------------|----------------------------------------------|
| `podman_docker_alias`          | `podman_docker_alias_enabled`                |
| `podman_docker_socket_symlink` | `podman_docker_socket_symlink_enabled`       |
| `podman_btrfs_enabled`         | removed — BTRFS storage driver auto-detected |

##### `sudo`

| Old name                | New name                        |
|-------------------------|---------------------------------|
| `sudo_wheel_group`      | `sudo_wheel_group_enabled`      |
| `sudo_purge_sudoers_d`  | `sudo_purge_sudoers_d_enabled`  |

##### `sysctl`

| Old name                            | New name                                    |
|-------------------------------------|---------------------------------------------|
| `sysctl_profile_security`           | `sysctl_profile_security_enabled`           |
| `sysctl_profile_network_performance`| `sysctl_profile_network_performance_enabled`|
| `sysctl_profile_database`           | `sysctl_profile_database_enabled`           |
| `sysctl_profile_webserver`          | `sysctl_profile_webserver_enabled`          |
| `sysctl_profile_docker`             | `sysctl_profile_docker_enabled`             |

##### `unbound`

| Old name                      | New name                              |
|-------------------------------|---------------------------------------|
| `unbound_root_hints_update`   | `unbound_root_hints_update_enabled`   |
| `unbound_remote_control`      | `unbound_remote_control_enabled`      |

##### `utils`

| Old name                          | New name                                  |
|-----------------------------------|-------------------------------------------|
| `utils_monitor_htop`              | `utils_monitor_htop_enabled`              |
| `utils_monitor_btop`              | `utils_monitor_btop_enabled`              |
| `utils_monitor_bottom`            | `utils_monitor_bottom_enabled`            |
| `utils_monitor_atop`              | `utils_monitor_atop_enabled`              |
| `utils_mux_tmux`                  | use `multiplexer_tmux_enabled` (see #92)  |
| `utils_mux_zellij`                | use `multiplexer_zellij_enabled` (see #92)|
| `utils_mux_screen`                | `utils_mux_screen_enabled`                |
| `utils_transfer_rsync`            | `utils_transfer_rsync_enabled`            |
| `utils_search_ripgrep`            | `utils_search_ripgrep_enabled`            |
| `utils_search_fd`                 | `utils_search_fd_enabled`                 |
| `utils_fetch_fastfetch`           | `utils_fetch_fastfetch_enabled`           |
| `utils_fetch_hyfetch`             | `utils_fetch_hyfetch_enabled`             |
| `utils_fetch_archey4`             | `utils_fetch_archey4_enabled`             |
| `utils_fetch_cpufetch`            | `utils_fetch_cpufetch_enabled`            |
| `utils_fun_cowsay`                | `utils_fun_cowsay_enabled`                |
| `utils_fun_fortune`               | `utils_fun_fortune_enabled`               |
| `utils_fun_lolcat`                | `utils_fun_lolcat_enabled`                |
| `utils_fun_ponysay`               | `utils_fun_ponysay_enabled`               |
| `utils_fun_figlet`                | `utils_fun_figlet_enabled`                |
| `utils_fun_toilet`                | `utils_fun_toilet_enabled`                |
| `utils_fun_sl`                    | `utils_fun_sl_enabled`                    |
| `utils_fun_cmatrix`               | `utils_fun_cmatrix_enabled`               |
| `utils_fun_cbonsai`               | `utils_fun_cbonsai_enabled`               |
| `utils_fun_asciiquarium`          | `utils_fun_asciiquarium_enabled`          |
| `utils_fun_nyancat`               | `utils_fun_nyancat_enabled`               |
| `utils_fun_no_more_secrets`       | `utils_fun_no_more_secrets_enabled`       |
| `utils_fun_tty_clock`             | `utils_fun_tty_clock_enabled`             |
| `utils_fun_pipes`                 | `utils_fun_pipes_enabled`                 |
| `utils_fun_pokemon_colorscripts`  | `utils_fun_pokemon_colorscripts_enabled`  |
| `utils_fun_pokemonsay`            | `utils_fun_pokemonsay_enabled`            |
| `utils_fun_hollywood`             | `utils_fun_hollywood_enabled`             |

##### `wireguard`

| Old name                  | New name                                 |
|---------------------------|------------------------------------------|
| `wireguard_server_mode`   | removed — superseded by #83/#88 refactor |
| `wireguard_ip_forward`    | removed — superseded by #83/#88 refactor |
| `wireguard_client_mode`   | removed — superseded by #83/#88 refactor |
| `wireguard_generate_keys` | removed — superseded by #83/#88 refactor |
| `wireguard_saveconfig`    | removed — superseded by #83/#88 refactor |

The entire flat-variable WireGuard schema was replaced by the
`wireguard_interfaces` list. See the dedicated #83/#88 section below.

### `package_management` — software-specific repos removed (#61)

Software-specific repositories no longer belong in
`package_management`. They are now managed by the role that owns the
software (or by a role in `marcstraube.server`).

Removed: PostgreSQL PGDG, Grafana, Kubernetes, Sury PHP, Docker CE
repository tasks and variables across both `apt_*` and `dnf_*`
families. Multi-purpose distribution repos (EPEL, Remi, RPM Fusion,
ELRepo, CRB, COPR, custom) stay in `package_management`.

#### Before

```yaml
# Old: enabled software-specific repos via package_management
apt_docker_repo_enabled: true
apt_postgresql_repo_enabled: true
apt_grafana_repo_enabled: true
apt_kubernetes_repo_enabled: true
apt_sury_enabled: true

dnf_docker_repo_enabled: true
dnf_postgresql_repo_enabled: true
dnf_grafana_repo_enabled: true
dnf_kubernetes_repo_enabled: true
```

#### After

Each removed variable has a new owner that manages its repo
internally — drop the old variable from inventory and include the
role wherever the repo is needed.

- `apt_docker_repo_enabled` / `dnf_docker_repo_enabled` →
  `marcstraube.common.docker` (role manages its own repo).
- `apt_sury_enabled` → `marcstraube.common.php` (role manages its own
  repo).
- `apt_postgresql_repo_enabled` / `dnf_postgresql_repo_enabled` →
  `marcstraube.server` PostgreSQL role (see
  [ansible-collection-server#7](https://github.com/marcstraube/ansible-collection-server/issues/7)).
- `apt_kubernetes_repo_enabled` / `dnf_kubernetes_repo_enabled` →
  `marcstraube.server` Kubernetes role (see
  [ansible-collection-server#8](https://github.com/marcstraube/ansible-collection-server/issues/8)).
- `apt_grafana_repo_enabled` / `dnf_grafana_repo_enabled` →
  `marcstraube.server.grafana` (already manages its own repo).

### `user_config_mode` defaults changed from `managed` to `initial` (#62)

Three roles that ship per-user dotfiles now default to deploying them
once on first run and leaving them owned by the user afterwards. Set
the variable to `'managed'` in inventory if continuous role enforcement
is desired.

| Variable                       | v1.x default | v2.0.0 default |
|--------------------------------|--------------|----------------|
| `editors_user_config_mode`     | `'managed'`  | `'initial'`    |
| `gnupg_user_config_mode`       | `'managed'`  | `'initial'`    |
| `makepkg_user_config_mode`     | `'managed'`  | `'initial'`    |

`multiplexer_user_config_mode` already defaulted to `'initial'` — no
change.

#### Before

```yaml
# v1.x: role would re-deploy these dotfiles on every run
editors_user_config_mode: 'managed'
gnupg_user_config_mode: 'managed'
makepkg_user_config_mode: 'managed'
```

#### After

```yaml
# v2.0.0 default: dotfiles deployed once, then user-owned.
# Override only if you need ongoing enforcement.
editors_user_config_mode: 'managed'  # opt-in to old behavior
```

### `wireguard` — standalone tunnel manager with `wireguard_interfaces` list (#83/#88)

The WireGuard role no longer manages a single flat tunnel. Multi-interface
support is provided through the new `wireguard_interfaces` list, with
each entry describing a complete tunnel (server or client mode, peers,
keys, firewall, lifecycle scripts). All `wireguard_*` flat variables
are removed.

NetworkManager no longer manages WireGuard connections — the
`networkmanager_connections.wireguard` dict is removed (clients can use
the dedicated NM-managed mode added in #102 instead). NM dispatcher
scripts now call `systemctl` (wg-quick) rather than `nmcli` for VPN
control.

Additionally, `networkmanager_vpn_autoconnect.connection` was renamed
to `networkmanager_vpn_autoconnect.interface` (now references a
WireGuard interface name from `wireguard_interfaces`, not a NM
connection profile).

#### Before

```yaml
# v1.x: single-tunnel flat schema
wireguard_interface: 'wg0'
wireguard_address: '10.100.0.1/24'
wireguard_port: 51820
wireguard_private_key: ''
wireguard_dns:
  - '10.100.0.1'
wireguard_server_mode_enabled: true
wireguard_ip_forward_enabled: true
wireguard_peers:
  - name: 'laptop'
    public_key: 'abc123...'
    allowed_ips: '10.100.0.2/32'

# NM-managed WireGuard via networkmanager_connections
networkmanager_connections:
  wireguard:
    "Work VPN":
      uuid: '...'
      private_key: '...'
      # ...

networkmanager_vpn_autoconnect:
  connection: 'Work VPN'   # NM connection name
  # ...
```

#### After

```yaml
# v2.0.0: list of interfaces, each a standalone tunnel
wireguard_interfaces:
  - name: wg0
    address: '10.100.0.1/24'
    port: 51820
    mode: server          # or 'client', or 'nm' (see #102)
    ip_forward: true
    generate_keys: true
    peers:
      - name: 'laptop'
        public_key: 'abc123...'
        allowed_ips: '10.100.0.2/32'
        persistent_keepalive: 25

# networkmanager_connections.wireguard removed entirely
networkmanager_connections:
  ethernet: { ... }
  wifi: { ... }
  # no 'wireguard:' key any more

networkmanager_vpn_autoconnect:
  interface: 'wg0'   # WireGuard interface name from wireguard_interfaces
  # ...
```

### `utils` — multiplexer variables moved to dedicated role (#92)

The `tmux` and `zellij` toggles have moved out of `utils` into the
dedicated `multiplexer` role (which also gained a `screen` toggle).
Three legacy variables in `utils` are removed.

| Removed from `utils`         | Replacement                             |
|------------------------------|-----------------------------------------|
| `utils_mux_tmux_enabled`     | `multiplexer_tmux_enabled` (new role)   |
| `utils_mux_zellij_enabled`   | `multiplexer_zellij_enabled` (new role) |
| `utils_mux_screen_enabled`   | `multiplexer_screen_enabled` (new role) |

#### Before

```yaml
# v1.x: multiplexer toggles inside utils
utils_mux_tmux_enabled: true
utils_mux_zellij_enabled: true
utils_mux_screen_enabled: false
```

#### After

```yaml
# v2.0.0: include the multiplexer role explicitly
multiplexer_tmux_enabled: true
multiplexer_zellij_enabled: true
multiplexer_screen_enabled: false
```

Add `marcstraube.common.multiplexer` to the playbook role list (or
keep using `base_system.yml`, which already includes it).

### `security.yml` and `backup.yml` task files merged into `base_system.yml` (#96)

`playbooks/tasks/security.yml` and `playbooks/tasks/backup.yml` are
removed. All security roles (and `restic`, with the `never` tag) are
integrated directly into `playbooks/tasks/base_system.yml`. Firewalld
now runs before Docker so its rules are not clobbered by unmanaged
nftables.

The `security` tag is preserved on all security roles, so
`--tags security` filtering keeps working.

#### Before

```yaml
# Old: separate include paths for security and backup
- import_playbook: marcstraube.common.base_system
  tags: [base-system]

- import_tasks: tasks/security.yml
  tags: [security]

- import_tasks: tasks/backup.yml
  tags: [backup, never]
```

#### After

```yaml
# v2.0.0: all baked into base_system.yml
- import_playbook: marcstraube.common.base_system
  tags: [base-system]
# tasks/security.yml and tasks/backup.yml no longer exist;
# --tags security and --tags backup still work against base_system
```

Run `ansible-playbook ... --tags security` (or `--tags backup`) for
the filtered behavior. Backup remains tagged `never` and must be
invoked explicitly.

### `wireguard` — NM-managed mode for clients (#102)

A new `mode: nm` is added to entries of `wireguard_interfaces`. It
deploys a `.nmconnection` keyfile and lets NetworkManager handle
routing, DNS, and lifecycle, instead of wg-quick + systemd. This is
the recommended mode for laptop clients with full-tunnel
`AllowedIPs`, where wg-quick previously broke host connectivity.

The VPN autoconnect dispatcher in `networkmanager` is also changed to
use `nmcli connection up/down` (instead of `systemctl start/stop
wg-quick@…`). Clients must use `mode: nm` for the dispatcher to manage
the tunnel correctly.

#### Before

```yaml
# v1.x / pre-#102: wg-quick-managed client
wireguard_interfaces:
  - name: wg0
    mode: client
    address: '10.100.0.2/32'
    private_key: '...'
    dns: ['10.100.0.1']
    peers:
      - name: 'home-server'
        public_key: '...'
        endpoint: 'vpn.example.com:51820'
        allowed_ips: '0.0.0.0/0'
        persistent_keepalive: 25
```

#### After

```yaml
# v2.0.0: NetworkManager-managed client (recommended for laptops)
wireguard_interfaces:
  - name: wg0
    mode: nm                  # new: NM keyfile instead of wg-quick
    address: '10.100.0.2/32'
    private_key: '...'
    dns: ['10.100.0.1']
    dns_search: 'example.lan'
    dns_priority: -10         # negative => use these DNS first
    never_default: false      # true to avoid setting default route
    nm_autoconnect: false     # let dispatcher start/stop the tunnel
    peers:
      - name: 'home-server'
        public_key: '...'
        endpoint: 'vpn.example.com:51820'
        allowed_ips: '0.0.0.0/0'
        persistent_keepalive: 25
```

Server interfaces should keep `mode: server`. Headless clients without
NetworkManager can keep `mode: client` (wg-quick).

### `networkmanager` — `toggle_wifi` removed (#114)

The per-connection `toggle_wifi: true` property and its dispatcher
script `10-wifi-auto-toggle.sh` are removed. With `rp_filter=2`
(systemd default since 2018, also the default on the project's laptop
inventories), parallel ETH + WiFi on the same LAN works without the
auto-toggle, and the dispatcher caused rfkill-state persistence bugs
that warranted its removal.

`toggle_wifi: true` is silently ignored from v2.0.0 on. Inventories
that relied on it lose the auto-WiFi-off behavior — WiFi will stay on
alongside ethernet. See [#113](https://github.com/marcstraube/ansible-collection-common/issues/113)
for the full root-cause analysis.

#### Before

```yaml
networkmanager_connections:
  ethernet:
    "Office":
      ifname: "eth0"
      toggle_wifi: true   # auto-turn-off WiFi when this connection is up
```

#### After

```yaml
networkmanager_connections:
  ethernet:
    "Office":
      ifname: "eth0"
      # toggle_wifi removed — drop the field, no replacement
```

If WiFi-off-on-ethernet is still desired, manage it externally
(e.g. via a custom dispatcher or `nmcli radio wifi off` on demand).

### `firejail` — disabled by default with cleanup path (#118)

`firejail_enabled` now defaults to `false`. On modern Wayland +
AppArmor + xdg-desktop-portal stacks the firecfg auto-wrap breaks
portal openuri calls (Electron apps, native-messaging hosts like
KeePassXC-Browser) more than it adds defense-in-depth — AppArmor and
in-browser sandboxes cover the kernel-level confinement firejail was
historically valued for.

When the role is invoked with `firejail_enabled: false`, it now runs
a cleanup path that removes firecfg symlinks, the pacman hook,
`globals.local`, role-managed `*.local` profile overrides, and (by
default) the `firejail` package itself. The cleanup is reachable
unconditionally — `base_system.yml` no longer wraps the role in a
`when: firejail_enabled` guard, the role dispatches install / configure
or cleanup internally.

A new toggle `firejail_remove_package: true` (default) controls whether
the cleanup also uninstalls the package. Set to `false` to keep the
package on disk for ad-hoc CLI sandboxing while disabling the role's
auto-wrap.

#### Before

```yaml
# v1.x: firejail on by default
firejail_enabled: true  # default
```

#### After

```yaml
# v2.0.0: firejail off by default
# On the next run, the cleanup path removes firecfg symlinks,
# pacman hook, globals.local, role-managed *.local overrides,
# and (by default) the firejail package.

# To restore previous behavior:
firejail_enabled: true

# To disable firejail but keep the package for ad-hoc use:
firejail_enabled: false
firejail_remove_package: false
```

### `shell` — role moved from `marcstraube.desktop` to `marcstraube.common` (#137)

The `shell` role (zsh, bash, fish, Oh My Zsh, Starship prompt) was
moved verbatim from `marcstraube.desktop` to `marcstraube.common`. All
inventory variables (`shell_*`) keep their names; only the FQCN
changes. This is covered by the v2.0.0 major bump in both collections.

#### Before

```yaml
# v1.x: role lived in the desktop collection
- hosts: workstations
  roles:
    - marcstraube.desktop.shell
```

#### After

```yaml
# v2.0.0: role lives in the common collection
- hosts: all
  roles:
    - marcstraube.common.shell
```

`base_system.yml` already includes the role in v2.0.0, so most
consumers only need to remove a direct desktop-collection reference if
they had one.

### `networkmanager` — generic `settings:` dict (#153)

Three per-connection fields are removed and must be migrated into the
new generic `settings:` dict, which takes nmcli-native keys verbatim.

#### Field renames

| Old per-connection field         | New `settings:` key                                |
|----------------------------------|----------------------------------------------------|
| `mac: "..."`                     | `802-11-wireless.cloned-mac-address: "..."` (WiFi) |
| `dhcp_send_hostname_ipv4: true`  | `ipv4.dhcp-send-hostname: "yes"`                   |
| `dhcp_send_hostname_ipv4: false` | `ipv4.dhcp-send-hostname: "no"`                    |
| `dhcp_send_hostname_ipv6: true`  | `ipv6.dhcp-send-hostname: "yes"`                   |
| `dhcp_send_hostname_ipv6: false` | `ipv6.dhcp-send-hostname: "no"`                    |

Note: the old `mac:` field was overloaded — it was passed to the
`community.general.nmcli` module as the device MAC selector *and* used
for the cloned MAC address. The new schema separates these:

- `802-11-wireless.cloned-mac-address` — clone / randomize on connect
- `802-11-wireless.mac-address` — device selector (lock connection to this MAC)
- `802-3-ethernet.mac-address` — ethernet device selector

#### Before

```yaml
networkmanager_connections:
  ethernet:
    "Office":
      ifname: "eth0"
      dhcp_send_hostname_ipv4: false
      dhcp_send_hostname_ipv6: false
  wifi:
    "Home WiFi":
      ssid: "MyNetwork"
      mac: "random"
```

#### After

```yaml
networkmanager_connections:
  ethernet:
    "Office":
      ifname: "eth0"
      settings:
        ipv4.dhcp-send-hostname: "no"
        ipv6.dhcp-send-hostname: "no"
  wifi:
    "Home WiFi":
      ssid: "MyNetwork"
      settings:
        802-11-wireless.cloned-mac-address: "random"
```

#### Value formats

For ternary-boolean keys (`*.dhcp-send-hostname`, `connection.metered`,
etc.) any of nmcli's accepted forms work: `yes`/`true`/`1`,
`no`/`false`/`0`, or `default`/`unknown`/`-1`. The role normalizes both
sides before comparing, so the choice is purely cosmetic.

For all other keys (strings, MAC addresses, enums like `random`), use
the value verbatim — comparison is case-sensitive against the exact
string nmcli returns.

The global daemon-config defaults (`networkmanager_dhcp_send_hostname_ipv4`
/ `_ipv6`) are unaffected by this change — they continue to write the
`[connection]` section of `/etc/NetworkManager/conf.d/00-ansible.conf`.
