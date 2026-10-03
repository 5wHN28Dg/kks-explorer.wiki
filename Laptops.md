# Walkdown on laptops

The files are in the [latest release](https://github.com/5wHN28Dg/kks-explorer/releases/latest).

## Windows 10 and 11

1. **Trust the certificate once.**
   - Open `windows-msix.cer` → Install Certificate → **Local Machine** → *Place all certificates in the following
     store* → **Trusted People**. This needs admin rights.
   - IT can do it for all laptops by Group Policy instead.
   - Its subject is `CN=Walkdown`; its SHA-256 fingerprint starts with `15:22:2B:FC`.
2. **Open `Walkdown.msix`** → Install.
3. **Start Walkdown** from the Start menu, or type `walkdown` in a terminal.

Uninstalling removes Walkdown's local data with it. Sync before uninstalling if you have unsent changes.

## Linux (GNOME)

    flatpak install --user flathub org.gnome.Platform//50     # once
    flatpak install --user --bundle walkdown.flatpak

Then start Walkdown from the app grid.

## Joining

The same four ways as on a phone ([[Using Walkdown on a phone]]). A laptop can also scan an invite QR with its
webcam (Join with a code → Scan with the camera).

## Updates

For now, a new version is installed by hand from the newest release, the same way.
