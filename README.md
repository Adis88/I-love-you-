# Language of Love 🌹

A standalone, mobile-friendly experience featuring a rotating 3D rose whose layered petals are filled with multilingual declarations of love.

## Features
- 3D rose built from curved, layered petal geometry.
- Petal surfaces filled with repeated multilingual love phrases; green text textures on the stem and leaves.
- Slow rotation, pointer/touch drag control, and zoom.
- Language phrase gallery.
- Floral QR card generated in the browser. The QR encodes the deployed website URL and can be downloaded as a PNG.

## Publish
GitHub Actions deploys the root directory to GitHub Pages whenever changes are pushed to `main`. In repository Settings → Pages, select **GitHub Actions** as the deployment source if it is not already selected.

The QR code is generated from the current page URL, so it automatically points to the live website once deployed.

Three.js and QRCode.js are loaded from public CDNs; an internet connection is required.
