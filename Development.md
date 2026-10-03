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
| `ref/` | the Python reference of protocol v2 and its vectors |
| `docs/` | specifications (PROTOCOL-v2, PATHSTORE, COURSES, GLYPHLIB), decision records, the development policy, M6's requirements, capabilities and measurements |
| `app.py`, `server/`, `peer/`, `android/app`, `android/core`, `desktop.py`, `extractor/` | the old KKS Explorer (v1); removed once every phone has moved |

## Tests

- **Core:** `cd core && nim test`
- **Platform:** `cd platform/linux && nim test`
- **Python:** `.venv/bin/python -m unittest discover -s tests` (v1 and the protocol vectors)
- **End to end:**
  - `platform/linux/e2e/test_server_http.py`, `test_web_*.py`, `test_course_web.py` (the web, in 3 engines)
  - `apps/gnome/e2e/test_gnome.py` (also against the Flatpak: `e2e/flatpak-app.sh`)
  - `apps/windows/e2e/test_windows.py VM_IP` (also against the MSIX: `KKS_WIN_MSIX`)
  - `android/app2/e2e/test_app2.py`, `test_direct.py`, `test_move.py`, `test_update.py` (emulator)

## How decisions are made

`docs/evidence-first-*.md` is the policy: investigate the platform first, then write a decision record
(`docs/decisions/NNNN-*.md`), then the code; measure on the target. Every claim names its source, or says it is
unverified.
