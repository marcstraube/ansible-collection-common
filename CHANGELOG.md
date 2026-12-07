# Changelog

All notable changes to this collection will be documented in this file.

## 3.3.0 (2026-12-07)

<!-- Release notes generated using configuration in .github/release.yml at main -->

## What's Changed
### Features
* feat(package_management): install Arch Linux providers as dependencies by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/598
* feat(package_management): add paru PKGBUILD repositories by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/602
* feat(fail2ban): set findtime per jail by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/673
* feat(utils): add fdupes by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/674
* feat(users): set a umask per user by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/675
* feat(php): allow application files in the php-fpm AppArmor profile by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/676
* feat(package_audit): add a role for package vulnerability reports by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/677
* feat(chrony): deploy own NTP keys by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/678
* feat(multiplexer): start a tmux server per user with systemd by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/681
* feat(storage): add a shared entry point for BTRFS subvolumes by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/684
* feat(libvirt): keep VM images in their own NoCOW subvolume on BTRFS by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/685
* feat(openssh): warn about foreign drop-ins with Match blocks by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/687
### Bug Fixes
* fix(package_management): set up path repositories like the clone dir by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/605
* fix(openssh): override AuthorizedKeysCommand with /usr/bin/true by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/689
* fix(hardware_tokens): install pcsc-tools on EL 10 by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/690
* fix(rkhunter): support EL 10 and run the script check with hashes in verify by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/691
### Code Refactoring
* refactor(package_management): drop the aur_shared group by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/606
* refactor(openssh): manage sshd_config as a whole by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/672
### Documentation
* docs(migration): move the aur_builder section to Unreleased by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/692


**Full Changelog**: https://github.com/marcstraube/ansible-collection-common/compare/v3.2.8...v3.3.0

## 3.2.8 (2026-12-03)

<!-- Release notes generated using configuration in .github/release.yml at main -->

## What's Changed
### Bug Fixes
* fix(clamav): add the rspamd user of the platform to the clamav group by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/667


**Full Changelog**: https://github.com/marcstraube/ansible-collection-common/compare/v3.2.7...v3.2.8

## 3.2.7 (2026-12-03)

<!-- Release notes generated using configuration in .github/release.yml at main -->

## What's Changed
### Bug Fixes
* fix(clamav): listen on clamav_socket through the packaged socket unit by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/660


**Full Changelog**: https://github.com/marcstraube/ansible-collection-common/compare/v3.2.6...v3.2.7

## 3.2.6 (2026-12-03)

<!-- Release notes generated using configuration in .github/release.yml at main -->

## What's Changed
### Bug Fixes
* fix(apparmor): enforce no extra profile by default by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/654


**Full Changelog**: https://github.com/marcstraube/ansible-collection-common/compare/v3.2.5...v3.2.6

## 3.2.5 (2026-11-26)

<!-- Release notes generated using configuration in .github/release.yml at main -->

## What's Changed
### Bug Fixes
* fix(unbound): make the role work with its default settings by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/627
* fix(auditd): use the audisp-syslog plugin instead of builtin_syslog by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/635
* fix(php): allow sessions and uploads in /tmp in the AppArmor override by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/634
* fix(fail2ban): read the SOGo jail from the journal or the log file by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/637
* fix(aide): keep the check unit green on changes and report errors by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/642
* fix(rkhunter): drop the distribution false positives and report check errors by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/645


**Full Changelog**: https://github.com/marcstraube/ansible-collection-common/compare/v3.2.4...v3.2.5

## 3.2.4 (2026-11-23)

<!-- Release notes generated using configuration in .github/release.yml at main -->

## What's Changed
### Bug Fixes
* fix(pki): manage the private key directory as the ssl-cert package does by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/622


**Full Changelog**: https://github.com/marcstraube/ansible-collection-common/compare/v3.2.3...v3.2.4

## 3.2.3 (2026-11-23)

<!-- Release notes generated using configuration in .github/release.yml at main -->

## What's Changed
### Bug Fixes
* fix(php): resolve auto to the distribution's PHP version on Debian by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/617


**Full Changelog**: https://github.com/marcstraube/ansible-collection-common/compare/v3.2.2...v3.2.3

## 3.2.2 (2026-11-16)

<!-- Release notes generated using configuration in .github/release.yml at main -->

## What's Changed
### Bug Fixes
* fix(package_management): run local AUR builds as the caller by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/610


**Full Changelog**: https://github.com/marcstraube/ansible-collection-common/compare/v3.2.1...v3.2.2

## 3.2.1 (2026-11-14)

<!-- Release notes generated using configuration in .github/release.yml at main -->

## What's Changed
### Bug Fixes
* fix(users): remove the default flag that never set the become password by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/589
* fix(package_management): skip the pkgfile timer when it does not exist by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/599


**Full Changelog**: https://github.com/marcstraube/ansible-collection-common/compare/v3.2.0...v3.2.1

## 3.2.0 (2026-11-13)

<!-- Release notes generated using configuration in .github/release.yml at main -->

## What's Changed
### Features
* feat(utils): add nvtop to the system monitors by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/530
* feat(graphics): add ROCm diagnostic tools by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/531
* feat(php): set environment variables in the PHP-FPM pool by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/533
* feat(firewalld): manage custom nftables tables by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/539
* feat(graphics): add rocRAND to the AMD section by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/541
* feat(base): add a targeted kernel update with reboot by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/543
* feat(openssh): export SSH_AUTH_SOCK for the global ssh-agent by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/547
* feat(openssh): select the askpass program and export SSH_ASKPASS by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/552
* feat(users): keep ~/.cache out of home snapshots with a BTRFS subvolume by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/565
* chore(wazuh_agent): update Wazuh version to 4.14.10 by @marcstraube-bot[bot] in https://github.com/marcstraube/ansible-collection-common/pull/566
* feat(php): support several named PHP-FPM pools per version by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/575
* feat(php): link the Remi PHP-FPM log directories into /var/log by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/580
* feat(mta): fail when the full Postfix role is enabled by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/581
* feat(users): deploy a public key file without its private half by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/582
### Bug Fixes
* fix(base): install no microcode in virtual machines with auto by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/544
* fix(openssh): run the ssh-agent unit lookup in check mode by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/549
* fix(php): run Composer on the managed PHP versions by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/564
* fix(php): download composer.phar through a configurable proxy by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/579
### Code Refactoring
* refactor(build_tools,go,rust): drop the notices for unpackaged tools by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/555
* refactor(hardware_tokens): deprecate hardware_tokens_users by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/562
### Documentation
* docs(users): document append_groups as the way to replace supplementary groups by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/556


**Full Changelog**: https://github.com/marcstraube/ansible-collection-common/compare/v3.1.2...v3.2.0

## 3.1.2 (2026-11-12)

<!-- Release notes generated using configuration in .github/release.yml at main -->

## What's Changed
### Bug Fixes
* fix(php): map pdo_pgsql and iconv to the right packages on every platform by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/572


**Full Changelog**: https://github.com/marcstraube/ansible-collection-common/compare/v3.1.1...v3.1.2

## 3.1.1 (2026-11-08)

<!-- Release notes generated using configuration in .github/release.yml at main -->

## What's Changed
### Bug Fixes
* fix(hardware_tokens): skip pcsc-tools on EL 10 by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/558


**Full Changelog**: https://github.com/marcstraube/ansible-collection-common/compare/v3.1.0...v3.1.1

## 3.1.0 (2026-11-03)

<!-- Release notes generated using configuration in .github/release.yml at main -->

## What's Changed
### Features
* feat(php): allow a targeted package update with a minimum version check by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/418
* feat(base): set system-wide environment variables for login shells by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/457
* feat(users): set per-user environment variables for login shells by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/458
* feat(pki): support custom crypto-policy modules by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/464
* feat(package_management): include pacman IgnorePkg drop-ins by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/478
* feat(wazuh_agent): add Wazuh agent role by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/479
* feat(openssh): support comments on client Host blocks by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/481
* feat(package_management): add makepkg_tmpdir for noexec /tmp by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/486
* feat(libvirt): add a libvirt role by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/490
* feat(virtualbox): add a virtualbox role by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/491
* feat(vagrant): add a vagrant role by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/492
* feat: deprecate role attributes on users_list entries by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/497
* feat(users): make the users role the only owner of login shells by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/498
* feat(networkmanager): set the pre-shared key for WiFi connections by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/512
* feat(base): keep the running kernel's modules available after a kernel upgrade on Arch Linux by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/515
* feat(firewalld): purge unconfigured ports and rich rules from managed zones by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/518
* feat(clamav): allow a targeted package update by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/519
* feat(php): select non-default AppStream PHP versions on EL by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/521
* feat(vendor_packages): add a role for packages built from manually downloaded vendor files by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/523
### Bug Fixes
* fix(php): clear the dnf metadata cache before a targeted update by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/429
* fix: run the libvirt and virtualbox roles in check mode on a first run by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/503
* fix(wazuh_agent): run check mode on a host without the agent by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/517
* fix(wazuh_agent): run check mode on a sub-tag run and on a version bump by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/520
* fix(libvirt): skip starting the default network when the running kernel's modules are missing by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/522
### Code Refactoring
* refactor: make the package toggles in git and package_management install-only by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/514
### Documentation
* docs: drop the role count from the collection description by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/416


**Full Changelog**: https://github.com/marcstraube/ansible-collection-common/compare/v3.0.3...v3.1.0

## 3.0.3 (2026-11-02)

<!-- Release notes generated using configuration in .github/release.yml at main -->

## What's Changed
### Bug Fixes
* fix(networkmanager): activate the VPN autoconnect only for ethernet and WiFi by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/509


**Full Changelog**: https://github.com/marcstraube/ansible-collection-common/compare/v3.0.2...v3.0.3

## 3.0.2 (2026-11-01)

<!-- Release notes generated using configuration in .github/release.yml at main -->

## What's Changed
### Bug Fixes
* fix(users): deploy SSH keys for root to /root by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/466
* fix(package_management): route repository release package downloads through dnf_proxy by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/472
* fix(package_management): default dnf_remi_php_version to an empty string by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/474
* fix(storage): create the BTRFS top-level mount point in check mode by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/483


**Full Changelog**: https://github.com/marcstraube/ansible-collection-common/compare/v3.0.1...v3.0.2

## 3.0.1 (2026-10-25)

<!-- Release notes generated using configuration in .github/release.yml at main -->

## What's Changed
### Bug Fixes
* fix(php): deploy the ini override only to the EL php.d directory by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/431
* fix(networkmanager): skip absent connections when collecting UUIDs by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/434
* fix(pki): install the Python cryptography library by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/437
* fix(firewalld): create zones before networkmanager binds connections by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/440
* fix(mta): report pending Postfix parameter changes in check mode by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/443
* fix(btrfs): detect BTRFS and report NoCOW changes in check mode by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/445
* fix(networkmanager): retry SMB and SSHFS mounts in the background by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/447
### Documentation
* docs(readme): require version 3 in the requirements file example by @marcstraube in https://github.com/marcstraube/ansible-collection-common/pull/448


**Full Changelog**: https://github.com/marcstraube/ansible-collection-common/compare/v3.0.0...v3.0.1

## [3.0.0](https://github.com/marcstraube/ansible-collection-common/compare/v2.3.1...v3.0.0) (2026-10-19)


### ⚠ BREAKING CHANGES

* firejail_remove_package and the firejail:cleanup tag are removed. Disabling the role no longer uninstalls firejail.
* podman_storage_rootless is removed. A rootless storage location other than the podman default is set in the user's own ~/.config/containers/storage.conf.
* playbooks that reference marcstraube.common.ansible must switch to marcstraube.common.ansible_tools. ansible_enabled is no longer read; use ansible_tools_enabled.
* give yay the shared clone directory paru already had ([#321](https://github.com/marcstraube/ansible-collection-common/issues/321))
* write Debian repositories in deb822 format ([#320](https://github.com/marcstraube/ansible-collection-common/issues/320))
* gate initial user_config_mode on config existence ([#314](https://github.com/marcstraube/ansible-collection-common/issues/314))
* **base:** remove zip and unzip from the default packages ([#313](https://github.com/marcstraube/ansible-collection-common/issues/313))

### Features

* **base:** manage a login message in /etc/motd.d ([#365](https://github.com/marcstraube/ansible-collection-common/issues/365)) ([44e7c78](https://github.com/marcstraube/ansible-collection-common/commit/44e7c7829032e4e08a6b37e1d6e40c6320332c11))
* **build_tools:** add a role for build systems and the C/C++ toolchain ([#403](https://github.com/marcstraube/ansible-collection-common/issues/403)) ([1a087ce](https://github.com/marcstraube/ansible-collection-common/commit/1a087ce582d4263cd6db325dc30868312592bfbe)), closes [#395](https://github.com/marcstraube/ansible-collection-common/issues/395)
* expose role sub-tags from the base system task file ([#319](https://github.com/marcstraube/ansible-collection-common/issues/319)) ([b8be517](https://github.com/marcstraube/ansible-collection-common/commit/b8be5173c7ae50ffdaedf4bd3fc832ed0f793dfe)), closes [#311](https://github.com/marcstraube/ansible-collection-common/issues/311)
* gate initial user_config_mode on config existence ([#314](https://github.com/marcstraube/ansible-collection-common/issues/314)) ([ff7dd64](https://github.com/marcstraube/ansible-collection-common/commit/ff7dd648aabe82649c44896a1066d02638e335df)), closes [#263](https://github.com/marcstraube/ansible-collection-common/issues/263)
* **git:** add role for version control tooling ([#300](https://github.com/marcstraube/ansible-collection-common/issues/300)) ([4a0ee4a](https://github.com/marcstraube/ansible-collection-common/commit/4a0ee4aca2d7b716179a3ba72ea53ad7ee413fc5)), closes [#299](https://github.com/marcstraube/ansible-collection-common/issues/299)
* give yay the shared clone directory paru already had ([#321](https://github.com/marcstraube/ansible-collection-common/issues/321)) ([f910ff9](https://github.com/marcstraube/ansible-collection-common/commit/f910ff91e91a91a2bf7e9b6130ec73d08a9ea06e)), closes [#229](https://github.com/marcstraube/ansible-collection-common/issues/229)
* **gnupg:** enable SSH support without exporting SSH_AUTH_SOCK ([#357](https://github.com/marcstraube/ansible-collection-common/issues/357)) ([47fe41f](https://github.com/marcstraube/ansible-collection-common/commit/47fe41f3be09d3e53fc83ff392070fc34b2f7c29))
* **go:** add a role for the Go toolchain ([#401](https://github.com/marcstraube/ansible-collection-common/issues/401)) ([af03e79](https://github.com/marcstraube/ansible-collection-common/commit/af03e799db9db0f50c91413b9cc43850f7198661)), closes [#393](https://github.com/marcstraube/ansible-collection-common/issues/393)
* **java:** add a role for OpenJDK ([#402](https://github.com/marcstraube/ansible-collection-common/issues/402)) ([6a270b2](https://github.com/marcstraube/ansible-collection-common/commit/6a270b2abfeb58a44d687242b0bf0e9f3a6c868a)), closes [#394](https://github.com/marcstraube/ansible-collection-common/issues/394)
* **kubernetes:** add a role for kubectl, helm and minikube ([#387](https://github.com/marcstraube/ansible-collection-common/issues/387)) ([dd8f1e5](https://github.com/marcstraube/ansible-collection-common/commit/dd8f1e52cdbe567f20b094108dbd4782826fdb2d)), closes [#335](https://github.com/marcstraube/ansible-collection-common/issues/335)
* **openssh:** add Host blocks and per-user client config ([#352](https://github.com/marcstraube/ansible-collection-common/issues/352)) ([93518ee](https://github.com/marcstraube/ansible-collection-common/commit/93518eeffdfa0b436d1f4b3b501342ab1a702522))
* **php:** add php_ini_extra_settings for arbitrary ini directives ([#326](https://github.com/marcstraube/ansible-collection-common/issues/326)) ([19f01db](https://github.com/marcstraube/ansible-collection-common/commit/19f01db5179509e8a9dafcbf4b8af9658c89d3b6)), closes [#324](https://github.com/marcstraube/ansible-collection-common/issues/324)
* **php:** harden expose_php and session ini defaults ([#327](https://github.com/marcstraube/ansible-collection-common/issues/327)) ([c2ed94a](https://github.com/marcstraube/ansible-collection-common/commit/c2ed94aa0309f887685b2e1b22c641c2f1cf5cad)), closes [#325](https://github.com/marcstraube/ansible-collection-common/issues/325)
* **pki:** notify consumers when certificate material changes ([#330](https://github.com/marcstraube/ansible-collection-common/issues/330)) ([2ea0cd2](https://github.com/marcstraube/ansible-collection-common/commit/2ea0cd238a7ead87de94e240af79cf0e1b7c4eb8)), closes [#323](https://github.com/marcstraube/ansible-collection-common/issues/323)
* **pki:** record certificate changes for consumers in later plays ([#408](https://github.com/marcstraube/ansible-collection-common/issues/408)) ([f991451](https://github.com/marcstraube/ansible-collection-common/commit/f991451e0b417460089b2e51df9baa4671ba6724))
* **podman:** add passwordless sudo for podman ([#355](https://github.com/marcstraube/ansible-collection-common/issues/355)) ([17dffb4](https://github.com/marcstraube/ansible-collection-common/commit/17dffb4d0d709919f0bc9c250f1aab6184d5e701))
* **podman:** keep rootless storage out of home snapshots ([#379](https://github.com/marcstraube/ansible-collection-common/issues/379)) ([4758a90](https://github.com/marcstraube/ansible-collection-common/commit/4758a904f7a7f423c7ba0f35d1f77874d616e677)), closes [#377](https://github.com/marcstraube/ansible-collection-common/issues/377)
* **python:** add tooling toggles ([#406](https://github.com/marcstraube/ansible-collection-common/issues/406)) ([895e822](https://github.com/marcstraube/ansible-collection-common/commit/895e8227d157417ccafd4bd31313f8244f0e15bd)), closes [#398](https://github.com/marcstraube/ansible-collection-common/issues/398)
* **rust:** add a role for the Rust toolchain ([#399](https://github.com/marcstraube/ansible-collection-common/issues/399)) ([5f50a31](https://github.com/marcstraube/ansible-collection-common/commit/5f50a31bb1bab4ad9f5f1c56ee4765f81f38cc60)), closes [#392](https://github.com/marcstraube/ansible-collection-common/issues/392)
* **security_scanners:** add a role for supply-chain and secret scanners ([#404](https://github.com/marcstraube/ansible-collection-common/issues/404)) ([3189962](https://github.com/marcstraube/ansible-collection-common/commit/3189962f324a78715751f571c2fc3a9ee4754b02)), closes [#396](https://github.com/marcstraube/ansible-collection-common/issues/396)
* **storage:** add an installer mode for provisioning below a chroot ([#367](https://github.com/marcstraube/ansible-collection-common/issues/367)) ([3c289f2](https://github.com/marcstraube/ansible-collection-common/commit/3c289f26c3730d48c083ca2f4b49fcfefc91645e))
* **storage:** add role for additional data disks ([#362](https://github.com/marcstraube/ansible-collection-common/issues/362)) ([f8b99d1](https://github.com/marcstraube/ansible-collection-common/commit/f8b99d1b06eac20ceee0285a79dab201518a0d35))
* **users:** deploy SSH key files from the inventory ([#316](https://github.com/marcstraube/ansible-collection-common/issues/316)) ([24f4352](https://github.com/marcstraube/ansible-collection-common/commit/24f4352b4601d9a5c24b7387ab8fa8cd0c9bc2df)), closes [#315](https://github.com/marcstraube/ansible-collection-common/issues/315)
* **utils:** add a developer tools category ([#405](https://github.com/marcstraube/ansible-collection-common/issues/405)) ([c9c5905](https://github.com/marcstraube/ansible-collection-common/commit/c9c5905da18d607066aa3bf3372629689992b2bb)), closes [#397](https://github.com/marcstraube/ansible-collection-common/issues/397)


### Bug Fixes

* **aide:** restore AIDE package on Arch Linux ([#312](https://github.com/marcstraube/ansible-collection-common/issues/312)) ([97369bb](https://github.com/marcstraube/ansible-collection-common/commit/97369bb5cec3046e90dabc1760a9371ebd33b941)), closes [#297](https://github.com/marcstraube/ansible-collection-common/issues/297)
* drop rootless_storage_path from podman storage.conf ([#376](https://github.com/marcstraube/ansible-collection-common/issues/376)) ([f86be29](https://github.com/marcstraube/ansible-collection-common/commit/f86be2934a77f40aa9a330551ba1da3801c3043a)), closes [#372](https://github.com/marcstraube/ansible-collection-common/issues/372)
* **firewalld:** enable custom services in the run that defines them ([#359](https://github.com/marcstraube/ansible-collection-common/issues/359)) ([c254b3b](https://github.com/marcstraube/ansible-collection-common/commit/c254b3bf4e70b6015d1c6e125b7a66a71703a422))
* **nodejs:** install package managers from the distribution on Arch ([#344](https://github.com/marcstraube/ansible-collection-common/issues/344)) ([e136ca1](https://github.com/marcstraube/ansible-collection-common/commit/e136ca18c319adbbb8da5cfea1144d9e5bfd7e97)), closes [#343](https://github.com/marcstraube/ansible-collection-common/issues/343)
* **openssh:** keep moduli filtered across openssh upgrades on Arch ([#349](https://github.com/marcstraube/ansible-collection-common/issues/349)) ([dd639b5](https://github.com/marcstraube/ansible-collection-common/commit/dd639b57fed1c8526f33223d7014f050ab3f014d)), closes [#348](https://github.com/marcstraube/ansible-collection-common/issues/348)
* **openssh:** own AuthorizedKeysCommand ahead of distribution drop-ins ([#347](https://github.com/marcstraube/ansible-collection-common/issues/347)) ([b3ca6cc](https://github.com/marcstraube/ansible-collection-common/commit/b3ca6cc3fb0499b8aed384c4431bfcd7d6e71417)), closes [#346](https://github.com/marcstraube/ansible-collection-common/issues/346)
* **package_management:** import distribution GPG key without rpm_key ([#308](https://github.com/marcstraube/ansible-collection-common/issues/308)) ([f22f181](https://github.com/marcstraube/ansible-collection-common/commit/f22f181a3c420d2953da83434a7418d926eeeec1)), closes [#307](https://github.com/marcstraube/ansible-collection-common/issues/307)
* **package_management:** let the AUR helper wrappers exec directly when called by the builder ([#340](https://github.com/marcstraube/ansible-collection-common/issues/340)) ([01467e7](https://github.com/marcstraube/ansible-collection-common/commit/01467e7c879ec7e502fe8ea42693c2a8e1d73591)), closes [#338](https://github.com/marcstraube/ansible-collection-common/issues/338)
* **package_management:** stop re-signing custom repository keys on every run ([#342](https://github.com/marcstraube/ansible-collection-common/issues/342)) ([e0edee8](https://github.com/marcstraube/ansible-collection-common/commit/e0edee8e7c7d58023ff2aad157058a433a498e61)), closes [#341](https://github.com/marcstraube/ansible-collection-common/issues/341)
* **php:** give PHP errors a defined log destination ([#339](https://github.com/marcstraube/ansible-collection-common/issues/339)) ([f9f8267](https://github.com/marcstraube/ansible-collection-common/commit/f9f826724af79115dbb2cd43743194513422fd04)), closes [#337](https://github.com/marcstraube/ansible-collection-common/issues/337)
* **php:** install and enable the extensions each platform actually needs ([#332](https://github.com/marcstraube/ansible-collection-common/issues/332)) ([c5a53fe](https://github.com/marcstraube/ansible-collection-common/commit/c5a53fe94baf1ffdca73f590ff0106ce5e3e56dd)), closes [#331](https://github.com/marcstraube/ansible-collection-common/issues/331)
* **php:** reload PHP-FPM after the ini drop-in changes ([#329](https://github.com/marcstraube/ansible-collection-common/issues/329)) ([e3a5f0b](https://github.com/marcstraube/ansible-collection-common/commit/e3a5f0bba45437acc2fa64b67dbfb1874206e0c4)), closes [#328](https://github.com/marcstraube/ansible-collection-common/issues/328)
* **podman:** leave graphroot unset on podman 6 so rootless users keep their own storage ([#381](https://github.com/marcstraube/ansible-collection-common/issues/381)) ([6c11c67](https://github.com/marcstraube/ansible-collection-common/commit/6c11c672c83a994b80339690b7cddc31ccfd68f9)), closes [#380](https://github.com/marcstraube/ansible-collection-common/issues/380)
* **podman:** read the podman version in check mode ([#390](https://github.com/marcstraube/ansible-collection-common/issues/390)) ([30121c5](https://github.com/marcstraube/ansible-collection-common/commit/30121c53a7eaf8a867599a5691a7c9e05afab57a)), closes [#389](https://github.com/marcstraube/ansible-collection-common/issues/389)
* **storage:** keep volumes usable after a system reinstall ([#371](https://github.com/marcstraube/ansible-collection-common/issues/371)) ([a20614c](https://github.com/marcstraube/ansible-collection-common/commit/a20614ce2326d1f8aa5da9ddfd6d427eee9ea835))
* **sudo:** keep sudoers drop-ins of other collection roles on purge ([#354](https://github.com/marcstraube/ansible-collection-common/issues/354)) ([5f822b7](https://github.com/marcstraube/ansible-collection-common/commit/5f822b78df56645759c97c6040ae388a6fd864e6))


### Code Refactoring

* **base:** remove zip and unzip from the default packages ([#313](https://github.com/marcstraube/ansible-collection-common/issues/313)) ([2491c8f](https://github.com/marcstraube/ansible-collection-common/commit/2491c8fd49c6d274e1631c4b2d7e1ca161675fe4)), closes [#197](https://github.com/marcstraube/ansible-collection-common/issues/197)
* read role toggles without default() in base_system.yml ([#374](https://github.com/marcstraube/ansible-collection-common/issues/374)) ([44bb6e8](https://github.com/marcstraube/ansible-collection-common/commit/44bb6e8fe3ae2afbcfa40832d6910b3f36358741)), closes [#368](https://github.com/marcstraube/ansible-collection-common/issues/368)
* remove the firejail cleanup path ([#378](https://github.com/marcstraube/ansible-collection-common/issues/378)) ([df2bb2c](https://github.com/marcstraube/ansible-collection-common/commit/df2bb2c4507e7e3948c7bbacfcad7d2278a12b7a)), closes [#375](https://github.com/marcstraube/ansible-collection-common/issues/375)
* rename the ansible role to ansible_tools ([#373](https://github.com/marcstraube/ansible-collection-common/issues/373)) ([ddae5e5](https://github.com/marcstraube/ansible-collection-common/commit/ddae5e518f60c95c05c91732d82153dae9a9ef3a)), closes [#369](https://github.com/marcstraube/ansible-collection-common/issues/369)
* write Debian repositories in deb822 format ([#320](https://github.com/marcstraube/ansible-collection-common/issues/320)) ([291c0b9](https://github.com/marcstraube/ansible-collection-common/commit/291c0b932bc10aa8bfc431647c56ea7cb2cdc2fd)), closes [#318](https://github.com/marcstraube/ansible-collection-common/issues/318)


### Documentation

* describe the five-level OS vars lookup in CLAUDE.md ([#364](https://github.com/marcstraube/ansible-collection-common/issues/364)) ([95ef9ad](https://github.com/marcstraube/ansible-collection-common/commit/95ef9ad12ae23522c6e3cd7b97ebcf4f09b7c4f2))
* **networkmanager:** name the tunnel backend VPN auto-connect expects ([#412](https://github.com/marcstraube/ansible-collection-common/issues/412)) ([c8da038](https://github.com/marcstraube/ansible-collection-common/commit/c8da038f979563c215769c1ef08a2f40a7aaad84))
* **nodejs:** document the pnpm/yarn migration on Arch Linux ([#345](https://github.com/marcstraube/ansible-collection-common/issues/345)) ([dc3f58e](https://github.com/marcstraube/ansible-collection-common/commit/dc3f58ea8a8e786e913fe6074148a8683c9fb471)), closes [#343](https://github.com/marcstraube/ansible-collection-common/issues/343)
* update stale role documentation for the current collection layout ([#317](https://github.com/marcstraube/ansible-collection-common/issues/317)) ([e6952a2](https://github.com/marcstraube/ansible-collection-common/commit/e6952a2e718e7373f3e23913643ca89ebb8254c6)), closes [#306](https://github.com/marcstraube/ansible-collection-common/issues/306)

## [2.3.1](https://github.com/marcstraube/ansible-collection-common/compare/v2.3.0...v2.3.1) (2026-07-30)


### Bug Fixes

* **package_management:** make the shared paru clone cache usable for manual upgrades ([#291](https://github.com/marcstraube/ansible-collection-common/issues/291)) ([2164d88](https://github.com/marcstraube/ansible-collection-common/commit/2164d88d67e298c97bbce055d52d5040e07ca272)), closes [#290](https://github.com/marcstraube/ansible-collection-common/issues/290)

## [2.3.0](https://github.com/marcstraube/ansible-collection-common/compare/v2.2.1...v2.3.0) (2026-07-23)


### Features

* **hardening:** optional /proc hidepid mounting for servers ([#285](https://github.com/marcstraube/ansible-collection-common/issues/285)) ([a5c1688](https://github.com/marcstraube/ansible-collection-common/commit/a5c1688a32695afc263b82db66aaf96b32fdaba1))
* **mta:** add send-only system mail role (Postfix null client) ([#276](https://github.com/marcstraube/ansible-collection-common/issues/276)) ([8a29762](https://github.com/marcstraube/ansible-collection-common/commit/8a2976205e6c8000e075d59439b2214f41fde842)), closes [#275](https://github.com/marcstraube/ansible-collection-common/issues/275)


### Bug Fixes

* **base_system:** run networkmanager before firewalld to avoid SSH lockout ([#271](https://github.com/marcstraube/ansible-collection-common/issues/271)) ([dab619c](https://github.com/marcstraube/ansible-collection-common/commit/dab619c9e8f6197c67fb9fcc02c1c6c4938078cf)), closes [#270](https://github.com/marcstraube/ansible-collection-common/issues/270)
* **package_management:** keep AUR-built package file modes intact on hardened hosts ([#287](https://github.com/marcstraube/ansible-collection-common/issues/287)) ([4aca39c](https://github.com/marcstraube/ansible-collection-common/commit/4aca39c4c471efb3e7e3b4ef679027caece18f25))
* **package_management:** make the shared paru clone directory usable for the builder user ([#283](https://github.com/marcstraube/ansible-collection-common/issues/283)) ([c78817f](https://github.com/marcstraube/ansible-collection-common/commit/c78817fb7e635d43cd6ba88fefd524770e4db133))
* **php:** repair versioned AUR PHP deployment (install transaction and AppArmor) ([#282](https://github.com/marcstraube/ansible-collection-common/issues/282)) ([abbcd9c](https://github.com/marcstraube/ansible-collection-common/commit/abbcd9c24feb6cc272ddffb41c10f9c66865464e))
* **python:** declare python3-packaging for the EL pip module ([#269](https://github.com/marcstraube/ansible-collection-common/issues/269)) ([d24e140](https://github.com/marcstraube/ansible-collection-common/commit/d24e140e45a6165ebbf3001f5669ee53d8d4469a)), closes [#268](https://github.com/marcstraube/ansible-collection-common/issues/268)
* **shell:** only configure starship where the package is installed ([#274](https://github.com/marcstraube/ansible-collection-common/issues/274)) ([23571f7](https://github.com/marcstraube/ansible-collection-common/commit/23571f7a2d61907a1b76d376f899e28651f44b68)), closes [#273](https://github.com/marcstraube/ansible-collection-common/issues/273)

## [2.2.1](https://github.com/marcstraube/ansible-collection-common/compare/v2.2.0...v2.2.1) (2026-07-10)


### Bug Fixes

* replace hardcoded aur_builder with aur_builder_user variable ([#265](https://github.com/marcstraube/ansible-collection-common/issues/265)) ([bc91bad](https://github.com/marcstraube/ansible-collection-common/commit/bc91bad07411e7699dec01d3dd5f035b411c01ca))

## [2.2.0](https://github.com/marcstraube/ansible-collection-common/compare/v2.1.1...v2.2.0) (2026-07-07)


### Features

* add wait_for_connection recovery timeout to firewalld and wireguard ([#258](https://github.com/marcstraube/ansible-collection-common/issues/258)) ([3c6685b](https://github.com/marcstraube/ansible-collection-common/commit/3c6685bf508ce6f80775e5b6aa81b2c8b3e21299))
* **networkmanager:** add zone option for firewalld zone assignment ([#234](https://github.com/marcstraube/ansible-collection-common/issues/234)) ([98d7b03](https://github.com/marcstraube/ansible-collection-common/commit/98d7b030d433895e96cdc04f9f69a2774bdcc3ba))
* **openssh:** add optional SSH client tools (sshm, mosh, sshfs, autossh) ([#261](https://github.com/marcstraube/ansible-collection-common/issues/261)) ([854ed63](https://github.com/marcstraube/ansible-collection-common/commit/854ed63858c72d8227c571976bf3ad557fd31277))
* **package_management:** add makepkg_devtools_enabled toggle ([#243](https://github.com/marcstraube/ansible-collection-common/issues/243)) ([8db4180](https://github.com/marcstraube/ansible-collection-common/commit/8db41802d0e73fb90111e0cfb695579a6fea27d0))
* **package_management:** add makepkg_nvchecker_enabled toggle ([#250](https://github.com/marcstraube/ansible-collection-common/issues/250)) ([96272c4](https://github.com/marcstraube/ansible-collection-common/commit/96272c48799ce0a0b3420424a3f5c06a9afc7ab4)), closes [#231](https://github.com/marcstraube/ansible-collection-common/issues/231)
* **php:** add pcov to the extension map ([#253](https://github.com/marcstraube/ansible-collection-common/issues/253)) ([9410da8](https://github.com/marcstraube/ansible-collection-common/commit/9410da860f01a05bc87d414ec27f110440c5586f)), closes [#217](https://github.com/marcstraube/ansible-collection-common/issues/217)


### Bug Fixes

* **networkmanager:** reload daemon config instead of restarting to preserve SSH ([#239](https://github.com/marcstraube/ansible-collection-common/issues/239)) ([c2f5bdc](https://github.com/marcstraube/ansible-collection-common/commit/c2f5bdc2a5f98d6b1218d7282b2e63d2ef3d680e)), closes [#238](https://github.com/marcstraube/ansible-collection-common/issues/238)
* **nodejs:** don't fail verify in check mode when Node.js is absent ([#237](https://github.com/marcstraube/ansible-collection-common/issues/237)) ([5563c39](https://github.com/marcstraube/ansible-collection-common/commit/5563c397a1c819505096a64e07ee3fe93cd540ab))
* **package_management:** grant aur_shared access to paru clone dir via ACLs ([#262](https://github.com/marcstraube/ansible-collection-common/issues/262)) ([7ffb05e](https://github.com/marcstraube/ansible-collection-common/commit/7ffb05e9fd658e5b4e77bbf085da03e093bc51ef))
* **php:** recompute per-version Remi facts in configure and service phases ([#255](https://github.com/marcstraube/ansible-collection-common/issues/255)) ([8730123](https://github.com/marcstraube/ansible-collection-common/commit/8730123a9afb523f43c7623aec61c0109a557cca)), closes [#254](https://github.com/marcstraube/ansible-collection-common/issues/254) [#192](https://github.com/marcstraube/ansible-collection-common/issues/192)
* **php:** resolve Remi extensions to versioned SCL package names ([#252](https://github.com/marcstraube/ansible-collection-common/issues/252)) ([a54b7b3](https://github.com/marcstraube/ansible-collection-common/commit/a54b7b3049caa08dbb58172bf36baa79eddf8a92)), closes [#246](https://github.com/marcstraube/ansible-collection-common/issues/246)


### Documentation

* **package_management:** fix Debian repo table markdownlint line-length ([#242](https://github.com/marcstraube/ansible-collection-common/issues/242)) ([0fb6754](https://github.com/marcstraube/ansible-collection-common/commit/0fb6754d8899e42f40883a94520b7c8cd8e7314b))

## [2.1.1](https://github.com/marcstraube/ansible-collection-common/compare/v2.1.0...v2.1.1) (2026-06-12)


### Bug Fixes

* **base:** use OS-specific binary and path for GRUB regeneration handler ([#219](https://github.com/marcstraube/ansible-collection-common/issues/219)) ([84007fc](https://github.com/marcstraube/ansible-collection-common/commit/84007fc57147575dd6601ab4a831d812a58147c2)), closes [#218](https://github.com/marcstraube/ansible-collection-common/issues/218)
* **hardening:** restart PrivateTmp services after /var/tmp bind change ([#224](https://github.com/marcstraube/ansible-collection-common/issues/224)) ([8384b84](https://github.com/marcstraube/ansible-collection-common/commit/8384b842e9d4e9e3adbfd2dc7d9f9f852cb3a558)), closes [#223](https://github.com/marcstraube/ansible-collection-common/issues/223)
* **nodejs:** pre-create global node_modules directory with mode 0755 ([#226](https://github.com/marcstraube/ansible-collection-common/issues/226)) ([41965d3](https://github.com/marcstraube/ansible-collection-common/commit/41965d35482830310a022b2fba4e4a5cbf36c58e)), closes [#225](https://github.com/marcstraube/ansible-collection-common/issues/225)
* **python:** honor optional HTTP(S) proxy for pipx bootstrap pip install ([#222](https://github.com/marcstraube/ansible-collection-common/issues/222)) ([90ddaa2](https://github.com/marcstraube/ansible-collection-common/commit/90ddaa20b58767001bbd2afd19b29199f322d081)), closes [#221](https://github.com/marcstraube/ansible-collection-common/issues/221)

## [2.1.0](https://github.com/marcstraube/ansible-collection-common/compare/v2.0.0...v2.1.0) (2026-06-11)


### Features

* **docker:** make Wait-for-connection timeout configurable ([#202](https://github.com/marcstraube/ansible-collection-common/issues/202)) ([0ba3e2b](https://github.com/marcstraube/ansible-collection-common/commit/0ba3e2bece8e38edb48387b27c9868e1f89702db)), closes [#165](https://github.com/marcstraube/ansible-collection-common/issues/165)
* **package_management:** apt_non_free toggle for Debian default sources ([#195](https://github.com/marcstraube/ansible-collection-common/issues/195)) ([6b58470](https://github.com/marcstraube/ansible-collection-common/commit/6b5847097355e8da4309ea826188324fe107bd08))
* **roles:** add minor-version level to with_first_found vars lookup ([#206](https://github.com/marcstraube/ansible-collection-common/issues/206)) ([0ab916e](https://github.com/marcstraube/ansible-collection-common/commit/0ab916eac387fe6f97eb408da8f54a30a7be8ba8)), closes [#135](https://github.com/marcstraube/ansible-collection-common/issues/135)
* **utils:** add Archive / Compression section ([#196](https://github.com/marcstraube/ansible-collection-common/issues/196)) ([cbfc7aa](https://github.com/marcstraube/ansible-collection-common/commit/cbfc7aa9833a7ede9dff193bceef2f4e098b2a8c))


### Bug Fixes

* **aide:** drop stale vars/RedHat-9.yml after EPEL AIDE 0.19 upgrade ([#208](https://github.com/marcstraube/ansible-collection-common/issues/208)) ([6c32fa3](https://github.com/marcstraube/ansible-collection-common/commit/6c32fa39f8e3ada42e9e07c317b1755338829067)), closes [#207](https://github.com/marcstraube/ansible-collection-common/issues/207)
* **base:** default base_bootloader per OS (grub on RHEL/Debian, systemd-boot on Arch) ([#180](https://github.com/marcstraube/ansible-collection-common/issues/180)) ([c9d79d9](https://github.com/marcstraube/ansible-collection-common/commit/c9d79d9c4a7d44063140aab765827169ed4c834e))
* **docker:** refresh dnf cache after repo add and skip install when repo missing ([#189](https://github.com/marcstraube/ansible-collection-common/issues/189)) ([92d6b91](https://github.com/marcstraube/ansible-collection-common/commit/92d6b919e08bdff38744108b8e2d734f83c95b34))
* **gnupg:** make paperkey a Layer-1 no-op on EL (not in EPEL 9/10) ([#187](https://github.com/marcstraube/ansible-collection-common/issues/187)) ([6e4fb4c](https://github.com/marcstraube/ansible-collection-common/commit/6e4fb4cefa3c5fcb67ba32239ed27d8f76a75291))
* **hardening:** preserve existing /tmp instead of force-converting to tmpfs ([#183](https://github.com/marcstraube/ansible-collection-common/issues/183)) ([d48f173](https://github.com/marcstraube/ansible-collection-common/commit/d48f173a8875cba7d2073fdd33d0442f73f4eb69))
* **nodejs:** probe node/npm versions in check mode ([#199](https://github.com/marcstraube/ansible-collection-common/issues/199)) ([6829a4c](https://github.com/marcstraube/ansible-collection-common/commit/6829a4c8ddc9965efcd22ff33727fd5e680114b7))
* **php:** split Arch extension map by official vs AUR layout ([#201](https://github.com/marcstraube/ansible-collection-common/issues/201)) ([c5a9c87](https://github.com/marcstraube/ansible-collection-common/commit/c5a9c872d491123be37b28cfa5ce30e187b0d15b)), closes [#200](https://github.com/marcstraube/ansible-collection-common/issues/200)
* **php:** support AppStream and Remi on RHEL via php_redhat_repo ([#191](https://github.com/marcstraube/ansible-collection-common/issues/191)) ([6153132](https://github.com/marcstraube/ansible-collection-common/commit/615313277717829c4b7966b216829c8d6338bb79))
* **resolved:** skip service and symlink tasks when systemd-resolved unit is missing ([#185](https://github.com/marcstraube/ansible-collection-common/issues/185)) ([b38bab9](https://github.com/marcstraube/ansible-collection-common/commit/b38bab95cda9237038ce597a24b513c7dd20a77b))
* **templates:** make ansible_managed reference safe under ansible-core 2.23+ ([#205](https://github.com/marcstraube/ansible-collection-common/issues/205)) ([abb94d5](https://github.com/marcstraube/ansible-collection-common/commit/abb94d5f91e74399ea2aa13fc0b3fc18cc1e455b)), closes [#131](https://github.com/marcstraube/ansible-collection-common/issues/131)


### Documentation

* **migration:** adopt persistent Unreleased section (Keep a Changelog) ([#203](https://github.com/marcstraube/ansible-collection-common/issues/203)) ([e22afbf](https://github.com/marcstraube/ansible-collection-common/commit/e22afbfb68b828c2d0793ad63b56cfabc801a983)), closes [#162](https://github.com/marcstraube/ansible-collection-common/issues/162)
* **migration:** scope MIGRATION.md to actionable breaking changes only ([#216](https://github.com/marcstraube/ansible-collection-common/issues/216)) ([02c487f](https://github.com/marcstraube/ansible-collection-common/commit/02c487f05facf0c131a96524d84ff296b7316511)), closes [#215](https://github.com/marcstraube/ansible-collection-common/issues/215)

## [2.0.0](https://github.com/marcstraube/ansible-collection-common/compare/v1.2.0...v2.0.0) (2026-05-22)


### ⚠ BREAKING CHANGES

* bump ansible-core minimum to 2.19 + forward-compat to 2.21 ([#174](https://github.com/marcstraube/ansible-collection-common/issues/174))
* **networkmanager:** add generic settings dict for nmcli-native passthrough ([#156](https://github.com/marcstraube/ansible-collection-common/issues/156))
* **shell:** migrate shell role from marcstraube.desktop ([#137](https://github.com/marcstraube/ansible-collection-common/issues/137))
* **firejail:** disable by default + add cleanup path ([#118](https://github.com/marcstraube/ansible-collection-common/issues/118))
* **networkmanager:** remove toggle_wifi and WiFi auto-toggle dispatcher ([#114](https://github.com/marcstraube/ansible-collection-common/issues/114))
* Add NM-managed WireGuard mode for clients ([#102](https://github.com/marcstraube/ansible-collection-common/issues/102))
* Merge security and backup tasks into base_system.yml ([#96](https://github.com/marcstraube/ansible-collection-common/issues/96))
* Remove multiplexer variables from utils role ([#92](https://github.com/marcstraube/ansible-collection-common/issues/92))
* WireGuard role as standalone tunnel manager ([#83](https://github.com/marcstraube/ansible-collection-common/issues/83)) (#88)
* Change user_config_mode defaults to initial ([#62](https://github.com/marcstraube/ansible-collection-common/issues/62))
* Remove software-specific repos from package_management ([#61](https://github.com/marcstraube/ansible-collection-common/issues/61))
* Remove deprecated variable renames ([#60](https://github.com/marcstraube/ansible-collection-common/issues/60))

### Features

* Add base.yml playbook and standardize collection playbooks ([#50](https://github.com/marcstraube/ansible-collection-common/issues/50)) ([8253b35](https://github.com/marcstraube/ansible-collection-common/commit/8253b35193e495a3b3161701daec1b3f4a841cd3))
* Add multiplexer role (tmux, zellij) ([#52](https://github.com/marcstraube/ansible-collection-common/issues/52)) ([3a93988](https://github.com/marcstraube/ansible-collection-common/commit/3a9398887c6b04e2271736547b291f9ede73efd2))
* Add systemd-resolved role and reorganize networking stack ([#91](https://github.com/marcstraube/ansible-collection-common/issues/91)) ([ee8c08a](https://github.com/marcstraube/ansible-collection-common/commit/ee8c08a0ccdba368a9c2262db242e3f43cfce7b3))
* **ci:** add drift-detection workflow for Layer-1-no-op'd packages ([#171](https://github.com/marcstraube/ansible-collection-common/issues/171)) ([27e47a5](https://github.com/marcstraube/ansible-collection-common/commit/27e47a5db749dfeea2313291466e6a4a56e237a7)), closes [#169](https://github.com/marcstraube/ansible-collection-common/issues/169)
* **networkmanager:** add generic settings dict for nmcli-native passthrough ([#156](https://github.com/marcstraube/ansible-collection-common/issues/156)) ([8a56a9f](https://github.com/marcstraube/ansible-collection-common/commit/8a56a9f540a9d33153db4cdf26232b031fb3710d)), closes [#153](https://github.com/marcstraube/ansible-collection-common/issues/153)
* **networkmanager:** assert UUIDs collected for all configured connections ([#124](https://github.com/marcstraube/ansible-collection-common/issues/124)) ([8b6a2ff](https://github.com/marcstraube/ansible-collection-common/commit/8b6a2ffbb7922dec14477761ea3381ad4e6d56e4)), closes [#121](https://github.com/marcstraube/ansible-collection-common/issues/121)
* **playbooks:** Add system_update task file for Arch partial-upgrade safety ([#110](https://github.com/marcstraube/ansible-collection-common/issues/110)) ([22fc70e](https://github.com/marcstraube/ansible-collection-common/commit/22fc70e009fd0d9a5badeedb34abea95d6be3adc))
* **shell:** add atuin, ble.sh, and bash-preexec toggles ([#146](https://github.com/marcstraube/ansible-collection-common/issues/146)) ([9368c2c](https://github.com/marcstraube/ansible-collection-common/commit/9368c2cc8f8afc0391d728013b3c19b6c03eb2aa)), closes [#133](https://github.com/marcstraube/ansible-collection-common/issues/133)
* **shell:** include fish in shell_zoxide_shells default ([#150](https://github.com/marcstraube/ansible-collection-common/issues/150)) ([c524f5f](https://github.com/marcstraube/ansible-collection-common/commit/c524f5fb46f482c77c9ae41a4fcf9b7afe2e152f)), closes [#149](https://github.com/marcstraube/ansible-collection-common/issues/149)
* **shell:** migrate shell role from marcstraube.desktop ([#137](https://github.com/marcstraube/ansible-collection-common/issues/137)) ([31d22f6](https://github.com/marcstraube/ansible-collection-common/commit/31d22f6f22fe113dd5eb6ec01ea7b82c926f37d0)), closes [#132](https://github.com/marcstraube/ansible-collection-common/issues/132)
* **utils:** add dust, duf, procs, age, sops toggles ([#145](https://github.com/marcstraube/ansible-collection-common/issues/145)) ([803a5bb](https://github.com/marcstraube/ansible-collection-common/commit/803a5bbca02c9cc7d9523356f53ea5f9db2efea9)), closes [#122](https://github.com/marcstraube/ansible-collection-common/issues/122)
* **utils:** add network diagnostics toggles ([#155](https://github.com/marcstraube/ansible-collection-common/issues/155)) ([9a40b4e](https://github.com/marcstraube/ansible-collection-common/commit/9a40b4e44f890ed57c02443184e189565227c4f2)), closes [#152](https://github.com/marcstraube/ansible-collection-common/issues/152)


### Bug Fixes

* Add --all argument to HSM sign script in apparmor ([#76](https://github.com/marcstraube/ansible-collection-common/issues/76)) ([efa068b](https://github.com/marcstraube/ansible-collection-common/commit/efa068bce9692a6a323e9d43698cc9a73ee8389b))
* Add missing fontconfig variable to fonts RedHat-9.yml ([#94](https://github.com/marcstraube/ansible-collection-common/issues/94)) ([42e612c](https://github.com/marcstraube/ansible-collection-common/commit/42e612c1c62437c8aac31624e49644ffd0b980e7))
* Add wait_for_connection after Docker service start ([#101](https://github.com/marcstraube/ansible-collection-common/issues/101)) ([b993730](https://github.com/marcstraube/ansible-collection-common/commit/b993730e8bee5e9d846697b80d2f4f53790c7392))
* AIDE exclude BTRFS snapshots and disable /home monitoring by default ([#108](https://github.com/marcstraube/ansible-collection-common/issues/108)) ([052be48](https://github.com/marcstraube/ansible-collection-common/commit/052be4866bb0b69e7a7127d6bc110cde00cef812))
* **aide:** empty package on Arch (Layer-1 no-op) instead of continue-on-error ([#170](https://github.com/marcstraube/ansible-collection-common/issues/170)) ([2e91d61](https://github.com/marcstraube/ansible-collection-common/commit/2e91d613b9206eee7b9df8d6c267ac46da320d70)), closes [#168](https://github.com/marcstraube/ansible-collection-common/issues/168)
* Auto-detect /tmp mount type in hardening role ([#87](https://github.com/marcstraube/ansible-collection-common/issues/87)) ([681d4ba](https://github.com/marcstraube/ansible-collection-common/commit/681d4ba603997cc6f8860dd939bdae7ba19366e0))
* **base-system:** include shell role in base_system.yml playbook ([#138](https://github.com/marcstraube/ansible-collection-common/issues/138)) ([db367bb](https://github.com/marcstraube/ansible-collection-common/commit/db367bb14d98325b5e4959887b8b2c5516d59779)), closes [#132](https://github.com/marcstraube/ansible-collection-common/issues/132)
* BTRFS NoCOW tasks fail on missing directories ([#78](https://github.com/marcstraube/ansible-collection-common/issues/78)) ([33dcf5d](https://github.com/marcstraube/ansible-collection-common/commit/33dcf5d7225e18b13626c303700fb2a4920f1990))
* **ci:** locate release PR via label instead of action output ([#167](https://github.com/marcstraube/ansible-collection-common/issues/167)) ([78d00b0](https://github.com/marcstraube/ansible-collection-common/commit/78d00b058cee5b1248c9aebbfe30d8e5dc99d303)), closes [#166](https://github.com/marcstraube/ansible-collection-common/issues/166)
* **ci:** provision aur_builder user in drift probe before sudo ([#172](https://github.com/marcstraube/ansible-collection-common/issues/172)) ([97a13a7](https://github.com/marcstraube/ansible-collection-common/commit/97a13a760cd17f754d53219a8d1c207a0807cc5a))
* Correct README titles to collection FQCN format ([#51](https://github.com/marcstraube/ansible-collection-common/issues/51)) ([89a8885](https://github.com/marcstraube/ansible-collection-common/commit/89a8885d359b6648bd7971c21ef8e15385a07ca1))
* Install AppArmor extra profiles before enforcing ([#106](https://github.com/marcstraube/ansible-collection-common/issues/106)) ([7e2e4bf](https://github.com/marcstraube/ansible-collection-common/commit/7e2e4bfc29cfa01348513ff19c3dceb58aad8ab9))
* Make BTRFS NoCOW tasks idempotent across 8 roles ([#104](https://github.com/marcstraube/ansible-collection-common/issues/104)) ([993e345](https://github.com/marcstraube/ansible-collection-common/commit/993e3450b374d773739a4023d3b40edb20c4deeb))
* **molecule:** drop play-level become: true from 34 prepare.yml files ([#148](https://github.com/marcstraube/ansible-collection-common/issues/148)) ([e09271b](https://github.com/marcstraube/ansible-collection-common/commit/e09271b851be7e91ba215c4be8d8c4980344b9d2)), closes [#147](https://github.com/marcstraube/ansible-collection-common/issues/147)
* **networkmanager:** classify SMB dispatcher depends_on by inventory data ([#123](https://github.com/marcstraube/ansible-collection-common/issues/123)) ([a162666](https://github.com/marcstraube/ansible-collection-common/commit/a1626664c5c66306744dd41f4e27c1a5bc45fc71)), closes [#120](https://github.com/marcstraube/ansible-collection-common/issues/120) [#121](https://github.com/marcstraube/ansible-collection-common/issues/121)
* **networkmanager:** reapply NetworkManager device after connection modify ([#154](https://github.com/marcstraube/ansible-collection-common/issues/154)) ([a6e6be0](https://github.com/marcstraube/ansible-collection-common/commit/a6e6be05235d67f879dd3c3f3cb92e64e8dbea8a)), closes [#151](https://github.com/marcstraube/ansible-collection-common/issues/151)
* PHP role auto-version and Arch extension mapping ([#80](https://github.com/marcstraube/ansible-collection-common/issues/80)) ([cc0ef93](https://github.com/marcstraube/ansible-collection-common/commit/cc0ef930f1a3f8db3108c609ad2748fcb75f4c62))
* **podman:** skip docker socket symlink when real Docker is installed ([#139](https://github.com/marcstraube/ansible-collection-common/issues/139)) ([d4a725e](https://github.com/marcstraube/ansible-collection-common/commit/d4a725ec3fb0dc804f5d82cd2fed30cbf84869d3)), closes [#130](https://github.com/marcstraube/ansible-collection-common/issues/130)
* read-only command tasks must survive --check (check_mode: false) ([#129](https://github.com/marcstraube/ansible-collection-common/issues/129)) ([e327bac](https://github.com/marcstraube/ansible-collection-common/commit/e327bac2804c6652aff8c07394b5081f5bd36ad4)), closes [#128](https://github.com/marcstraube/ansible-collection-common/issues/128)
* Remove _ansible_managed from JSON templates ([#72](https://github.com/marcstraube/ansible-collection-common/issues/72)) ([f89fb1a](https://github.com/marcstraube/ansible-collection-common/commit/f89fb1a136a3658add0a0fc08d7f50f45d7959ac))
* Reset FPM service name for system PHP in configure phase ([#85](https://github.com/marcstraube/ansible-collection-common/issues/85)) ([62e71c5](https://github.com/marcstraube/ansible-collection-common/commit/62e71c5475d5695d4ec10cb5c8045d95dc8f3573))
* **shell:** source zoxide init in user rc files ([#142](https://github.com/marcstraube/ansible-collection-common/issues/142)) ([49f15bb](https://github.com/marcstraube/ansible-collection-common/commit/49f15bbe991675b311037997c1d5c13fa546e32b)), closes [#134](https://github.com/marcstraube/ansible-collection-common/issues/134)
* Skip podman-docker when real Docker is installed ([#77](https://github.com/marcstraube/ansible-collection-common/issues/77)) ([c783a10](https://github.com/marcstraube/ansible-collection-common/commit/c783a10c24b8a51bc7a16efac6b64338307c2e76))
* Use official repo for python-podman on Arch ([#73](https://github.com/marcstraube/ansible-collection-common/issues/73)) ([5c881e7](https://github.com/marcstraube/ansible-collection-common/commit/5c881e7e50216a131452c8804208661a0a23299d))


### Code Refactoring

* Add NM-managed WireGuard mode for clients ([#102](https://github.com/marcstraube/ansible-collection-common/issues/102)) ([9865275](https://github.com/marcstraube/ansible-collection-common/commit/9865275ac55123fe14d471f21f05ea2b7aff6c83))
* Add playbook task files for infra delegation ([#71](https://github.com/marcstraube/ansible-collection-common/issues/71)) ([9a6e459](https://github.com/marcstraube/ansible-collection-common/commit/9a6e4590a23ee8215d554e502a52357d6390ba15))
* Change user_config_mode defaults to initial ([#62](https://github.com/marcstraube/ansible-collection-common/issues/62)) ([386e648](https://github.com/marcstraube/ansible-collection-common/commit/386e64848df75e31388f53363ffec0d07c571bb4))
* **firejail:** disable by default + add cleanup path ([#118](https://github.com/marcstraube/ansible-collection-common/issues/118)) ([64c0f10](https://github.com/marcstraube/ansible-collection-common/commit/64c0f1078c3bea3685d8d3c275e523a751720e8d)), closes [#117](https://github.com/marcstraube/ansible-collection-common/issues/117)
* Merge security and backup tasks into base_system.yml ([#96](https://github.com/marcstraube/ansible-collection-common/issues/96)) ([f8770dc](https://github.com/marcstraube/ansible-collection-common/commit/f8770dc230a684e81abf15e00e0042def1bddd53))
* **networkmanager:** drop toggle_wifi cleanup task ([#116](https://github.com/marcstraube/ansible-collection-common/issues/116)) ([f00bb54](https://github.com/marcstraube/ansible-collection-common/commit/f00bb54af9bf44262559ff53144a0acae5a36c8a))
* **networkmanager:** remove toggle_wifi and WiFi auto-toggle dispatcher ([#114](https://github.com/marcstraube/ansible-collection-common/issues/114)) ([4be30a0](https://github.com/marcstraube/ansible-collection-common/commit/4be30a087569117a91eff85d7de6b188152ed47e))
* **php:** Move Sury repo setup from package_management to php role ([#45](https://github.com/marcstraube/ansible-collection-common/issues/45)) ([5616f89](https://github.com/marcstraube/ansible-collection-common/commit/5616f89f46e655005abc4f60cf185c30ddfa61c2))
* Remove deprecated variable renames ([#60](https://github.com/marcstraube/ansible-collection-common/issues/60)) ([61d7c3a](https://github.com/marcstraube/ansible-collection-common/commit/61d7c3a1e1af72dabb00ee0fdb3d588dbad79772))
* Remove multiplexer variables from utils role ([#92](https://github.com/marcstraube/ansible-collection-common/issues/92)) ([c9b0654](https://github.com/marcstraube/ansible-collection-common/commit/c9b06542aef07484dfd4ad7a3d524d3367120801))
* Remove software-specific repos from package_management ([#61](https://github.com/marcstraube/ansible-collection-common/issues/61)) ([e220163](https://github.com/marcstraube/ansible-collection-common/commit/e22016373df39dc6490e20ff60f8b4b782617f58))
* Rename base.yml to base_system.yml and remove networking.yml ([#56](https://github.com/marcstraube/ansible-collection-common/issues/56)) ([815e1c0](https://github.com/marcstraube/ansible-collection-common/commit/815e1c03d98576a0ee9d028c9bc43fadc453e1e1))
* Update backup.yml to default(true) ([#58](https://github.com/marcstraube/ansible-collection-common/issues/58)) ([be822df](https://github.com/marcstraube/ansible-collection-common/commit/be822dfcdec4b591ee8a94d970bc920d54d4a2fe))
* Update security.yml to default(true) and full role coverage ([#57](https://github.com/marcstraube/ansible-collection-common/issues/57)) ([25ca9dc](https://github.com/marcstraube/ansible-collection-common/commit/25ca9dc11f998ac25e3bbed13ce1755b2d85a872))
* WireGuard role as standalone tunnel manager ([#83](https://github.com/marcstraube/ansible-collection-common/issues/83)) ([#88](https://github.com/marcstraube/ansible-collection-common/issues/88)) ([b356db0](https://github.com/marcstraube/ansible-collection-common/commit/b356db0c05ff677b62667b07761f38744b061265))
* **wireguard:** manage NM connection profile via ini_file ([#125](https://github.com/marcstraube/ansible-collection-common/issues/125)) ([102e64c](https://github.com/marcstraube/ansible-collection-common/commit/102e64cba45f2d1ef0dfdaf5fa02c783fc2e1162)), closes [#119](https://github.com/marcstraube/ansible-collection-common/issues/119)


### Documentation

* Add References sections to all role READMEs ([#63](https://github.com/marcstraube/ansible-collection-common/issues/63)) ([8c747ed](https://github.com/marcstraube/ansible-collection-common/commit/8c747edd5c63f7834e8077cfdec9559a111c4315))
* backfill MIGRATION.md with v2.0.0 breaking-change sections ([#160](https://github.com/marcstraube/ansible-collection-common/issues/160)) ([aa9c8f6](https://github.com/marcstraube/ansible-collection-common/commit/aa9c8f67a06c4460ae7dc71ab43ff49d8c648ca7)), closes [#157](https://github.com/marcstraube/ansible-collection-common/issues/157)
* **podman:** Document userns modes and per-container override ([#41](https://github.com/marcstraube/ansible-collection-common/issues/41)) ([cdfc659](https://github.com/marcstraube/ansible-collection-common/commit/cdfc6590d46d368b457f385fd9ea4d0b281038e6))
* Update README role count and fix pre-commit performance ([#40](https://github.com/marcstraube/ansible-collection-common/issues/40)) ([eca6d8d](https://github.com/marcstraube/ansible-collection-common/commit/eca6d8d3b6bf4bfab675cbc4e266a8e7ddffa7d5))


### Miscellaneous

* bump ansible-core minimum to 2.19 + forward-compat to 2.21 ([#174](https://github.com/marcstraube/ansible-collection-common/issues/174)) ([333ed99](https://github.com/marcstraube/ansible-collection-common/commit/333ed99078ca9643b5832bb9ceacfd3c86b9a669)), closes [#173](https://github.com/marcstraube/ansible-collection-common/issues/173)

## [1.2.0](https://github.com/marcstraube/ansible-collection-common/compare/v1.1.0...v1.2.0) (2026-04-19)


### Features

* Add network retry logic to all transient tasks ([#36](https://github.com/marcstraube/ansible-collection-common/issues/36)) ([4c23ddf](https://github.com/marcstraube/ansible-collection-common/commit/4c23ddfa91af40f22801572300addde97904f84d))
* **utils:** Add CLI file managers category ([#35](https://github.com/marcstraube/ansible-collection-common/issues/35)) ([69faeb4](https://github.com/marcstraube/ansible-collection-common/commit/69faeb42ce324bb856b1d191f0db85342b76b137))
* **utils:** Enable fd and fastfetch by default ([#37](https://github.com/marcstraube/ansible-collection-common/issues/37)) ([0656cec](https://github.com/marcstraube/ansible-collection-common/commit/0656cec447b934a57d6f013e2fa1c7bc41380d99))


### Bug Fixes

* Repair CI failures and add molecule gate job ([#33](https://github.com/marcstraube/ansible-collection-common/issues/33)) ([8152d97](https://github.com/marcstraube/ansible-collection-common/commit/8152d97c387fd50cca9580d465a277b780ad5f28))

## [1.1.0](https://github.com/marcstraube/ansible-collection-common/compare/v1.0.1...v1.1.0) (2026-04-17)


### Features

* Add Docker CE role ([#20](https://github.com/marcstraube/ansible-collection-common/issues/20)) ([#26](https://github.com/marcstraube/ansible-collection-common/issues/26)) ([ec443ea](https://github.com/marcstraube/ansible-collection-common/commit/ec443ea32f94a76d58cf7b6bdc5279bce12dcc82))
* Add PHP role with multi-version support, FPM, and Composer ([#15](https://github.com/marcstraube/ansible-collection-common/issues/15)) ([93323d0](https://github.com/marcstraube/ansible-collection-common/commit/93323d0e92f51b99e629586fe7e34371f21a490f))


### Bug Fixes

* Default firewalld_enabled to true for network-facing services ([5704fba](https://github.com/marcstraube/ansible-collection-common/commit/5704fba112d53a6d7c5d9652d2329767bc5337b4)), closes [#11](https://github.com/marcstraube/ansible-collection-common/issues/11)
* Remove unnecessary curl prerequisite from nodejs role ([281edc9](https://github.com/marcstraube/ansible-collection-common/commit/281edc988a0da4cee5c9d627fa857c53316fc5c0))
* Use explicit generic updater for galaxy.yml in release-please ([7887d36](https://github.com/marcstraube/ansible-collection-common/commit/7887d360d2750ebfa5cabeb1a283a4b12087ffd1))
* Use YAML-aware updater for galaxy.yml in release-please ([0aa7f80](https://github.com/marcstraube/ansible-collection-common/commit/0aa7f80c3eeeff825c811d3a564b67512a9c9ccb))


### Code Refactoring

* Unify molecule prepare.yml and add dependency conventions ([5cfd469](https://github.com/marcstraube/ansible-collection-common/commit/5cfd4699bc7722800ee2441de40ea9b77447fc94)), closes [#17](https://github.com/marcstraube/ansible-collection-common/issues/17) [#21](https://github.com/marcstraube/ansible-collection-common/issues/21)

## [1.0.1](https://github.com/marcstraube/ansible-collection-common/compare/v1.0.0...v1.0.1) (2026-04-14)


### Bug Fixes

* Use generic updater for galaxy.yml version bump ([#6](https://github.com/marcstraube/ansible-collection-common/issues/6)) ([e829f20](https://github.com/marcstraube/ansible-collection-common/commit/e829f20a3c8362c55a83bab726039f02f1c0e724))
* Use markdownlint-cli2 ignores for CHANGELOG.md ([#5](https://github.com/marcstraube/ansible-collection-common/issues/5)) ([1cb1c54](https://github.com/marcstraube/ansible-collection-common/commit/1cb1c548a783ee80db656c7677b8fd89758f2818))


### Code Refactoring

* Standardize all 37 roles to unified coding conventions ([#2](https://github.com/marcstraube/ansible-collection-common/issues/2)) ([6d28947](https://github.com/marcstraube/ansible-collection-common/commit/6d28947b4874b0387bd2cc2ce31cc45cf076022c))

## [1.0.0] - 2026-04-10

### Summary

Initial public release of the `marcstraube.common` collection.

37 shared Ansible roles for multi-OS infrastructure management
supporting Arch Linux, Debian Trixie, and Rocky Linux 9/10.

### Roles

- **aide** - Advanced Intrusion Detection Environment
- **ansible** - Ansible, Molecule and linting tools
- **apparmor** - AppArmor mandatory access control
- **auditd** - Linux audit daemon
- **avahi** - mDNS/DNS-SD service discovery
- **base** - Base system (hostname, timezone, locale, kernel, systemd)
- **chrony** - NTP time synchronization
- **clamav** - ClamAV antivirus
- **editors** - Text editors (nano, vim, neovim) with per-user config
- **energy_management** - Power management (logind, PPD/TLP/tuned)
- **fail2ban** - Intrusion prevention
- **firejail** - Application sandboxing
- **firewalld** - Firewall management
- **fonts** - System and Nerd Fonts
- **gnupg** - GnuPG encryption and signing
- **graphics** - GPU drivers (Intel, NVIDIA, AMD)
- **hardening** - Kernel and filesystem hardening
- **hardware_tokens** - Nitrokey/YubiKey support
- **logrotate** - Log rotation
- **lynis** - Security auditing
- **networkmanager** - NetworkManager configuration
- **nodejs** - Node.js and NVM
- **openssh** - OpenSSH server and client
- **package_management** - Package managers (pacman, APT, DNF, AUR)
- **pam_hardening** - PAM security (pwquality, faillock)
- **pki** - PKI certificate management
- **podman** - Container runtime
- **python** - Python interpreter and tools
- **restic** - Backup with restic
- **rkhunter** - Rootkit detection
- **snmp** - SNMP monitoring agent
- **sudo** - Sudo configuration
- **sysctl** - Kernel parameter tuning
- **unbound** - DNS resolver
- **users** - User and group management
- **utils** - CLI utilities and monitoring tools
- **wireguard** - WireGuard VPN
