# Yuvomi Pantry Scanner

A small, installable web app for scanning product barcodes, looking up product information on Open Food Facts, and adding items to a Yuvomi pantry.

**[Open the app](https://mlb93.github.io/YuvomiPantryScanner/)**

## Features

- Scan a barcode with the device camera or enter it manually.
- Fetch product details from Open Food Facts.
- Edit the product name, quantity, unit, best-before date, location, category, and notes before adding the item.
- Connect directly to a Yuvomi instance; no intermediary server is used.
- Install the app from a supported browser as a Progressive Web App (PWA).
- Choose English or German automatically based on the browser language.

## Use the hosted app

The app is designed for GitHub Pages.
GitHub Pages serves the app over HTTPS, which is required for camera access. The browser must support the built-in `BarcodeDetector` API to scan; manual barcode entry is available otherwise.
To install, use the browser's **Install app** or **Add to Home Screen** option. On iOS, use Safari's **Share → Add to Home Screen**.

## Connect to Yuvomi

1. Open **Yuvomi connection and settings**.
2. Enter the base URL of your Yuvomi instance and its API key.
3. Select **Connect and load locations**.
4. Choose a location and category, then add products to the pantry.

The app calls the Yuvomi API directly from your browser. The Yuvomi instance must be reachable from the device and allow cross-origin requests (CORS) from the GitHub Pages origin. The API key is sent to the configured Yuvomi instance; it is never sent to this repository by the app.

If you allow local storage in the app, the Yuvomi URL, API key, and last-used location and category are saved in that browser. If you reject, saved app settings are cleared, the app continues to work for the current page session, and the choice is asked again on a later visit. The app does not set cookies or use analytics.

## Open Food Facts

Barcode lookups are sent directly from the browser to the Open Food Facts API and request English product fields. The app includes Open Food Facts attribution in its interface. Product data is provided under the [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1.0/) and individual records under the [Database Contents License 1.0](https://opendatacommons.org/licenses/dbcl/1.0/).

## Run locally

Open `index.html` directly for basic use, or serve the repository directory over localhost to test camera access and the web app manifest. For camera scanning, use HTTPS or localhost rather than a `file://` URL.

## Project files

- `index.html` — app markup, styles, translations, and client-side logic.
- `manifest.webmanifest` — installable web app metadata.
- `icons/` — app icons for browsers and Apple devices.
