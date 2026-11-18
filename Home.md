# Walkdown

Walkdown (formerly **KKS Explorer**) finds any KKS code on a power plant's P&ID drawings and shows everything known
about it:
- the decoded code and where the equipment is;
- photos and notes;
- the operation-manual steps that use it.

It reads the tags straight off the vector PDFs. It works offline, and every device syncs with the plant's server and
with each other: on the same Wi-Fi, or across the internet through a relay.

| | |
|---|---|
| ![A drawing with a tag and its panel](images/screenshots/walkdown-drawing-and-tag.webp) | ![Search with the photo marks](images/screenshots/walkdown-search-photo-marks.webp) |
| A tag on the drawing and everything known about it | Search; the marks show which tags still need photos |
| ![Dark drawings](images/screenshots/walkdown-dark-drawings.webp) | <img src="images/screenshots/walkdown-phone.webp" alt="Walkdown on a phone" width="300"> |
| Dark drawings | On a phone |

(Made-up data: the drawings are Walkdown Plant's generated P&IDs of an invented plant.)

Alongside it is **[[Walkdown Plant]]**: a walkable 3D combined-cycle plant for training (Android, Windows, Linux), with
staff working the full day, permits and isolations, the water treatment plant and the camp, LAN multiplayer, lifts and
hoists, weather, the Workshop for taking equipment apart and generated P&IDs. The plant is generic and invented.

| | |
|---|---|
| ![The plant from outside](images/screenshots/plant-outside.webp) | ![The control room's screens](images/screenshots/plant-control-room-screens.webp) |
| The power block from outside | The control room's screens at base load |
| ![The Workshop, the gas turbine taken apart](images/screenshots/plant-workshop-taken-apart.webp) | ![Walkdown Plant on a phone](images/screenshots/plant-phone.webp) |
| The Workshop: the gas turbine taken apart | On a phone: the gas turbine hall and its card |

## For everyone

- [[Moving from KKS Explorer]]: how teammates moved in October 2026 (retired 2026-10-05)
- [[Using Walkdown on a phone]]
- [[Laptops]]: Windows and Linux

## For the plant's manager

- [[Manager guide]]: people, devices, approvals, drawings, internet sync, diagnostics
- [[Server]]: running, backing up and updating the plant's server
- [[Remote access]]: the Cloudflare Tunnel plan for a server inside the plant (not used: the plant's server has run on
  a rented server since 2026-10-10, see [[Server]])

## Walkdown Plant

- [[Walkdown Plant]]: what it is, what it has, where to get it
- [[Workshop]]: taking equipment apart, running it and seeing inside
- [[Weather]]: the weather, seen and heard

## For the maintainer

- [[Releasing]]: keys, building, signing, publishing
- [[Development]]: building and testing each part, where the specifications live
- History: [[Cutover 2026-10-03]] · [[KKS Explorer v1 notes]] · [[Architecture v1]] · [[Plan B P2P]] · [[iOS research]] · [[3D plant]] (Walkdown Plant's first requirements)

No plant data is in the repository or this wiki. A plant's drawings, tags, procedures and photos belong to that plant;
its manager publishes them to the plant's own devices.
