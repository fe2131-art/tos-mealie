# mealie for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for mealie v3.32.0,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/mealie-recipes/mealie
Help / documentation: https://github.com/mealie-recipes/mealie
Publisher: fe2131-art

## Package contents

The submitted package (`mealie-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `mealie-fe2131art.lang`, `mealie-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0 licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party connection disclosure: Mealie connects out only when a user or administrator asks it to, for example importing a recipe from a web page URL the user pastes (that site, and video sites for video imports), or to an SMTP mail server, an OIDC or LDAP identity provider, or an OpenAI-compatible AI provider an administrator configures; none is configured here and nothing is sent until then. No analytics or telemetry. The upstream fixed default admin password is rotated to a random generated password on first start (saved as initial-password.txt in the app data folder); log in as changeme@example.com with it, then change the email and password. Sign-up is closed. Plain HTTP, trusted LAN only. Root-start exemption: the container starts as root because the wrapper must write the generated initial admin password into the TOS data folder and the upstream entrypoint must chown /app before dropping privileges with gosu to the unprivileged abc user (uid 911), which runs the server

## Licence

Upstream licence: AGPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party connection disclosure: Mealie connects out only when a user or administrator asks it to, for example importing a recipe from a web page URL the user pastes (that site, and video sites for video imports), or to an SMTP mail server, an OIDC or LDAP identity provider, or an OpenAI-compatible AI provider an administrator configures; none is configured here and nothing is sent until then. No analytics or telemetry. The upstream fixed default admin password is rotated to a random generated password on first start (saved as initial-password.txt in the app data folder); log in as changeme@example.com with it, then change the email and password. Sign-up is closed. Plain HTTP, trusted LAN only.
