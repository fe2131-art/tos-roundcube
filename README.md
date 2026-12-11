# Roundcube for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Roundcube](https://github.com/roundcube/roundcubemail)
— a webmail client — for TerraMaster NAS
devices running TOS 7.0+.

Single container. It is a client, not a mail
server: your own IMAP/SMTP server is required,
set in `data/config/mail-server.php` in the app
folder, then restart the app. Settings and the
local SQLite database (upstream notes it is not
for production) stay in the app data folder.
Packaged from the official Roundcube container
image, `roundcube/roundcubemail:1.7.7-apache`
(amd64 + arm64).

## License

Roundcube is released under the
**GPL-3.0-or-later** license (with additional
permissions for skins and plugins); see
`upstream-LICENSE.txt`.

## First run

Sign in with your mailbox credentials; no
account is packaged. It serves plain HTTP while
handling mail credentials, so use it only on a
trusted LAN and never expose it to the
internet. The first download is about 270 MB.

## Package contents

The submitted package
(`roundcube-fe2131art.tar.gz`, one per
architecture) contains `config.ini`,
`docker-compose.yml`, `roundcube-fe2131art.lang`
and `roundcube-fe2131art.svg`. Run
`python3 build_packages.py` to rebuild both
architecture archives deterministically into
`dist/`; the rebuild is byte-identical to the
submitted packages.

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network. Privacy policy URL: https://github.com/fe2131-art/tos-roundcube#privacy-policy

## Third-party API disclosure

Third-party API disclosure: this packaging adds no third-party API calls, analytics or telemetry of its own. Any external connections are made by the upstream application itself as part of its own features (such as integrations, notifications or update checks that the user configures or enables), sending only the data needed for those features to the destinations involved; see the upstream documentation linked above for details.
