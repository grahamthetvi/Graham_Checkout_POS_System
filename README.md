# Graham Checkout

A browser-based Point of Sale system built as a single HTML file. Designed for iPadOS Safari with VoiceOver screen reader support, USB barcode/RFID scanner input, and camera-based scanning.

## Features

- **Barcode scanning** via USB scanner (keyboard emulator) or device camera
- **Automatic product lookup** against a classroom inventory list, then OpenFoodFacts, OpenBeautyFacts, OpenProductsFacts, and Open Library (ISBN)
- **Deterministic pricing algorithm** generates consistent prices from product category, brand, and barcode seed
- **Manual product entry** from the main screen, or as a fallback when a barcode isn't found
- **Quantity controls** on each cart line, with confirmation before clearing a sale
- **Gift card payments** via USB RFID reader, or QR code scanned with the device camera
- **QR code generation** for gift cards in the admin panel
- **Admin card registration** by tapping an RFID card or entering an ID and starting balance
- **Settings** for theme, currency, tax rate, pricing bias, voice announcements, and missing-product behavior
- **localStorage persistence** for inventory, gift card balances, settings, and the in-progress cart
- **Screen reader optimized** with semantic HTML, ARIA live regions, and native `<dialog>` focus trapping

## Deployment

This is a single `index.html` file plus `classroom-comprehensive-inventory.json`, with no build step. Serve both from any static host.

**GitHub Pages:**

1. Push this repo to GitHub
2. Go to Settings > Pages
3. Set Source to your main branch, root `/`
4. Access at `https://<username>.github.io/<repository-name>/`

## Usage

### Getting Started

1. Open the app in a browser (Safari on iPad recommended)
2. On first launch, a welcome dialog explains lookup and checkout
3. Tap **Admin** in the top-right corner
4. Tap **Seed Test Data** to load sample gift cards ($50 equivalent each) and inventory items, or tap an RFID card to register it

### Scanning Products

- **USB scanner:** Scan any barcode. The app detects rapid keystroke input automatically.
- **Camera:** Tap **Scan with Camera** to open the viewfinder. Point at a barcode.
- **Manual:** Tap **Add Item Manually** to enter a name and price without a scan.
- If the product is in local inventory, it's added to the cart immediately.
- Otherwise the classroom inventory list is checked (works offline once loaded).
- If not listed, the app queries product APIs. Found products get a generated price and are saved locally.
- If nothing is found, Settings controls whether the app auto-generates a practice listing or asks for manual entry.

### Checkout

1. Adjust quantities with **+** / **−** on each line if needed
2. Tap **Charge** when the cart has items
3. The payment dialog offers two options:
   - **Tap RFID Card** — scan a gift card with the USB RFID reader
   - **Scan QR Code** — use the camera to scan a gift card QR code
4. On successful payment, the receipt, remaining balance, and a cleared cart are shown
5. If the page reloads before payment, the current sale is restored on this device

### Admin Panel

- **Seed Test Data** creates three gift cards (IDs: `A1B2C3D4`, `E5F6G7H8`, `I9J0K1L2`) with a $50 equivalent and three sample inventory items. Seeding again asks before resetting those demo cards.
- **Add Gift Card** registers a new ID and starting balance. With Admin open, tap an RFID card to register it immediately.
- **Generate QR** creates a scannable QR code for any gift card, encoding its ID
- **Clear Saved Products** removes remembered lookups on this device. The classroom inventory file is not deleted.

## Tech Stack

- Vanilla HTML, CSS, JavaScript (no framework)
- [html5-qrcode](https://github.com/mebjas/html5-qrcode) (CDN) — camera barcode/QR scanning
- [qrcode.js](https://github.com/davidshimjs/qrcodejs) (CDN) — QR code image generation
- [Open Food Facts API](https://world.openfoodfacts.org/) — product data
- [Open Library API](https://openlibrary.org/dev/docs/api/books) — ISBN / book lookup

## Hardware

Designed for an iPad with:

- USB barcode scanner (keyboard emulator mode)
- USB RFID reader (keyboard emulator mode)
- Built-in camera (for barcode/QR scanning)

The scanner interceptor detects rapid sequential keystrokes (6+ characters within 80ms per keystroke) followed by Enter, distinguishing hardware input from normal typing.
