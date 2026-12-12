# dailytxt for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for dailytxt 2.7.2,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/PhiTux/DailyTxT
Help / documentation: https://github.com/PhiTux/DailyTxT
Source repository: https://github.com/fe2131-art/tos-dailytxt
Publisher: fe2131-art

## Package contents

The submitted package (`dailytxt-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `dailytxt-fe2131art.lang`, `dailytxt-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-dailytxt#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-dailytxt (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: diary content is not sent anywhere. The map view loads tiles from tile.openstreetmap.org and Esri (server.arcgisonline.com / services.arcgisonline.com) in your browser, map place search sends your search text to photon.komoot.io, and the update notification (a per-user setting, on by default, can be switched off in the settings) makes the server query hub.docker.com for the latest DailyTxT tag; no diary content is sent in any of these. Your diary data and the generated secrets stay in the app data folder only. Root-start exemption: the container starts as root only so the wrapper can create the generated secret files and fix data folder ownership and the nginx master process can bind port 80; the DailyTxT backend is dropped with setpriv to the unprivileged nginx user (uid 101), as are the nginx workers.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: diary content is not sent anywhere. The map view loads tiles from tile.openstreetmap.org and Esri (server.arcgisonline.com / services.arcgisonline.com) in your browser, map place search sends your search text to photon.komoot.io, and the update notification (a per-user setting, on by default, can be switched off in the settings) makes the server query hub.docker.com for the latest DailyTxT tag; no diary content is sent in any of these. Your diary data and the generated secrets stay in the app data folder only.
