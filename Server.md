# The plant server

The server is Walkdown's always-on device. It serves the web pages for browsers and keeps the plant log for everyone.
Since the cutover (2026-10-03) it is the v2 server, installed per user under `~/kks-server`, separate from the
development checkout.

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

## Updating

From a checkout of the new version:

    deploy/install-server-user.sh             # builds and switches app/current; never touches config or state
    systemctl --user restart kks-server

Rollback: `ln -sfn $(readlink ~/kks-server/app/previous) ~/kks-server/app/current`, then restart.

## Backups

- **The plant log** lives on every device too, so a lost server loses no plant data. Still, make
  `ks backup --out …` now and then, and copy it offline. Backups are encrypted with a key derived from the passphrase
  of the last `export-root-key` (decision 0051): `backup` refuses to run before the first export, and a backup opens
  only with the passphrase that was current when it was made (`kks-server open-backup`, on any machine), so keep each
  passphrase as long as its backups.
- **The root key:** `walkdown-root.kksroot` + its passphrase in the signing folder ([[Releasing]]); since 2026-10-09
  also `walkdown-root-20261009.*`, the export the current backups open with.
- **Accounts** (server passwords) exist only on the server. After a lost server, people get new password links.

**If the machine dies:** the old server's sealed database can't be opened elsewhere, by design (decision 0020). The plant
log is safe on the devices, and the root key in its backup. But a server that joins an existing plant (instead of
starting one) is **not built yet**: on that day the steps need work, not just a command.
