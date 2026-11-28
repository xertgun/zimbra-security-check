# Zimbra Security Check - Version History

## [v2.1.2] - 2026-11-28
- **Chinese (Simplified) Language Support:** Added `lang/zh.conf` for complete Simplified Chinese localization.
- **Installer & Docs Update:** Updated `install.sh`, `README.md`, and `CONTRIBUTING.md` to support Chinese language selection (`zh`).
- **Process Whitelist Update:** Added `/opt/zimbra/bin/mysql` to `zimbra-security-excludes.conf` to prevent false-positive alerts during routine Zimbra database maintenance queries.

## [v2.1.1] - 2026-11-28
- **Process Whitelist Update:** Added `/opt/zimbra/bin/mysql` to `zimbra-security-excludes.conf` to prevent false-positive alerts during routine Zimbra database maintenance and status queries.

## [v2.1.0] - 2026-11-27
- **Admin Account Audit:** Added automated detection (`zmprov -l gaaa`) for unauthorized Zimbra administrator accounts against `ALLOWED_ADMINS` whitelist, generating one-click privilege revocation commands.
- **Zimbra SSH Key Integrity Audit:** Added validation of `/opt/zimbra/.ssh/authorized_keys` against `zimbra_identity.pub` to detect rogue SSH backdoor keys without false positives.
- **Installer & i18n Update:** Updated `install.sh` to auto-configure `ALLOWED_ADMINS` and added localized labels across all 6 language files (`en`, `tr`, `de`, `fr`, `es`, `ru`).

## [v2.0.7] - 2026-11-23
- **Crontab False-Positive Fix:** Whitelisted the standard `^SHELL=/bin/bash$` environment line in `zimbra-security-check.sh` to prevent false alarms on clean Zimbra crontab templates.

## [v2.0.6] - 2026-11-23
- **Crontab Integrity Check:** Added automated detection for empty or missing `zimbra` user crontabs (`zmdailyreport` presence check) with localized warning banners across all language files (`lang/*.conf`).
- **Localization Fix:** Fixed a Turkish typo (`Termital` -> `Terminal`) in `lang/tr.conf`.

## [v2.0.5] - 2026-10-22
- **Russian Language Support:** Added `lang/ru.conf` for complete Russian localization.
- **Installer Update:** Updated `install.sh` to include Russian language selection option.
- **Documentation:** Updated `README.md` to display full multi-language matrix including Russian support.

## [v2.0.4] - 2026-10-20
- **i18n Perfection:** Localized the "Server" header label across all language configuration files (`lang/*.conf`) for complete multi-language consistency.
- **Version Update:** Upgraded core script version to `v2.0.4`.

## [v2.0.3] - 2026-10-20
- **Spanish Language Support:** Added `lang/es.conf` for complete Spanish localization.
- **Installer Update:** Updated `install.sh` with interactive Spanish language selection option.
- **Documentation:** Updated `README.md` to include Spanish language support.

## [v2.0.2] - 2026-10-20
- **i18n Enhancement:** Moved "Version" and "Date" labels inside language configuration files (`lang/*.conf`) for full multi-language header support.
- **Version Management:** Version number and history are now officially tracked via `VERSION.md`.

## [v2.0.1] - 2026-10-20
- **French Language Support:** Added `lang/fr.conf` for complete French localization.
- **Installer Update:** Updated `install.sh` with interactive French language selection option.
- **Documentation:** Updated `README.md` to display structured multi-language support.

## [v2.0.0] - 2026-10-19
- **Modular Architecture:** Introduced multi-language support architecture (`en`, `tr`, `de`).
- **Enhanced Scans:** Improved temp directory triage, `.jsp` webshell detection, and process memory inspection using external excludes.
- **HTML & Telegram Reporting:** Upgraded to rich responsive HTML email reports with click-and-copy remediation commands and instant Telegram alerts.
