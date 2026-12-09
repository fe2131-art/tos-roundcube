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
