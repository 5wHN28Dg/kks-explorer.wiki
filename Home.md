# Walkdown

Walkdown (formerly **KKS Explorer**) finds any KKS code on a power plant's P&ID drawings and shows everything known
about it:
- the decoded code and where the equipment is;
- photos and notes;
- the operation-manual steps that use it.

It reads the tags straight off the vector PDFs. It works offline, and every device syncs with the plant's server and
with each other: on the same Wi-Fi, or across the internet through a relay.

## For everyone

- [[Moving from KKS Explorer]]: how teammates moved in October 2026 (retired 2026-10-05)
- [[Using Walkdown on a phone]]
- [[Laptops]]: Windows and Linux

## For the plant's manager

- [[Manager guide]]: people, devices, approvals, drawings, internet sync, diagnostics
- [[Server]]: running, backing up and updating the plant's server
- [[Remote access]]: reaching the server from outside the plant (prepared, not live)

## For the maintainer

- [[Releasing]]: keys, building, signing, publishing
- [[Development]]: building and testing each part, where the specifications live
- History: [[Cutover 2026-10-03]] · [[KKS Explorer v1 notes]] · [[Architecture v1]] · [[Plan B P2P]] · [[iOS research]] · [[3D plant]]

No plant data is in the repository or this wiki. A plant's drawings, tags, procedures and photos belong to that plant;
its manager publishes them to the plant's own devices.
