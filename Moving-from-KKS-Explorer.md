# Moving from KKS Explorer to Walkdown

> **Retired on 2026-10-05** (decision 0048): the move path was removed from the server and Walkdown. A phone still on
> KKS Explorer now installs Walkdown (`walkdown.apk` from the latest release) and joins with a QR code from an admin
> ([[Using Walkdown on a phone]]); changes it never sent stay behind. The page below is kept as a record.

KKS Explorer has become **Walkdown**, a new native app. Moving takes one update and a few taps. Nothing to type, and
nothing is lost: photos and changes your phone hasn't sent yet come along.

## On your phone

1. Open **KKS Explorer** → **Account** → **Updates** → **Download and install** (tap **Check now** first if it
   doesn't show version 0.9.0). Confirm in Android's dialog.
2. KKS Explorer now shows *"KKS Explorer is now Walkdown"*. Tap **Install Walkdown** and confirm. The first time,
   Android may ask you to allow installs from KKS Explorer: allow it, then go back.
3. Open **Walkdown**. It says *"Moving from KKS Explorer"* and joins the plant by itself. Your unsent photos and
   changes go to the approvers as usual.
4. Back in KKS Explorer, tap **Remove the old app**.

Be on the plant Wi-Fi, or have internet, during step 3. If the move stops (no connection), Walkdown says so: tap
**Try again** later. Nothing is lost meanwhile.

## Good to know

- Walkdown keeps itself up to date: a banner says when a new version is out. Tap **Install**.
- If you removed Walkdown or reset it after the move, the move can't run a second time. Join again: ask an admin for a
  QR code ([[Using Walkdown on a phone]]).
- The manager sees under **Manage → Devices** (or `kks-server v1-status`, [[Server]]) which old-app phones haven't
  moved yet.

How it works (for the curious): the old app proves to the new server, with its own key, that the phone is yours, and
hands its unsent changes to Walkdown. Decision record
[0042](https://github.com/5wHN28Dg/kks-explorer/blob/main/docs/decisions/0042-v1-phone-migration.md), protocol
[§21a](https://github.com/5wHN28Dg/kks-explorer/blob/main/docs/PROTOCOL-v2.md).
