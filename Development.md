# Development

The repository holds the code and the specifications the code is checked against. This wiki holds the guides.

## Where things are

| | |
|---|---|
| `core/` | the Nim core, sans I/O: log, replay, sync, the local API (`cd core && nim test`) |
| `platform/linux/`, `platform/windows/` | sockets, TLS, storage, mDNS; the server `kks_server.nim` |
| `apps/gnome/`, `apps/windows/`, `android/app2/` | Walkdown for GNOME, Windows, Android (each has a README: build, test) |
| `importer/` | `kks-import`: the drawing reader in Nim |
| `index.html`, `admin.html`, `course*.js`… | the web pages for browsers (served by the server) |
| `relay/` | the internet relay (Cloudflare Worker) |
| `apps/plant3d/` | [[Walkdown Plant]], the Godot project (its README: build, run, test); `data/plant3d/` its content, `ref/plant3d*.py` the engine's reference |
| `relay-plant/` | Walkdown Plant's multiplayer relay (Cloudflare Worker, built, not deployed) |
| `ref/` | the Python reference of protocol v2 and its vectors |
| `docs/` | specifications (PROTOCOL-v2, PATHSTORE, COURSES, GLYPHLIB, PLANT3D and `plant3d/`), decision records, M6's requirements, capabilities and measurements |
| `relay/twin.py` | the relay's Python twin, for the tests (`python3 relay/twin.py PORT`) |
| `importer/fontlib.kgl` | the reader's glyph library |

The old KKS Explorer code (Python server, WebView Android app, desktop package, Python reader) was removed on
2026-10-03 and stays in git history. Its notes: [[KKS Explorer v1 notes]].

## Tests

- **Core:** `cd core && nim test`
- **Platform:** `cd platform/linux && nim test`
- **Python:** `.venv/bin/python -m unittest discover -s tests` (the protocol vectors, strict JSON, path store,
  courses), with `.venv` from `requirements-dev.txt`
- **End to end:**
  - `platform/linux/e2e/test_server_http.py`, `test_web_*.py`, `test_course_web.py` (the web, in 3 engines)
  - `apps/gnome/e2e/test_gnome.py` (also against the Flatpak: `e2e/flatpak-app.sh`)
  - `apps/windows/e2e/test_windows.py VM_IP` (also against the MSIX: `KKS_WIN_MSIX`)
  - `android/app2/e2e/test_app2.py`, `test_direct.py`, `test_update.py` (emulator)
- **Walkdown Plant:** `apps/plant3d/build.sh` (the content check, the content build and the app's tests)

## How decisions are made

The evidence-first policy (the repository's CLAUDE.md, "Engineering decisions in this project"): investigate the
platform first, then write a decision record (`docs/decisions/NNNN-*.md`), then the code; measure on the target. The
capability matrix is `docs/m6/CAPABILITIES.md`. Every claim names its source, or says it is
unverified.
