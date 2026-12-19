# Language of Love 🌹

A romantic, single-page anniversary experience built around the supplied 3D rose.

## Features
- The original Three.js rose scene, including its 3,200 text particles, 48 petal layers, multilingual phrase atlas, curved stem, leaves, lighting, drifting petals, mist, stars, embers, and orbit controls.
- Anniversary dedication: “Happy Anniversary my penguin”.
- Introductory hero section and navigation.
- A multilingual phrase gallery populated from the same language dataset used by the rose.
- A floral QR card that encodes the deployed website URL, with download-as-PNG and copy-link actions.
- Responsive layout for desktop and mobile.

## Publish
GitHub Actions deploys the root directory to GitHub Pages whenever changes are pushed to `main`. In repository Settings → Pages, select **GitHub Actions** as the deployment source if it is not already selected.

The QR code is generated from the current page URL, so it points to the live website after deployment.

Three.js and QRCode.js are loaded from public CDNs; an internet connection is required.
