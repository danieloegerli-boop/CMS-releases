# CMS-releases

Public release feed for **CMS** (UV-Inkjet Conversion & Colour Management).

The application source lives in a private repository; only distribution
artefacts live here so the in-app updater can fetch them anonymously (no token
ships in the app).

## Contents

| File | Purpose |
|---|---|
| `stable.json` | Manifest for the stable channel — version, notes, and the installer's URL + SHA-256. |
| `beta.json` | Manifest for the beta channel (optional). |
| GitHub Releases | Host the actual `CMS-Setup-<version>.exe` installers as release assets. |

The app polls `https://raw.githubusercontent.com/danieloegerli-boop/CMS-releases/main/stable.json`.

## How releases get here

CI in the private repo (`.github/workflows/release.yml`) builds + signs the
installer on every `v*` tag, creates a GitHub Release here with the `.exe`, and
commits the updated `stable.json`. Nothing is published by hand.

## Integrity

- Installer integrity: SHA-256 in the manifest, verified on download.
- Transport: HTTPS to GitHub.
- Optional: Ed25519 signature over the manifest (`signature` field), verified by
  the app when a public key is configured. See `packaging/sign_manifest.py`.
