# marcstraube.common.package_audit

Daily vulnerability reports of the installed packages, with the audit tool of
each platform, a systemd timer and optional delivery by mail and webhook.

## Description

Installs the audit tool of the platform and a systemd timer that runs it once
a day. Every run writes a plain text and a JSON report to the report directory
and can deliver them by mail (text) and as an HTTP POST to a webhook (JSON).

| Platform   | Tool                             | Data source                         | Lists                      |
|------------|----------------------------------|-------------------------------------|----------------------------|
| Arch Linux | `arch-audit`                     | Arch Linux Security Tracker         | Fixed and unfixed issues   |
| Debian     | `debsecan --suite <suite>`       | Debian Security Tracker             | Fixed and unfixed issues   |
| EL         | `dnf updateinfo list --security` | Security errata of the repositories | Only issues with an update |

EL lists **only issues with an available update**: the errata name the update
that fixes an issue, so a known vulnerability without an update in the
repositories does not show up there. Arch Linux and Debian also list issues
without a fix; `package_audit_only_fixed: true` limits them to fixed issues
(`arch-audit --upgradable`, `debsecan --only-fixed`) for the same scope as EL.

Debian tracks vulnerabilities per source package and debsecan names every
binary package built from it, including documentation packages (see the
CAVEATS section of debsecan(1)); the report groups them per vulnerability.

## Requirements

- ansible-core >= 2.19
- **Packages** (installed by the role): `arch-audit` (Arch Linux),
  `debsecan` (Debian, without its recommended cron and MTA packages), `jq` on
  all platforms; `curl` on Arch Linux and Debian with the webhook (EL always
  has it as a dependency of `rpm`)
- **Network**: the tools download their data (Arch Linux and Debian Security
  Tracker, the repository metadata on EL); see `package_audit_proxy`. On EL
  every run clears the cached metadata (`dnf clean metadata`) and downloads it
  again, so the report reflects the current errata rather than metadata up to
  the `metadata_expire` of each repository old
- **Mail** (only with `package_audit_email_enabled: true`): mail(1) and a
  working MTA, e.g. from
  [`marcstraube.common.mta`](https://github.com/marcstraube/ansible-collection-common/blob/main/roles/mta/README.md).
  The role installs neither.

## Supported Platforms

| Platform                  | Notes            |
|---------------------------|------------------|
| Arch Linux                | `arch-audit`     |
| Debian Trixie             | `debsecan`       |
| EL 9 (Rocky, Alma, RHEL)  | `dnf updateinfo` |
| EL 10 (Rocky, Alma, RHEL) | `dnf updateinfo` |

Arch Linux derivatives (EndeavourOS, Manjaro) and EL rebuilds (Alma, RHEL)
should work but are not actively tested. Not supported:

- Ubuntu, Mint and other Debian derivatives: debsecan knows only the Debian
  Security Tracker and Debian suites; the role fails before any change.
- Fedora: dnf5 prints `updateinfo` in a different layout that the audit script
  does not read.

## Role Variables

### Role Control

| Variable                | Default | Description                   |
|-------------------------|---------|-------------------------------|
| `package_audit_enabled` | `false` | Enable the package_audit role |

### Audit

| Variable                       | Default | Description                                     |
|--------------------------------|---------|-------------------------------------------------|
| `package_audit_only_fixed`     | `false` | Only issues with a fix (EL lists only those)    |
| `package_audit_debsecan_suite` | `''`    | Debian suite for debsecan; empty = host release |
| `package_audit_proxy`          | `''`    | HTTP(S) proxy for the vulnerability data        |

### Reports

| Variable                              | Default                  | Description              |
|---------------------------------------|--------------------------|--------------------------|
| `package_audit_report_dir`            | `/var/log/package_audit` | Report directory (below) |
| `package_audit_report_retention_days` | `90`                     | Report retention in days |

### Scheduled Audits

| Variable                               | Default | Description                                |
|----------------------------------------|---------|--------------------------------------------|
| `package_audit_timer_enabled`          | `true`  | Enable systemd timer for scheduled audits  |
| `package_audit_timer_oncalendar`       | `daily` | Timer schedule (systemd OnCalendar format) |
| `package_audit_timer_randomized_delay` | `1h`    | Randomized delay to avoid load spikes      |
| `package_audit_retry_attempts`         | `3`     | Retries of a failed audit; `0` = none      |
| `package_audit_retry_delay_minutes`    | `15`    | Minutes between the retries                |
| `package_audit_run_timeout_minutes`    | `30`    | Minutes until a hanging run is stopped     |

A failed audit (exit code `1` or `70`, a run stopped after
`package_audit_run_timeout_minutes`, e.g. a catch-up run of a laptop that
starts before the network is up) is retried by systemd (`Restart=on-failure`,
`RestartSec`); a failed delivery (exit code `2`) is not, since its report is
already written. Every failed attempt sends a failure notice (see below).
After `package_audit_retry_attempts` retries the start limit of the unit
(`StartLimitBurst` = retries + 1, `StartLimitIntervalSec` = (retries + 2) ×
(delay + timeout) minutes) refuses the next start and the unit stays failed
until the next timer run. The role fails when that interval is not shorter
than the gap between two timer runs (minus the randomized delay).

### Delivery

| Variable                               | Default | Description                      |
|----------------------------------------|---------|----------------------------------|
| `package_audit_deliver_on_issues_only` | `false` | Deliver only reports with issues |

### Email Delivery

| Variable                      | Default                                        | Description          |
|-------------------------------|------------------------------------------------|----------------------|
| `package_audit_email_enabled` | `false`                                        | Mail the text report |
| `package_audit_email_to`      | `root@localhost`                               | Email recipient      |
| `package_audit_email_subject` | `[package_audit] Package Vulnerability Report` | Subject prefix       |

### Webhook Delivery

| Variable                              | Default   | Description                           |
|---------------------------------------|-----------|---------------------------------------|
| `package_audit_webhook_enabled`       | `false`   | POST the JSON report to a webhook     |
| `package_audit_webhook_url`           | `''`      | Webhook URL (`http://` or `https://`) |
| `package_audit_webhook_authorization` | see below | Authorization header value            |
| `package_audit_webhook_proxy`         | `''`      | HTTP(S) proxy for the webhook request |

The mail subject is `<package_audit_email_subject>: <count> issue(s) on <host>`.
With the default `package_audit_deliver_on_issues_only: false` every run
delivers its report, so a missing report shows that a run failed.

When the audit fails, the configured channels get a failure notice instead of
a report, whatever `package_audit_deliver_on_issues_only` says: a mail with the
subject `<package_audit_email_subject>: audit FAILED on <host>` and the reason,
and a webhook request with
`{"host", "date", "tool", "status": "failed", "reason"}`. The unit still fails.

`package_audit_webhook_authorization` defaults to
`vault_package_audit_webhook_authorization` (empty when undefined) and holds the
whole header value, e.g. `Bearer <token>`. Webhook URL, authorization and both
proxies are written to `/etc/package_audit/package-audit.env` (root, `0600`),
which the service reads with `EnvironmentFile=`; they never show in the unit,
the script or the process list (the script hands them to curl as a
configuration on a pipe). Chat webhooks often carry their secret in the URL, so
keep the URL in the vault as well. The role tasks that handle these values do
not log them.

Over an `http://` URL the Authorization header and the report travel in clear
text; use `https://`. The role prints a warning when an Authorization header
is set for an `http://` URL to a host other than the loopback address.

## Tags

| Tag                       | Scope                                            |
|---------------------------|--------------------------------------------------|
| `package-audit`           | All role tasks                                   |
| `package-audit:install`   | Package installation                             |
| `package-audit:configure` | Environment file, report directory, audit script |
| `package-audit:service`   | Systemd service and timer                        |

## Example Playbook

```yaml
- name: Include package_audit role
  ansible.builtin.include_role:
    name: marcstraube.common.package_audit
  tags:
    - package-audit
  when: package_audit_enabled | default(false) | bool
```

### Webhook Delivery Through a Proxy

```yaml
package_audit_enabled: true
package_audit_proxy: 'http://proxy.example.com:3128'
package_audit_deliver_on_issues_only: true
package_audit_webhook_enabled: true
package_audit_webhook_url: '{{ vault_package_audit_webhook_url }}'
package_audit_webhook_proxy: 'http://proxy.example.com:3128'
```

## Testing

```bash
cd roles/package_audit
molecule test
```

Driver: `podman` | Platforms: Arch Linux, Debian Trixie, Rocky 9, Rocky 10

The scenario runs the service once against a local webhook listener and a mail
stub, and checks both reports, the delivered mail and request (body,
Authorization header), a failing webhook (exit code `2`, no retry), a failing
download through an unreachable proxy (exit code `1`, no report, failure
notices, pending retry, end of the retries at the start limit) and the
rejection of system and home directories as report directory. On Debian it checks that no MTA or cron came with debsecan.

## Notes

### Reports and Exit Codes

The timer runs `package-audit.service`, which calls
`/usr/local/bin/package-audit.sh`. Every successful audit writes
`package-audit-<YYYYmmdd-HHMMSS>.txt` and `.json` (root, `0640`) to
`package_audit_report_dir`; reports older than
`package_audit_report_retention_days` are deleted. The role sets the directory
to root, `0750`, so give it a directory of its own: it must have at least three
levels and must not be below `/bin`, `/boot`, `/dev`, `/etc`, `/lib`, `/lib64`,
`/proc`, `/run`, `/sbin`, `/sys`, `/usr`, or `/home` and `/root`, which
`ProtectHome=true` hides from the service. The local reports are a short-term
view; keep long-term evidence from the delivered reports (an archive of the
mails or webhook requests) or raise the retention.

The JSON report has the same structure on all platforms:

```json
{
  "host": "web1",
  "date": "2026-12-04T03:12:45+01:00",
  "tool": "debsecan",
  "scope": "fixed and unfixed issues (Debian Security Tracker, suite trixie)",
  "status": "ok",
  "count": 1,
  "issues": [
    {
      "id": "CVE-2026-12345",
      "packages": ["libexample1", "libexample-dev"],
      "severity": "low",
      "fixed": true,
      "cves": ["CVE-2026-12345"]
    }
  ]
}
```

| Field      | Arch Linux                     | Debian                         | EL                                    |
|------------|--------------------------------|--------------------------------|---------------------------------------|
| `id`       | Advisory group (`AVG-…`)       | Vulnerability (`CVE-…`)        | Advisory (`RLSA-…` on Rocky Linux)    |
| `packages` | Affected package names         | Affected binary packages       | Updated packages (name-version)       |
| `severity` | Tracker severity (e.g. `High`) | Urgency (e.g. `low`) or `null` | Errata severity (e.g. `Important`)    |
| `fixed`    | Fixed version available        | Fix available for the suite    | Always `true`                         |
| `cves`     | CVEs of the advisory group     | The CVE itself                 | Empty, see `dnf updateinfo info <id>` |

| Exit code | Meaning                                                                       | Unit result |
|-----------|-------------------------------------------------------------------------------|-------------|
| `0`       | Audit completed, report written and delivered                                 | success     |
| `1`       | The tool failed (e.g. no network) or its output was not understood, no report | failed      |
| `2`       | Report written, but the mail or the webhook request failed                    | failed      |
| `70`      | The script itself failed                                                      | failed      |

Issues do not fail the unit. A failed `package-audit.service` means that the
audit or its delivery did not work; the journal of the unit names the cause.

The script runs the tools with `LC_ALL=C.UTF-8`: dnf translates the severity
of the errata into the host language, which the parser would not read.

### Packaged Schedulers

- **Debian:** the `debsecan` package installs `/etc/cron.d/debsecan`, which
  mails a daily report to root while `REPORT=true` in `/etc/default/debsecan`
  (package default). The role sets `REPORT=false`, so only its own timer
  reports; the package keeps the change on upgrades.
- **Arch Linux:** the `arch-audit` package ships `arch-audit.timer`, which is
  not enabled by the package. The role leaves it alone.

## References

Related roles:

- [marcstraube.common.mta](https://github.com/marcstraube/ansible-collection-common/blob/main/roles/mta/README.md)
  — send-only MTA for the mail delivery

External:

- [arch-audit](https://gitlab.archlinux.org/archlinux/arch-audit) — Arch Linux audit tool
- [Arch Linux Security Tracker](https://security.archlinux.org/) — data source of arch-audit
- [Debian Security Tracker](https://security-tracker.debian.org/tracker/) — data source of debsecan
- debsecan(1) — Debian Security Analyzer manual page
- dnf(8) — `updateinfo` command

## License

MIT

## Author

Marc Straube
