# The plant server

The server is Walkdown's always-on device. It serves the web pages for browsers and keeps the plant log for everyone.
Since the cutover (2026-10-03) it is the v2 server, installed per user under `~/kks-server`, separate from the
development checkout. Since 2026-10-10 the plant's server runs on a rented virtual server as a system service
([below](#on-a-rented-server)); the commands on this page are written for the per-user service and say where the
other differs.

    ~/kks-server/
      app/<version>-<commit>/   kks-server, kks-import, glyph library, web pages (read-only)
      app/current, app/previous links: the active version and the one before (rollback)
      config.json               settings (ports, paths)
      state/server.db           the plant log and accounts, rows sealed with the storage key
      state/plant-data/         the manager's working copy of drawings and lists (published from here)
      storage-key.cred          the storage key, sealed to this user and this machine's TPM (systemd-creds)
      v1/, archive/             the KKS Explorer server's files, kept read-only after the cutover

## Running

    systemctl --user status kks-server      # running? (it starts at boot: linger is on)
    systemctl --user restart kks-server
    journalctl --user -u kks-server -f      # its log

Web pages: `http://<this machine>:8420`. Devices sync on port 8421.

Memory: the unit caps the service at `MemoryMax=3G`. Drawing imports run under their own limit, `import_memory_mb` in
config.json (2560 MB by default, below the cap), so a drawing too large stops with a message in the import log saying
so. To import it anyway, raise `import_memory_mb` and restart the server, keeping it below `MemoryMax` (or raise both:
deploy/install-server-user.sh writes the unit). The largest drawing so far needs about 2 GB.

## Commands

The storage key is only available to systemd, so run commands through it:

    ks() { systemd-run --user --pipe --wait -q -E KKS_CONFIG=$HOME/kks-server/config.json \
             -p LoadCredentialEncrypted=kks-storage-key:$HOME/kks-server/storage-key.cred \
             -p WorkingDirectory=$HOME/kks-server/state $HOME/kks-server/app/current/kks-server "$@"; }
    ks users                                  # accounts and roles
    ks publish-data ~/kks-server/state/plant-data   # runs inside the running server: devices get it at once
    ks set-plant-name "NAME"                  # the name shown next to Walkdown ("" for none; also admin page → Devices)
    ks backup --out plant.kksbackup           # the plant log and photos, encrypted (decision 0051)
    ks export-root-key --out root.kksroot --passphrase-out root.passphrase   # the passphrase is generated
    kks-server open-backup --in plant.kksbackup --out plant.kksbundle --passphrase-file root.passphrase

`publish-data` and `set-plant-name` change the plant: while the server runs they go through its control socket
(`~/kks-server/state/kks-server.sock`, only your user can open it) and run inside it. Before 2026-10-04 they wrote to
the database from a second process, and the running server didn't see the change until it was restarted.

More commands that change the plant (they also go through the running server):

    ks reset-password --user NAME             # a one-time link to set a new password (as Users → Password link)
    ks reset-manager --user NAME              # the manager account was lost: NAME becomes manager (the old one, admin)
    ks submit-file FILE.json                  # submissions as the manager (tools/procedure_import.py writes them)

**A procedure from another document** (an engineering procedure, a work instruction): write a spec next to the plant
data (`~/kks-server/state/imports/<id>/spec.json`, with the document's photos; it stays private), then

    python3 tools/procedure_import.py SPEC.json ~/kks-server/state/plant-data OUT_DIR
    ks publish-data ~/kks-server/state/plant-data
    ks submit-file OUT_DIR/submissions.json

The procedure shows its source instead of a manual page; its steps link to the tags for every unit that is on a
drawing, the document's photos go to those tags, and a custom field carries each step's condition. Running it again
adds nothing. The spec format is in the tool's help.

## People who joined with the app and the web

Someone who joined with the app (a QR invite, or asking an admin on the network) has no web account. To let them use
the web app as the same person, open Manage → Users, press "Web sign-in" on their row and send them the one-time link
(valid 3 days); or let them ask for an account under their own username and choose "Approve as the same person" after
checking with them that the request is theirs. From the shell: `kks-server web-sign-in --user NAME`. Without this, a
sign-up under another username makes a second, separate person.

Their devices list then shows an extra device called "server". "Deactivate" and "Remove devices" both end the web
sign-in and remove their phones; "Activate" brings back only the web sign-in (a phone joins again).

## Ending web sign-ins

A web sign-in renews while it is used, so one in use has no maximum age. To end every web sign-in of an account at
once (a lost phone, a shared computer): Manage → Users → "Sign out everywhere" on the account's row, or
`kks-server sign-out --user NAME` as the service's user (through the control socket; any account, the manager's too).
It does not change the password or remove the person's devices with the app: they sign in again, and an offline
browser is signed out when it next reaches the server. Each person can also end their own other sign-ins under
Manage → Account → "Sign out my other sessions".

On the web, "Sign out my other sessions" (Account) and "Remove" on a device of your own (Devices) ask for your
password, so that someone holding a stolen sign-in cannot end your sessions or cut your phone off; an admin's "Sign
out everywhere", an admin removing a member's device, and `kks-server sign-out` work as before.
Adding a device for your own person from the web (a join-request file, a QR invite, a device waiting on the Wi-Fi)
asks for your password too; adding someone else's is unchanged. Account → Your devices shows the key your web
sign-in uses as "(your web sign-in)", without a Remove button.

## About and version

Every Walkdown program has an About page with its version, the commit it was built from and a link to that exact
source; on the web it is under About on the main page, on the sign-in screen and in Manage → About, and
`kks-server --version` prints the same for the server (`/api/about` serves it to anyone, as the AGPL asks of a network
server). The About content (licences, third-party parts, course photo credits) lives in `data/about.json`, made by
`python3 tools/about.py` from `tools/about/`; run it after changing a dependency, the metainfo or a course credit
(`tests/test_about.py` checks it is current).

## Updating

From a checkout of the new version:

    deploy/install-server-user.sh             # builds and switches app/current; never touches config or state
    systemctl --user restart kks-server

Rollback: `ln -sfn $(readlink ~/kks-server/app/previous) ~/kks-server/app/current`, then restart.

## On a rented server

A virtual server usually has no TPM, and there a *user* service can't load the sealed storage key (the service fails
with `status=243/CREDENTIALS`). So the same per-user install runs as a system service under an unprivileged user:

    # as that user, in a checkout (build tools as in platform/linux/README and importer/README):
    KKS_SERVER_UNIT=system deploy/install-server-user.sh    # builds and installs; no user unit, no key
    # as root:
    deploy/install-server-system.sh USER                    # the unit, and a storage key if there is none
    # in ~USER/kks-server/config.json: "public_url": "https://NAME", "secure_cookies": true, "trusted_proxy": true
    # HTTPS in front: Caddy with deploy/Caddyfile.example (it gets and renews the certificate itself)
    systemctl enable --now kks-server

- **Build it on the server.** A binary built on a newer distribution needs a newer glibc than the server has.
- **Firewall:** 80 and 443 for the web pages, the sync port (8421) for devices, SSH. The web port (8420) stays on
  127.0.0.1.
- **The storage key** is `/etc/credstore.encrypted/kks-storage-key`, sealed to that machine (without a TPM: to
  `/var/lib/systemd/credential.secret`, which root can read; so the key is as safe as root on that machine).
- **Running:** `systemctl status|restart kks-server`, `journalctl -u kks-server -f`.
- **Commands** that need the key, as root:

      ks() { systemd-run --pipe --wait -q -p User=USER -E KKS_CONFIG=/home/USER/kks-server/config.json \
               -p LoadCredentialEncrypted=kks-storage-key:/etc/credstore.encrypted/kks-storage-key \
               -p WorkingDirectory=/home/USER/kks-server/state /home/USER/kks-server/app/current/kks-server "$@"; }

- **Updating:** pull, the first command again, `systemctl restart kks-server`.

**Moving a server to another machine** (done 2026-10-10, laptop to rented server): stop the old service and disable
it, copy `state/` and `config.json` across, and move the storage key by decrypting it on the old machine straight
into `systemd-creds encrypt` on the new one over SSH, so it is never on disk in the clear. Check the database's hash
on both sides before starting the new one. **Never run both:** they are the same device identity. Devices that joined
on the old machine's network address reach the server through the relay afterwards; new devices join with the new
name.

**A cold spare:** the old machine can keep its sealed key and pull a consistent copy of the database (SQLite's online
backup, not a file copy of a live database) and the plant data once a day. If the rented server is lost, put the copy
in place and start the old service; stop the rented one first if it can still run.

## Backups

- **The plant log** lives on every device too, so a lost server loses no plant data. Still, make
  `ks backup --out …` now and then, and copy it offline. Backups are encrypted with a key derived from the passphrase
  of the last `export-root-key` (decision 0051): `backup` refuses to run before the first export, and a backup opens
  only with the passphrase that was current when it was made (`kks-server open-backup`, on any machine), so keep each
  passphrase as long as its backups.
- **The root key:** `walkdown-root.kksroot` + its passphrase in the signing folder ([[Releasing]]); since 2026-10-09
  also `walkdown-root-20261009.*`, the export the current backups open with.
- **Accounts** (server passwords) exist only on the server. After a lost server, people get new password links.

**If the machine dies** and there is no spare holding the storage key: the old server's sealed database can't be
opened elsewhere, by design (decision 0020). The plant
log is safe on the devices, and the root key in its backup. But a server that joins an existing plant (instead of
starting one) is **not built yet**: on that day the steps need work, not just a command.
