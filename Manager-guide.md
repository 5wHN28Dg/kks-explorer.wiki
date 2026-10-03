# Manager guide

The manager is one person: the account that set up the plant. Admins manage members; the manager also manages admins,
the drawings and the plant's settings.

Where to do it:
- in a browser on the server's address (`http://<server>:8420`, then **Manage**), signed in with your password;
- or in Walkdown on your own phone or laptop, under **Manage**.

## Approvals

**Manage → Approvals** lists what members proposed: edits, photos, marked tags, deleted photos. Approve or reject each
one; a note explains a rejection. Changes that clash with a newer value show both sides.

## People and devices

- **Manage → People:**
  - add people (name, username, role); a password link is shown for those who sign in to the server;
  - promote or demote admins (manager only).
- **Manage → Devices:**
  - **Add a device with a QR code:** an invite for someone next to you. It works once, for 15 minutes.
  - **Waiting to join:** devices on the Wi-Fi that asked without a code. Accept only if the 6-digit code matches theirs.
  - **Remove** a lost or stolen device. It stops counting at once, and deletes the plant from itself if it ever
    connects again.
  - **Moving from the old app** lists phones still on KKS Explorer ([[Moving from KKS Explorer]]).

## Drawings

On the server's web page: **Manage → Drawings**. There you upload a P&ID PDF, follow the import log, preview the
result, re-import with another rotation, or remove a sheet. Each change is backed up first and published to every
device.

After a new sheet, check a sample of the automatically read tags; anything uncertain lands in **Review**.

## Internet sync

**Manage → Account → Internet relay** holds the relay address (manager only). Without one, devices sync only on the
same network. Everything that passes the relay is encrypted end to end: it can't read plant data. Devices connect
directly when the networks allow, through the relay otherwise.

## Diagnostics reports

**Manage → Account → Diagnostics reports** (switch on from your own phone or laptop, not on the server). Devices then
send you short error reports: crashes, failed syncs. Never plant data or passwords. Read them under
**Manage → Diagnostics**; **Copy** puts one on the clipboard, e.g. for Claude.

## The root key

The plant's root key settles the hardest cases: a new manager, or a stolen device of the manager. It lives on the
plant server. An encrypted backup (`walkdown-root.kksroot`) and its passphrase are in the maintainer's signing folder
([[Releasing]]). Keep a copy offline.

To put the key on another device: Walkdown for GNOME → **Manage → Account → Root key → Restore from a backup**.
