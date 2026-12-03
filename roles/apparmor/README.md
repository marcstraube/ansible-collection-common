# marcstraube.common.apparmor

## Description

This role installs and configures AppArmor on Arch Linux and Debian systems.
It manages kernel boot parameters (GRUB), profile enforcement, custom profiles,
tunables, and the AppArmor service. RHEL/Rocky systems are not supported as
they use SELinux instead.

AppArmor requires kernel support. On first run (before reboot), profile and
service tasks are skipped gracefully. After reboot with the configured kernel
parameters, all features become active.

**Application-specific profiles** (nginx, postfix, etc.) are not managed by this
role. Each service role manages its own AppArmor profile via a
`<role>_apparmor_enabled` boolean — the service role knows its own binary path
and handles OS differences internally.

## Requirements

- ansible-core >= 2.19
- **GRUB bootloader**: Required for kernel parameter configuration
- **Kernel with AppArmor support**: All modern kernels include it

## Supported Platforms

| Platform      | Notes                          |
|---------------|--------------------------------|
| Arch Linux    | Needs GRUB LSM config + reboot |
| Debian Trixie | Active by default              |

Other distributions in the same os_family (EndeavourOS, Manjaro, Ubuntu, Mint)
should work but are not actively tested. Use distro-specific vars overrides if
needed.

## Role Variables

### Role Control

| Variable                   | Default | Description                           |
|----------------------------|---------|---------------------------------------|
| `apparmor_enabled`         | `true`  | Enable the apparmor role              |
| `apparmor_service_enabled` | `true`  | Enable and start the apparmor service |

### Boot Configuration

| Variable                | Default                | Description                                |
|-------------------------|------------------------|--------------------------------------------|
| `apparmor_boot_enabled` | `true`                 | Enable AppArmor via GRUB kernel parameters |
| `apparmor_securityfs`   | `/sys/kernel/security` | Security filesystem path (for detection)   |

### Profile Management

| Variable                     | Default | Description                      |
|------------------------------|---------|----------------------------------|
| `apparmor_enforce_profiles`  | `[]`    | Profiles to set in enforce mode  |
| `apparmor_complain_profiles` | `[]`    | Profiles to set in complain mode |
| `apparmor_disable_profiles`  | `[]`    | Profiles to disable              |

A profile in `apparmor_enforce_profiles` that is missing from `/etc/apparmor.d/`
is copied from `/usr/share/apparmor/extra-profiles/`. Upstream marks those
profiles as less mature than the ones in `/etc/apparmor.d/`; some no longer
match current software (on Arch Linux the `usr.bin.man` profile stops `man`
from reading `/etc/man_db.conf`). Test each profile in complain mode before
enforcing it. A profile that does not exist on the host is skipped without
failing the run.

### Custom Profiles

| Variable                   | Default | Description                                    |
|----------------------------|---------|------------------------------------------------|
| `apparmor_custom_profiles` | `[]`    | Custom profile definitions (see example below) |

### Tunables

| Variable            | Default | Description                                                   |
|---------------------|---------|---------------------------------------------------------------|
| `apparmor_tunables` | `{}`    | Custom tunables deployed to `/etc/apparmor.d/tunables/custom` |

### Utilities

| Variable                          | Default | Description                                          |
|-----------------------------------|---------|------------------------------------------------------|
| `apparmor_utils_enabled`          | `true`  | Install apparmor-utils (aa-status, aa-enforce, etc.) |
| `apparmor_extra_profiles_enabled` | `true`  | Install apparmor-profiles-extra                      |
| `apparmor_notify_enabled`         | `true`  | Install apparmor-notify                              |

## Tags

| Tag                 | Scope                     |
|---------------------|---------------------------|
| `apparmor`          | All role tasks            |
| `apparmor:install`  | Package installation      |
| `apparmor:kernel`   | Kernel/GRUB configuration |
| `apparmor:tunables` | Tunable management        |
| `apparmor:profiles` | Profile enforcement       |
| `apparmor:service`  | Service management        |

## Example Playbook

```yaml
- name: Include apparmor role
  ansible.builtin.include_role:
    name: marcstraube.common.apparmor
  tags:
    - apparmor
  when: apparmor_enabled | default(true) | bool
```

### Custom Profiles and Tunables

```yaml
- name: Include apparmor role
  ansible.builtin.include_role:
    name: marcstraube.common.apparmor
  vars:
    # Debian: the tcpdump package ships /etc/apparmor.d/usr.bin.tcpdump
    apparmor_enforce_profiles:
      - '/usr/bin/tcpdump'
    apparmor_complain_profiles:
      - '/usr/sbin/dnsmasq'
    apparmor_tunables:
      custom_home: '@{HOMEDIRS}=/srv/users/'
  tags:
    - apparmor
  when: apparmor_enabled | default(true) | bool
```

## Testing

```bash
cd roles/apparmor
molecule test
```

Driver: `vagrant` | Platforms: Arch Linux, Debian Trixie

## Notes

### Secure Boot / TPM Integration

On Arch Linux systems with Secure Boot, GRUB changes automatically trigger
boot file re-signing (`sbctl sign-all` or HSM signing). If TPM is bound to
PCR 4, the role warns about required TPM re-seal after reboot.

These features are controlled by variables from the `marcstraube.archlinux`
collection (`archlinux_secureboot`, `archlinux_luks_tpm`) and only activate
when those variables are defined.

### Integration with Service Roles

This role provides the AppArmor framework. Individual service roles handle their
own profiles using the `<role>_apparmor_enabled` pattern:

```yaml
# Example: nginx role adds its own AppArmor enforcement
nginx_apparmor_enabled: true
```

The service role knows its own binary path (OS-specific) and runs `aa-enforce`
internally. This avoids centralizing OS-specific binary paths in the AppArmor
role.

## References

- [AppArmor](https://apparmor.net/) — Application security framework for Linux
- [AppArmor Wiki](https://gitlab.com/apparmor/apparmor/-/wikis/home) — Documentation and community wiki

## License

MIT

## Author

Marc Straube
