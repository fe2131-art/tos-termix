# termix for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for termix 26.12.1,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/Termix-SSH/Termix
Help / documentation: https://docs.termix.site/
Source repository: https://github.com/fe2131-art/tos-termix
Publisher: fe2131-art

## Package contents

The submitted package (`termix-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `termix-fe2131art.lang`, `termix-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-termix#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the Apache-2.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-termix (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package sends no telemetry unless you opt in: the bundled telemetry plugin asks for your consent at onboarding and, only if you agree, sends one anonymous daily report (Termix version, random instance ID, OS/CPU/Node version, database type, install method, tab and SSH login counts, enabled plugin list) to the Termix PostHog project; no usernames, hostnames, commands or credentials are sent. You can turn it off in Settings or with ENABLE_TELEMETRY=false. The Plugins page looks up the newest plugin releases on GitHub and checks a plugin signature revocation list at startup and daily. Termix connects only to the SSH hosts you add, sending your login credentials only to those hosts; host data and credentials stay in the app data folder on this NAS (SQLite). Optional features you configure yourself (OIDC/LDAP/social login, alerts, ACME, AI plugins) contact only the services you set up. The first account you create is the administrator; there are no default credentials. Plain HTTP, so keep port 19360 on a trusted LAN only and never expose it directly to the internet. This package is not affiliated with or endorsed by the Termix project.

## Licence

Upstream licence: Apache-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package sends no telemetry unless you opt in: the bundled telemetry plugin asks for your consent at onboarding and, only if you agree, sends one anonymous daily report (Termix version, random instance ID, OS/CPU/Node version, database type, install method, tab and SSH login counts, enabled plugin list) to the Termix PostHog project; no usernames, hostnames, commands or credentials are sent. You can turn it off in Settings or with ENABLE_TELEMETRY=false. The Plugins page looks up the newest plugin releases on GitHub and checks a plugin signature revocation list at startup and daily. Termix connects only to the SSH hosts you add, sending your login credentials only to those hosts; host data and credentials stay in the app data folder on this NAS (SQLite). Optional features you configure yourself (OIDC/LDAP/social login, alerts, ACME, AI plugins) contact only the services you set up. The first account you create is the administrator; there are no default credentials. Plain HTTP, so keep port 19360 on a trusted LAN only and never expose it directly to the internet. This package is not affiliated with or endorsed by the Termix project.
