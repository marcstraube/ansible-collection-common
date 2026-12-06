# marcstraube.common.users

Manage system users, groups, SSH authorized keys, and profile images.

## Description

- Group creation with optional GID and system flag
- User creation with full control over UID, shell, home, groups, password
- Root user special handling (password, shell and SSH keys, no home creation)
- Shell binary validation with fallback to `/bin/bash`
- SSH authorized key deployment with exclusive mode
- SSH key generation (ed25519/rsa)
- Password auto-hashing (plaintext, pre-hashed, or locked)
- Random password generation with optional file storage
- Profile images via AccountsService with optional `~/.face` symlink
- Per-user login shell environment variables and umask in `/etc/profile.d`
- `~/.cache` as a BTRFS subvolume on BTRFS homes, kept out of home snapshots
- Exclusive mode: remove unlisted users (with keep-list safety)

## Requirements

- ansible-core >= 2.19
- `ansible.posix` collection (for `authorized_key` module)
- `marcstraube.common.storage` for the `~/.cache` subvolume (see [Cache Subvolume](#cache-subvolume)); it
  installs `btrfs-progs` when it creates a subvolume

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

| Variable        | Default | Description           |
|-----------------|---------|-----------------------|
| `users_enabled` | `true`  | Enable the users role |

### Groups

| Variable       | Default | Description                                         |
|----------------|---------|-----------------------------------------------------|
| `users_groups` | `[]`    | List of groups to create (name, gid, system, state) |

### Users

| Variable                        | Default     | Description                                            |
|---------------------------------|-------------|--------------------------------------------------------|
| `users_list`                    | `[]`        | List of users to manage (see defaults for full schema) |
| `users_default_shell`           | `/bin/bash` | Login shell for new accounts without `shell:`          |
| `users_default_home_base`       | `/home`     | Default home base directory                            |
| `users_default_skeleton`        | `/etc/skel` | Default skeleton directory                             |
| `users_default_create_home`     | `true`      | Create home directory by default                       |
| `users_default_group`           | `''`        | Default primary group (empty = username)               |
| `users_default_groups`          | `[]`        | Supplementary groups for users without `groups:`       |
| `users_default_append_groups`   | `true`      | Add to groups (`false`: set exactly `groups`)          |
| `users_default_update_password` | `always`    | Password update policy: `on_create`, `always`          |
| `users_default_ssh_key_type`    | `ed25519`   | Default SSH key type for generated keys                |

### SSH Key Management

| Variable                         | Default           | Description                       |
|----------------------------------|-------------------|-----------------------------------|
| `users_ssh_authorized_keys_dir`  | `.ssh`            | SSH authorized_keys directory     |
| `users_ssh_authorized_keys_file` | `authorized_keys` | Authorized keys filename          |
| `users_ssh_dir_mode`             | `0700`            | SSH directory permissions         |
| `users_ssh_authorized_keys_mode` | `0600`            | Authorized keys file permissions  |
| `users_create_ssh_dir`           | `true`            | Create `.ssh` directory for users |
| `users_ssh_key_file_mode`        | `0600`            | Deployed private key permissions  |
| `users_ssh_public_key_file_mode` | `0644`            | Deployed public key permissions   |

Key files listed in a user's `ssh_key_files` are read from
`{{ inventory_dir }}/files/ssh/` and written to the user's `.ssh` directory.
Encrypt private key files with `ansible-vault encrypt` — the `copy` module
decrypts a vault-encrypted source transparently, so the key stays encrypted at
rest in the inventory. The public half is named through `src_public`, which
keeps the source filename free while the destination follows SSH convention as
`<dest>.pub`. Each entry needs `src`, `src_public` or both; an entry with
neither fails before any change, naming the user and `dest`. `mode` applies to
the private key; the public key always gets `users_ssh_public_key_file_mode`.

An entry with only `src_public` deploys `<dest>.pub` and no private key file.
This fits a key whose private half never leaves its store, such as a password
manager's SSH agent or a hardware token:

```yaml
ssh_key_files:
  - src_public: 'git_agent.pub'     # <inventory>/files/ssh/git_agent.pub
    dest: 'id_git'                  # ~/.ssh/id_git.pub, no ~/.ssh/id_git
```

`ssh_config` points `IdentityFile` at the public key file. With
`IdentitiesOnly yes`, the client offers only that key from the agent instead of
every key the agent holds:

```text
Host git.example.com
    IdentityFile ~/.ssh/id_git.pub
    IdentitiesOnly yes
```

### Password Policy

| Variable                         | Default   | Description                                             |
|----------------------------------|-----------|---------------------------------------------------------|
| `users_password_hash_algo`       | `sha512`  | Hash algorithm (`sha512`, `sha256`)                     |
| `users_password_salt`            | vault ref | Fixed salt for idempotent hashing                       |
| `users_generate_random_password` | `false`   | Generate random password for users without one          |
| `users_random_password_length`   | `24`      | Random password length                                  |
| `users_password_store_file`      | `''`      | File to store generated passwords (empty = don't store) |

### Home Directory

| Variable          | Default | Description                |
|-------------------|---------|----------------------------|
| `users_home_mode` | `0700`  | Home directory permissions |

### User Removal

| Variable             | Default | Description                                |
|----------------------|---------|--------------------------------------------|
| `users_remove_home`  | `false` | Remove home directory when user is removed |
| `users_force_remove` | `false` | Force removal even if user is logged in    |

### Profile Images

| Variable                            | Default                          | Description                     |
|-------------------------------------|----------------------------------|---------------------------------|
| `users_profile_images_enabled`      | `false`                          | Enable profile image deployment |
| `users_profile_images_dir`          | `/var/lib/AccountsService/icons` | Profile images directory        |
| `users_profile_images_face_symlink` | `false`                          | Create `~/.face` symlink        |

### Exclusive Mode

| Variable          | Default                        | Description                             |
|-------------------|--------------------------------|-----------------------------------------|
| `users_exclusive` | `false`                        | Remove users not in `users_list`        |
| `users_keep`      | `[root, nobody, ansible_user]` | Users to never remove in exclusive mode |

### User Schema

Each entry in `users_list` supports:

```yaml
- name: 'username'          # Required
  comment: 'Full Name'
  uid: 1001
  group: 'username'          # Primary group
  groups: ['wheel', 'docker']  # Supplementary groups
  append_groups: true        # false: set exactly `groups`
  shell: '/bin/bash'
  home: '/home/username'
  home_mode: '0700'
  create_home: true
  move_home: false
  skeleton: '/etc/skel'
  password: "{{ vault_users.username }}"
  password_lock: false
  update_password: 'always'  # on_create, always
  expires: -1                # Never (-1) or epoch timestamp
  system: false
  ssh_keys:
    - 'ssh-ed25519 AAAA... user@host'
  ssh_keys_exclusive: false
  generate_ssh_key: false
  ssh_key_type: 'ed25519'
  ssh_key_bits: 4096
  ssh_key_comment: ''
  ssh_key_passphrase: ''
  ssh_key_files:             # Deploy existing key files from the inventory
    - src: 'deploy_key'              # <inventory>/files/ssh/deploy_key
      src_public: 'deploy_key.pub'   # Public half (optional with src)
      dest: 'id_ed25519'             # ~/.ssh/id_ed25519 (public: id_ed25519.pub)
      mode: '0600'                   # Optional, private key only
    - src_public: 'agent_key.pub'    # Public half only (agent-held key)
      dest: 'id_agent'               # ~/.ssh/id_agent.pub, no private key file
  environment:               # Login shell variables for this user only
    HTTP_PROXY: 'http://proxy.example.com:3128'
  umask: '0027'              # Login shell umask for this user only
  profile_image: ''          # Path to image file
  state: 'present'           # present, absent
```

### Supplementary Groups

`groups` on a `users_list` entry lists the user's supplementary groups; without
it, `users_default_groups` applies. `append_groups` (default:
`users_default_append_groups`) decides how the list is applied:

- `true` adds the user to every listed group and leaves all other memberships
  in place. Removing a group from `groups` does not remove the user from it.
- `false` sets the supplementary groups to exactly `groups`. The user leaves
  every group that is not listed. Without `groups` (and an empty
  `users_default_groups`), the user ends up with no supplementary groups.

Roles that create an application group, such as `docker`, `libvirt` or
`vboxusers`, add their users to it and leave the other memberships alone. With
`append_groups: false`, the users role removes those memberships again, so list
the application groups in `groups` as well:

```yaml
users_list:
  - name: 'johndoe'
    groups: ['wheel', 'audio', 'video', 'docker', 'libvirt']
    append_groups: false
```

To remove stale memberships, switch to replace mode once:

1. Run the play in check mode with replace mode for all users:
   `ansible-playbook <playbook> -e users_default_append_groups=false --check`.
   The `Users | Create users` task reports `changed` for every user whose
   memberships would change. It shows no diff, so compare `groups` with
   `id -nG <user>` on the host to see which groups would be dropped.
2. Add every group that has to stay to `users_list[].groups`, including
   application groups of other roles.
3. Apply the play without `--check`; the same extra var removes every
   membership that is not listed.

A per-user `append_groups: true` overrides the extra var, so users configured
that way keep their memberships during the cleanup.

### Login Shell

- `shell:` on a `users_list` entry is set on every run.
- Without `shell:`, `users_default_shell` applies when the role creates the
  account. Existing accounts keep their login shell.
- `root` accepts only bash or sh; any other value sets `/bin/bash`.
- If the shell binary does not exist, the role prints a warning and sets
  `/bin/bash` instead.

A zsh or fish configured in `shell:` must be installed before `users` runs.
`playbooks/tasks/base_system.yml` runs the install phase of the `shell` role
first:

```yaml
- name: Install shells
  ansible.builtin.import_role:
    name: marcstraube.common.shell
    tasks_from: install.yml
```

Without that order, the first run falls back to `/bin/bash` with a warning and
the next run sets the configured shell.

### Environment

`environment` sets variables for one user's login shells. The role writes all
entries into a single `/etc/profile.d/users-environment.sh`, which selects the
block for the current user with `case "$(id -un)"`; files in the users' home
directories stay untouched. The file also carries the per-user
[`umask`](#umask) and is removed when no present user has `environment` or
`umask`.

- Names are used as given and must be valid shell variable names; values are
  shell-quoted.
- `/etc/profile.d` loads alphabetically, so these values override the
  system-wide `base_environment` of the `base` role (`base-environment.sh`).
- Login shells that read `/etc/profile.d` see the variables, including
  `sudo -iu <user>` and `su - <user>`: bash and sh on all platforms, zsh where
  its system `zprofile` sources `/etc/profile` (Arch Linux, EL). Debian's zsh
  does not, and neither do fish and systemd services.

Example: an HTTP proxy for a deployment user only, while other accounts keep no
outbound access. Set both spellings, since tools differ in which one they read:

```yaml
users_list:
  - name: 'deploy'
    environment:
      http_proxy: 'http://proxy.example.com:3128'
      https_proxy: 'http://proxy.example.com:3128'
      HTTP_PROXY: 'http://proxy.example.com:3128'
      HTTPS_PROXY: 'http://proxy.example.com:3128'
```

### Umask

`umask` sets the file mode creation mask for one user's login shells, for
example for a deployment user whose files a web server reads through a shared
group while every other account keeps the strict default. The value is a
quoted octal string with three or four digits (`'0027'` or `'027'`); an
unquoted `0027` is an integer to YAML and fails the run, as does any other
value. The role writes `umask <value>` into the user's block of
`/etc/profile.d/users-environment.sh`, next to `environment`, and the file is
removed when no present user has `environment` or `umask`.

```yaml
users_list:
  - name: 'deploy'
    groups: ['webapp']       # group the web server reads through
    umask: '0027'            # new files 0640, new directories 0750
```

Non-interactive deploys do not get this umask: `rsync`, `scp` and
`ssh <host> <command>`, CI jobs, and Ansible `become_user` without a login
shell. Use the tool's own setting there instead, such as `rsync --chmod`, the
service's `UMask=`, or a `umask=` entry in the user's GECOS field, which
`pam_umask` applies where the session stack loads it (see below).

The value is not limited to masks stricter than the host default. Anything
weaker than the default of
[`marcstraube.common.pam_hardening`](https://github.com/marcstraube/ansible-collection-common/blob/main/roles/pam_hardening/README.md),
above all a last digit of `0` or `1` (world-writable files or directories),
widens access to this user's new files for all other accounts.

Scope:

- Login shells that read `/etc/profile.d`, including an SSH login with a
  shell, `su - <user>` and `sudo -iu <user>`: bash and sh on all platforms,
  zsh where its system `zprofile` sources `/etc/profile` (Arch Linux, EL).
  Debian's zsh does not read it, and neither does fish.
- Not covered: commands that start no login shell, such as `sudo -u <user>
  <command>`, `ssh <host> <command>`, cron jobs and systemd services. They keep
  the umask they inherit or get from PAM; a service sets its own `UMask=` in
  its unit or a drop-in.
- Not covered: graphical desktop sessions. Applications and the terminals
  opened in them keep the umask of the display manager, PAM and the systemd
  user manager. For a desktop account, change the host default
  (`pam_umask` of `marcstraube.common.pam_hardening`) instead.

Interplay with `marcstraube.common.pam_hardening`: that role sets the
host-wide default (`pam_umask`, default `0077`) as `UMASK` in
`/etc/login.defs`, which `pam_umask` applies during the PAM session, before
the shell starts. The login shell sources `/etc/profile.d` afterwards, so the
per-user `umask` overrides that default for this user only. This does not
depend on the PAM stack: `pam_umask`, and with it a `umask=` entry in the GECOS
field, only runs where the session stack loads it (on Arch Linux in
`system-login`, but not for `su` or `sudo`; on EL in `postlogin`, but not for
`sudo`; on Debian in `common-session` and `common-session-noninteractive`).

### Cache Subvolume

On a BTRFS home the role turns `~/.cache` of every present user into a nested
subvolume, owned by the user and its primary group with mode `0700`, through
the shared entry point of [`marcstraube.common.storage`](https://github.com/marcstraube/ansible-collection-common/blob/main/roles/storage/README.md).
The subvolume stays nested in the home, also when the home lies on the root
filesystem: the cache is disposable and may stay behind on a rollback. root and
system users are skipped, and so are homes on other filesystems. Snapshots of
the home subvolume skip nested subvolumes, so browser caches, package manager
caches and the downloads of tools such as the Hugging Face CLI stay out of
them; inside a snapshot `~/.cache` is an empty directory. The data is
disposable and gets rebuilt on demand. Cached files keep copy-on-write, so
BTRFS checksums and compression still apply to them.

The subvolume is created only when `~/.cache` is missing or an empty
directory. A populated directory is left alone, as is a symlink or another
filesystem mounted there. To move an existing user onto a subvolume:

1. Log the user out, so no program writes to `~/.cache`.
2. Move the directory aside: `mv ~/.cache ~/.cache.old`.
3. Run the role (`--tags users:users`), or create the subvolume by hand:
   `btrfs subvolume create ~/.cache`, then
   `chown <user>:<group> ~/.cache` and `chmod 0700 ~/.cache`.
4. Delete the old directory: `rm -rf ~/.cache.old`. Its contents are
   disposable; programs fill the new cache again.

## Tags

| Tag                    | Scope                                       |
|------------------------|---------------------------------------------|
| `users`                | All role tasks                              |
| `users:groups`         | Group management                            |
| `users:users`          | User creation/removal, `~/.cache` subvolume |
| `users:ssh-keys`       | SSH key deployment                          |
| `users:environment`    | Per-user login variables and umask          |
| `users:profile-images` | Profile image management                    |

## Example Playbook

```yaml
- name: Include users role
  ansible.builtin.include_role:
    name: marcstraube.common.users
  tags: [users]
  when: users_enabled | default(true) | bool
```

## Testing

```bash
cd roles/users
molecule test
```

Driver: `podman` | Platforms: Arch Linux, Debian Trixie, Rocky 9, Rocky 10

The `btrfs` scenario covers the `~/.cache` subvolume on a loop-mounted BTRFS
home base. It needs a kernel of its own and runs in a Vagrant VM:

```bash
cd roles/users
molecule test -s btrfs
```

Driver: `default` (Vagrant) | Platforms: Arch Linux

## Notes

- Root user receives special handling: only password, shell and SSH keys are managed; its home defaults to `/root`
- Shell validation checks if the binary exists, falls back to `/bin/bash` (see [Login Shell](#login-shell))
- Password hashing is automatic: plaintext passwords are hashed with the configured algorithm
- Use `users_password_salt` (stored in vault) for idempotent password hashing
- Profile images use AccountsService and optionally `~/.face` symlinks for DM compatibility
- Exclusive mode only affects regular users (UID 1000-59999), never system accounts
- `ssh_key_files` deploys existing keys; `generate_ssh_key` creates a new pair on the target host
- Deployed key files need the user's `.ssh` directory, which requires `users_create_ssh_dir`

## References

Related roles:

- [marcstraube.common.pam_hardening](https://github.com/marcstraube/ansible-collection-common/blob/main/roles/pam_hardening/README.md)
  — host-wide default umask through `pam_umask`
- [marcstraube.common.storage](https://github.com/marcstraube/ansible-collection-common/blob/main/roles/storage/README.md)
  — shared entry point for the `~/.cache` subvolume

External:

- [useradd(8)](https://man7.org/linux/man-pages/man8/useradd.8.html) — user account creation man page
- [login.defs(5)](https://man7.org/linux/man-pages/man5/login.defs.5.html) — shadow password suite configuration
- [Ansible Vault](https://docs.ansible.com/ansible/latest/vault_guide/index.html) — encrypting files and variables
- [pam_umask(8)](https://man7.org/linux/man-pages/man8/pam_umask.8.html) — umask from login.defs and the GECOS field

## License

MIT

## Author

Marc Straube
