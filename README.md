# Graham Checkout

A browser-based Point of Sale system built as a static web app. Designed for iPadOS Safari with VoiceOver screen reader support, USB barcode/RFID scanner input, and camera-based scanning.

## Features

- **Barcode scanning** via USB scanner (keyboard emulator) or device camera
- **Automatic product lookup** against a classroom inventory list, then OpenFoodFacts, OpenBeautyFacts, OpenProductsFacts, and Open Library (ISBN)
- **Deterministic pricing algorithm** generates consistent prices from product category, brand, and barcode seed
- **Manual product entry** from the main screen, or as a fallback when a barcode isn't found
- **Quantity controls** on each cart line, with confirmation before clearing a sale
- **Gift card, cash, and split tender** — RFID, payment QR, or cash with change; a short gift-card balance can be applied first
- **Printable receipts** after a successful sale (AirPrint on iPad)
- **QR code generation** for gift cards in the admin panel
- **Admin card registration** by tapping an RFID card or entering an ID and starting balance
- **Optional Admin PIN** (classroom deterrent stored on-device; not encryption)
- **Settings** for theme, currency, tax rate, pricing bias, voice announcements, and missing-product behavior
- **Live exchange rates** from the ECB via Frankfurter, cached on-device, with built-in fallbacks when offline
- **Offline-capable PWA** after the first online visit (Add to Home Screen on iPad)
- **localStorage persistence** for inventory, gift card balances, settings, and the in-progress cart
- **Screen reader optimized** with semantic HTML, ARIA live regions, and native `<dialog>` focus trapping

## Deployment

Serve the repository root from any static host (GitHub Pages included). There is no build step.

Needed files: `index.html`, `classroom-comprehensive-inventory.json`, `manifest.webmanifest`, `sw.js`, `icon.svg`, and `apple-touch-icon.png`.

**GitHub Pages:**

1. Push this repo to GitHub
2. Go to Settings > Pages
3. Set Source to your main branch, root `/`
4. Access at `https://<username>.github.io/<repository-name>/`

**Add to Home Screen (iPad Safari):**

1. Open the deployed site once while online so the service worker can cache the app shell
2. Tap Share → Add to Home Screen
3. Later launches work offline for scanning the classroom list, cart, cash, and stored gift cards. Product APIs still need a network, and fall back to auto-generate or manual entry.

## Usage

### Getting Started

1. Open the app in a browser (Safari on iPad recommended)
2. On first launch, a welcome dialog explains lookup and checkout
3. Tap **Admin** in the top-right corner
4. Tap **Seed Test Data** to load sample gift cards ($50 equivalent each) and inventory items, or tap an RFID card to register it
5. Optionally set an **Admin PIN** in Settings so students cannot edit gift-card balances. Clearing Safari site data removes the PIN.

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
3. Pay remaining amount with any mix of:
   - **Tap RFID Card** — scan a gift card with the USB RFID reader
   - **Scan QR Code** — use the camera to scan a gift card QR code
   - **Pay Cash** — enter amount received (or Exact); change is shown when over-tendered
4. If a gift card covers only part of the total, the remainder stays due until cash or another card finishes the sale. Cancel discards unpaid tenders and does not change stored card balances.
5. On success, review the receipt and tap **Print receipt** if you want a paper copy
6. If the page reloads before payment, the current sale is restored on this device

### Admin Panel

- **Seed Test Data** creates three gift cards (IDs: `A1B2C3D4`, `E5F6G7H8`, `I9J0K1L2`) with a $50 equivalent and three sample inventory items. Seeding again asks before resetting those demo cards.
- **Add Gift Card** registers a new ID and starting balance. With Admin open, tap an RFID card to register it immediately.
- **Generate QR** creates a scannable QR code for any gift card, encoding its ID
- **Clear Saved Products** removes remembered lookups on this device. The classroom inventory file is not deleted.
- If a PIN is set, Admin asks for it once per tab session.

### Currency rates

Settings shows when rates were last fetched. **Refresh rates** updates USD→CAD/EUR/GBP/AUD/JPY from [Frankfurter](https://www.frankfurter.app/) (ECB data, no API key). Switching currency uses the latest cached rate; an in-progress cart is not silently repriced when rates refresh in the background. Offline, the app uses the last cached rates or built-in fallbacks.

## Tech Stack

- Vanilla HTML, CSS, JavaScript (no framework)
- [html5-qrcode](https://github.com/mebjas/html5-qrcode) (CDN) — camera barcode/QR scanning
- [qrcode.js](https://github.com/davidshimjs/qrcodejs) (CDN) — QR code image generation
- [Open Food Facts API](https://world.openfoodfacts.org/) — product data
- [Open Library API](https://openlibrary.org/dev/docs/api/books) — ISBN / book lookup
- [Frankfurter](https://www.frankfurter.app/) — exchange rates

## Hardware

Designed for an iPad with:

- USB barcode scanner (keyboard emulator mode)
- USB RFID reader (keyboard emulator mode)
- Built-in camera (for barcode/QR scanning)

The scanner interceptor detects rapid sequential keystrokes (6+ characters within 80ms per keystroke) followed by Enter, distinguishing hardware input from normal typing.
