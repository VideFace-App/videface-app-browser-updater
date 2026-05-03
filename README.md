# VideFace App Browser Updater

Public release artifacts for the VideFace desktop application auto-updater.

This repository hosts:
- Signed NSIS installers (.exe)
- Tauri updater bundles (.nsis.zip)
- Minisign signatures (.sig)
- Updater manifests (latest.json)

The Tauri updater plugin polls this repository every 30 minutes from
each installation. The repo is intentionally public so unauthenticated
clients can fetch `releases/latest/download/latest.json`.

Source code lives in the private repository
`VideFace-App/videface-desktop`.