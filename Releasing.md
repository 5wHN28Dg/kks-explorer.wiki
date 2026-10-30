# Releasing

Devices check the newest GitHub release of `5wHN28Dg/kks-explorer` once a day and **only ask**: nothing installs
without a tap.

## The keys

All in `~/.config/kks-explorer/signing/` on the maintainer's machine (folder 700, files 600). They are never in the
repository or CI. **Back up the whole folder offline**, e.g. a USB stick kept in a drawer (with the passwords on another medium).
The old v1 key `release-ed25519.key` is no longer used (v1 retired 2026-10-05).

| File | What it signs | If it is lost |
|---|---|---|
| `kks-release.jks` + `keystore.properties` | Android APKs: the old app and Walkdown (RSA 4096, certificate SHA-256 `1A:3A:2B:53:…:DE:B0`) | Android refuses updates: every phone reinstalls by hand |
| `release-p256.pem` | `release.json.p256`: Walkdown checks it (decision 0044) | Walkdown can't update itself; one manual install of a version pinning a new key |
| `windows-msix.pfx` + `windows-msix.password` (`.cer`/`.crt` public) | Walkdown's MSIX (`CN=Walkdown`, to 2056, decision 0043) | Windows won't take updates as the same app |
| `walkdown-plant.jks` + `walkdown-plant.properties` | Walkdown Plant's APK (its own key, decision 0054; never Walkdown's) | Android refuses plant updates: reinstall by hand |
| `walkdown-root.kksroot` + `walkdown-root.passphrase` | — the plant's root key backup ([[Server]]) | the root key exists only on the server |

`KKS_SIGNING=/path/to/keystore.properties` points the Android build at another folder (e.g. the USB stick).

## Making a release

1. **Version and commit:** bump `VERSION` (Android's versionCode follows: a·10000 + b·100 + c), commit, push.
2. **Rehearse on shrunk builds** (R8, as shipped, but debug-signed with the test receivers), on the emulator:

       cd android && ./gradlew :app2:assembleRehearsal
       python3 android/app2/e2e/test_app2.py   android/app2/build/outputs/apk/rehearsal/app2-rehearsal.apk SERVER IMPORTER
       python3 android/app2/e2e/test_direct.py android/app2/build/outputs/apk/rehearsal/app2-rehearsal.apk SERVER
       python3 android/app2/e2e/test_update.py android/app2/build/outputs/apk/rehearsal/app2-rehearsal.apk /tmp/walkdown-9.9.9.apk SERVER
       # test_update needs a newer APK: ./gradlew :app2:assembleDebug -PkksVersion=9.9.9, copied to /tmp/walkdown-9.9.9.apk
       # (that build overwrites the debug output path). test_update prints "app under test: … not debuggable": check it.
       # Before 2026-10-09 test_update ignored its arguments and tested the debug output path (#128).
       # On the rehearsal the run-as steps (test_dark, test_photo_queue, test_flow's wipe check) are skipped subtests.
3. **Android:** `./gradlew :app2:assembleRelease` gives `walkdown.apk` (arm64-v8a only, 18 MB: no 32-bit phones; decision 0046).
   Since v1 was retired (2026-10-05, decision 0048) releases carry no bridge `kks-explorer.apk` and no Ed25519
   `release.json.sig`: only `release.json` + `release.json.p256`.
4. **Windows:**

       KKS_MSIX_PASS=$(cat ~/.config/kks-explorer/signing/windows-msix.password) \
         packaging/windows/make-msix.sh VM_IP ~/.config/kks-explorer/signing/windows-msix.pfx Walkdown.msix

   This needs a Windows VM for MakeAppx (apps/windows/README); copy `windows-msix.cer` next to it. The ARM64 package
   the same way, with `KKS_WIN_ARCH=aarch64` and `Walkdown-arm64.msix` (decision 0047; llvm-mingw is fetched by
   itself).
5. **Linux:** build the Flatpak bundle `walkdown.flatpak` (apps/gnome/README). The ARM64 bundle comes from the
   `ARM64` workflow on GitHub (an ARM64 runner) for the release's commit:
   `gh run download RUN_ID -n walkdown-aarch64-aarch64.flatpak` (the builder action adds the architecture to the
   artifact's name; the file inside is `walkdown-aarch64.flatpak`).
6. **Sign and publish:** if main has moved past the release commit, tag it first (`git tag vVERSION COMMIT && git push
   origin vVERSION`: the release is then made on that tag, not on main's head). Put everything in one folder with notes
   and run

       python3 tools/release.py VERSION DIR --notes notes.md --publish --yes

   It writes `release.json`, signs it with both keys, checks both signatures, and creates the GitHub release. The
   first lines of the notes are what phones show under Updates: say there what to tap.

   Run it from a checkout of the release commit (`git checkout COMMIT`). Since 2026-10-15 it signs nothing unless
   that checkout is clean (no changed or new files; ignored ones such as `.idea/` don't count), origin holds the
   commit, a tag `vVERSION` on origin (if there is one) names it, and `walkdown.apk` and the MSIX packages carry it
   (each build compiles in the commit it was built from). The GitHub release is created on that commit (`--target`),
   so the tag is right even when main has moved on. Not checked from the files: the Flatpak bundles (compressed) and
   whether a build had local changes, so build every package from a clean checkout of the release commit.
   Since 2026-10-19 `--publish` also refuses unless every CI run on the release commit has finished and passed, and
   GitHub's latest release is a Walkdown `vX.Y.Z`; the new release is made latest explicitly (`--latest`).
7. **Check it as the devices will:** `releases/latest` is the new tag, both signatures verify, every file matches its
   hash.

## Walkdown Plant releases

Walkdown Plant (the 3D plant, `apps/plant3d`) is released from this repository too, as **`plant-vX.Y.Z`, never as
latest**: GitHub's latest release is what Walkdown's updater reads, so a plant release made latest would stop every
phone's Walkdown updates (decision 0054 §8). The tools enforce it: `tools/plant_release.py` creates the release with
`--latest=false` and refuses unless the latest release is a Walkdown `vX.Y.Z` (and checks afterwards that it still
is, making it latest again if not); `tools/release.py` passes `--latest` for Walkdown. Both refuse unless every CI
run on the release commit has finished and passed (Walkdown Plant app among them, so a commit pushed only as a tag is refused; the plant also needs the commit on main). Policy checks run on `plant-v*` tags as on `v*`.

1. **Version:** `python3 tools/plant_release.py bump X.Y.Z` (project.godot's `application/config/version`, the
   Android version name and code a·10000 + b·100 + c), commit, push, merge; wait for CI.
2. **Build** from a clean checkout of the release commit (each build records its commit and whether the checkout
   had changes; About shows it, and the release tool refuses packages with changes or of another commit):

       tools/plant3d/bench/offscreen.sh apps/plant3d/build.sh release

   It bakes the lightmap and the shaders and makes `export/walkdown-plant.apk` (signed with `walkdown-plant.jks`),
   the Linux `.pck` and `export/windows*/WalkdownPlant.exe` (x86_64 and ARM64).
3. **Windows:** with a Windows VM for MakeAppx (apps/windows/README; hold `~/kks-work/build/vm.lock`):

       KKS_MSIX_PASS=$(cat ~/.config/kks-explorer/signing/windows-msix.password) \
         apps/plant3d/msix/make-msix.sh VM_IP ~/.config/kks-explorer/signing/windows-msix.pfx WalkdownPlant.msix
       KKS_MSIX_PASS=… KKS_WIN_ARCH=aarch64 apps/plant3d/msix/make-msix.sh VM_IP …/windows-msix.pfx WalkdownPlant-arm64.msix

   Copy `windows-msix.cer` next to them (the same `CN=Walkdown` certificate IT already trusts). Check the package in
   the VM with `apps/plant3d/msix/test_msix_vm.py VM_IP WalkdownPlant.msix windows-msix.cer` (installs, walks on
   both drivers, opens `walkdown-plant://` links, removes everything again). Tests sign only with
   `make-msix.sh --test-cert DIR`.
4. **Linux:** `apps/plant3d/flatpak/build.sh --bundle walkdown-plant.flatpak BUILD_DIR --disable-rofiles-fuse` (the option where FUSE is not available to flatpak-builder, as for Walkdown) (its AppStream release
   entry is made from the version; nothing is installed).
5. **Publish:** put `walkdown-plant.apk`, `WalkdownPlant.msix`, `WalkdownPlant-arm64.msix`, `windows-msix.cer` and
   `walkdown-plant.flatpak` in one folder, then

       python3 tools/plant_release.py X.Y.Z DIR --notes notes.md            # a dry run: checks everything
       python3 tools/plant_release.py X.Y.Z DIR --notes notes.md --publish  # asks, then publishes

   If main has moved past the release commit, tag it first (`git tag plant-vX.Y.Z COMMIT && git push origin
   plant-vX.Y.Z`).
   The release commit must have had the Walkdown Plant app workflow run on it (it runs only when plant files change):
   release the merge that bumped the version, or start the workflow on a branch whose head is that commit
   (`gh workflow run plant3d-app.yml --ref BRANCH`). The tools also check the APK's signer (`CN=Walkdown Plant`,
   with the Android SDK's apksigner), the MSIX packages' publisher, architecture, version and signature, and
   `windows-msix.cer`; the bundle refuses a `.pck` not built from the checkout's commit without changes.
6. **Check:** `releases/latest` is still Walkdown's newest `vX.Y.Z`; the plant release shows "plant-vX.Y.Z".

Updates are by hand for now (the plant app has no network permission): install the new APK, MSIX or bundle over
the old one.

### Walkdown Plant releases so far

- **plant-v0.3.0** (2026-10-30): the staff and their roles (crews, maintenance, HSE, contractors, the water treatment plant's people) shown as people at work, permits and personal locks, the water treatment plant (walkable and operable), the site and the camp, Together (LAN sessions of up to 8 players), gamepads hiding the touch controls, and faster and smoother play. Not latest (`releases/latest` stayed v0.10.6). Released from #284's merge (badd6da), after the bump (#285, b34e1c7). **Why not the bump's merge:** its first build crashed on every quit of the desktop app (Linux exit 139, Windows 0xC0000005: the HUD freed the input mode node while the root was tearing the tree down), found by the Linux start check before publishing; fixed in #286 with `tests/test_app_quit.gd`. Then #284 fixed a role claimed before the host's welcome being dropped, so the release moved to its merge. The release build ran its unsharded app tests with `GODOT_TIMEOUT=900` (the 70 files now take about 600 s on a busy laptop; CI shards them). Checked: the x64 MSIX in the Windows 11 VM (`test_msix_vm.py`, and a quit with `--quit-after`: exit 0, no teardown errors; the crashing build gave 0xC0000005 there), the Linux export offscreen (a 60 s walk, no frame over 100 ms, and two quits with exit 0), the APK on the Note 9 (starts, opens a `walkdown-plant://kks/` link, continues a saved run, walks with the touch stick, opens Together). Not run: the ARM64 MSIX and the Flatpak bundle on a machine, and a Together session between devices on the release build.
- **plant-v0.2.1** (2026-10-22): walk or run at a variable speed (analogue sticks, a walking pace setting, a run key that can toggle), the look polish and the photo-informed halls (trusses, cranes, tiled floors, firewalls, painted pipe names), handwheels on unpowered cooling water valves, repairable faults, and a hot restart scenario and procedure. Runs saved by earlier builds can't be continued. Released from the 0.2.1 bump's merge (#237, e3dbce8), not latest (`releases/latest` stayed v0.10.5). **Why there is no 0.2.0:** plant-v0.2.0 was tagged at 02a8cfd and fully built, but that commit's `.gitleaks.toml` predates the secrets scan's allow list (#236), so its Policy run could never pass the CI gate; the tag stays, unpublished, and 0.2.1 carries everything it had plus walk and run (#235). The Tests run on the release commit was cancelled once by GitHub's concurrency queue (a newer main push replaced it while pending) and was re-run in place before publishing. Checked: the x64 MSIX in the Windows 11 VM (`test_msix_vm.py`: installs, walks on both drivers, opens `walkdown-plant://` links, removes), the APK on the Note 9 (installs over 0.2.0, starts, says a 0.2.0 saved run can't be continued, walks with the touch stick pushed a little and jogs with it pushed fully, opens a `walkdown-plant://kks/` link on its card). Not run: the ARM64 MSIX and the Flatpak bundle on a machine, and running (Shift or a stick click) on a device, since touch has no run button.
- **plant-v0.1.0** (2026-10-21): the first release: one train of an invented combined-cycle plant to walk through, with its behaviour model, procedures and tours, alarms and control room screens. Android (arm64), Windows (x64 and ARM64 MSIX) and Linux (Flatpak). Made with `tools/plant_release.py` (not latest; `releases/latest` stayed Walkdown's). The release commit was the 0.10.5 bump's merge, which changed no plant file, so the Walkdown Plant app workflow was started on it by hand (`gh workflow run plant3d-app.yml --ref` a branch at that commit). Checked: the x64 MSIX in the Windows 11 VM (`test_msix_vm.py`: installs, opens `walkdown-plant://` links, removes), the APK on the Note 9 (installs over the earlier test build, walks, continues a saved run, opens a `walkdown-plant://kks/` link). The ARM64 MSIX, the Flatpak bundle and the Walkdown-to-plant round trip on a phone were not run.

## What devices do

- **Walkdown on Android:** a banner, then Install. The APK is checked against the signed manifest, and Android asks to
  confirm.
- **The old app (0.8.x):** Account → Updates → Download and install.
- **Laptops:** a manual install of the new MSIX or Flatpak bundle, for now.

## Releases so far

- **0.10.6** (2026-10-22): course progress follows a person between their own devices, sealed so only those devices can read it (#233, decision 0062): pair once under Learning → Your devices by comparing a 6-digit code; the web app keeps progress in that browser; nothing can be recovered once every paired device is lost. Also the faster start on every platform (#225, decision 0061). Released from the bump's merge ff9eef0 (tag pushed first). The Android e2e was not re-run in full: nothing under `android/`, `core/` or the JNI changed after #233, which ran test_app2 (three parts) and test_direct on its final code; test_update passed on the rehearsal build (0.10.6 → 9.9.9, not debuggable). CI on the release commit needed reruns: GitHub's Azure Ubuntu mirror stalled `apt-get` that night (python hung twice on the PR and once on main; gnome-e2e and WebKit timed out once), and a rerun queued behind another main run was cancelled by the Tests workflow's concurrency group (re-run when no main run is pending). The server was redeployed from the tag the same night.
- **0.10.5** (2026-10-21): `walkdown://` links into Walkdown from other apps (Walkdown Plant among them) on Android, Linux and Windows: a tag on its drawing or a course page; anything else, and any link on a device that has not joined, is ignored. Released from the same commit as Walkdown Plant 0.1.0. The Android e2e was not re-run: nothing under `android/`, `core/` or the JNI had changed since #211, which ran it; the release APK was checked on the Note 9 (the links reach its LinkActivity after R8, nothing crashes). The same day Pillow went to 13.0.0 (#228) for the policy's dependency check.
- **0.10.4** (2026-10-15): About Walkdown on every app and on the server (version, build commit and a link to that
  source, the licence, every third-party part with its licence and NOTICE, course photo credits); Copy details /
  Troubleshooting for support; Windows: Esc in a multi-line box no longer empties the window. The first release made
  through `release.py`'s new checks (clean checkout, pushed and tagged commit, commit inside the APK and the exe).
- **0.10.3** (2026-10-15): the Linux app's drawings sharp on high-resolution screens and smooth to pan; Android course
  figures can be zoomed and enlarged; "Discard your edits?" before leaving a typed form (Linux); typed text kept through
  syncs (Windows); course headings as written and numbers kept with their units; floor fixes for photos; Escape ends
  modes (Linux).
- **0.10.2** (2026-10-13): a fourth course, Instrumentation and control; an open edit form keeps what was typed when
  a sync arrives or a queued photo is sent (Windows, Linux); Windows buttons no longer stop working after long use or
  act on a replaced panel; course rendering fixes on all three apps. The tag was pushed at the release commit before
  `release.py` ran, because main had moved on (gh otherwise tags main's head).
- **0.10.1** (2026-10-11): Photo for all asks for the floor up front instead of refusing (a member's floor waits for
  approval), and tags from any drawing can be selected by search or by typing codes, on every app. On the server and
  the web the same days: the server moved to a rented machine, sign-up with the plant's code, the web app fully
  offline, sign-ins that renew while used, a web sign-in for people who joined with the app.
- **0.10.0** (2026-10-10): valve types from the drawings' symbols, links between drawings, a coverage dashboard, dark
  drawings, several tags at once, photos compressed in the background and kept on the device until the server has
  them, draft descriptions, who did what, grouped approvals, a leaderboard; the Windows app on par with the others. The
  server (memory capped, sync in bounded memory), plant data v13 (valve symbols, connectors, draft descriptions) and
  the relay (room key, decision 0050: devices before 0.10.0 can't use it) were deployed the same day.
- **0.9.3** (2026-10-07): Android no longer crashes on the largest drawings; the Linux app no longer crashes on a
  trackpad pinch and draws sharp at every zoom; sync limits against devices outside the plant. The server's security
  fixes (web pages on 127.0.0.1 only, request limits, stored content served safely) were deployed the same day.
- **0.9.2** (2026-10-04): Walkdown's Android icon and name, its Windows name (0.9.0 and 0.9.1 showed "KKS Explorer").
  The same day, plant data v4 fixed the rotated drawings (an importer bug since the cutover) and the server moved to
  0.9.2.
- **0.9.1** (2026-10-03): a stalled direct connection falls back to the relay.
- **0.9.0** (2026-10-03): the cutover release. The bridge, Walkdown for Android, Windows and Linux.
- **0.8.0** (2026-09-29): KKS Explorer.
