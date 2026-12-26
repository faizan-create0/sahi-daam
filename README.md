# Sahi Daam · صحیح دام

**Check the price of the groceries in your bag.** Sahi Daam is a bilingual shopping assistant for Lahore, built as a hackathon project. Enter the shop’s quote and the amount you’re buying to compare the total with a dated price notice. Switch between English and Urdu at any point.

[Quick start](#quick-start) · [Try the sample trip](#try-the-sample-trip) · [Demo script](docs/DEMO.md) · [One-page overview](docs/summary.pdf) · [Feature guide](docs/FEATURES.md)

![Sahi Daam’s price catalogue with grocery, vegetable and fruit categories](docs/screenshots/prices.jpg)

## Try the sample trip

Open **Settings → Try a sample trip**. The app keeps the fictional shops, prices and budget separate from your own records.

1. In **Scan**, select the sample tomatoes. At **Rs 160/kg**, a 750 g bag costs **Rs 120**. The sample list puts the same bag at **Rs 90**. Show the shopkeeper the bilingual slip to explain the **Rs 30** difference.
2. Use **Jump to checkout** to see the same tomatoes alongside a Rs 600 packet of tea. The Rs 720 basket takes the shopper Rs 20 over budget.
3. Change the tomato quote to Rs 120/kg. The basket drops to Rs 690. Confirm payment to save a local receipt and see Rs 10 left for the month. The app records the purchase without moving money.

Select **Leave sample** to return to your own records. The screenshots below show the scanner, the Urdu price comparison, and sample checkout.

| Recognize produce | Compare in Urdu | Review the basket |
| :---: | :---: | :---: |
| ![Scanner showing sample tomatoes](docs/screenshots/scanner.jpg) | ![Urdu slip comparing 750 g of tomatoes with the sample rate](docs/screenshots/slip-urdu.jpg) | ![Two sample items totaling Rs 720](docs/screenshots/basket.jpg) |

## Quick start

Use **Node.js 22.18 or newer** and npm. No API key is required for the demo.

```sh
git clone https://github.com/faizan-create0/sahi-daam.git
cd sahi-daam
npm ci
npm run build
npm start
```

Open [http://127.0.0.1:4173](http://127.0.0.1:4173). On Windows, you can also double-click `Start Sahi Daam.cmd` after installing Node.js. Run `npm run build` again after pulling changes.

### Development and verification

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start Vite with the local API, usually at [localhost:5173](http://localhost:5173) |
| `npm run typecheck` | Check TypeScript across the app, API and tests |
| `npm test` | Run the Vitest suite, including mock AI providers |
| `npm run test:e2e` | Test the production build in installed Google Chrome at desktop and mobile sizes. Run the build first. |
| `npm run import:rates -- data/lahore-rates.csv` | Validate the price snapshot without replacing it |
| `npm run build:vercel` | Produce a Vercel deployment bundle with the API |

For additional browser coverage, run `npx playwright install firefox webkit` and set `ALL_BROWSERS=1` before the browser tests. See the [test notes](docs/EVIDENCE.md) for the original hackathon results.

## Prices and privacy

- **Dated references.** The bundled Lahore notices cover fruit and vegetables on 23 December 2026 and essential items on 3 August 2026. Check the issue date before relying on a rate. The app can look for a newer notice, but updating the snapshot requires [reviewing and importing the data](docs/IMPORTING.md).
- **Local records.** Saved quotes, budgets, receipts and draft reports live in the current browser. Clearing site data removes them. Shops come from OpenStreetMap. Price comparisons use quotes you enter. The app can prepare a report for you to review and submit yourself.
- **Offline use.** On localhost or HTTPS, open **Settings → Download now** while connected. In the same browser, you can then check prices, scan labels and save purchases offline. Online maps, directions, notice checks and remote AI need a connection.
- **Scanners.** TinyCLIP suggests produce, Tesseract reads printed labels and ZXing reads barcodes. Check the result before adding it to the basket. A photo cannot establish food safety.

### Optional AI

Copy [`.env.example`](.env.example) to `.env` and configure `AI_PROVIDER` and `AI_API_KEY` on the server. Gemini and Anthropic have model defaults. For other providers, set `AI_TEXT_MODEL` and a suitable `AI_VISION_MODEL`. Custom compatible endpoints also need `AI_BASE_URL`. Restart the server after changes. Keep credentials out of client code and Git.

The app asks for consent before sharing inputs with a configured provider. The optional `npm run test:ai` command sends test inputs to that provider and may incur charges.

## Project structure

| Path | Contents |
| --- | --- |
| [src/core](src/core) | Price arithmetic, units, budgets, ranking and language handling |
| [src/features](src/features) and [src/i18n](src/i18n) | React screens and English and Urdu interface text |
| [src/ai](src/ai) and [public](public) | Browser inference, OCR, barcode assets and the offline service worker |
| [server](server) | Node.js file server, notice checks and optional AI routes |
| [data](data) and [src/data](src/data) | Importable price lists, local snapshots and sample records |
| [tests](tests) and [e2e](e2e) | Unit, API, accessibility and browser scenarios |

The repository includes the processed assets needed to run the site. Optional asset-generation scripts use original media and model files under `assets-src/`, which are kept separately.

## Hosting

Run `npm ci && npm run build` followed by `npm start` on a Node host. Set `HOST=0.0.0.0` if required by the host and use the port it supplies. Serve the app at the domain root over HTTPS for camera, location and offline features on phones. Static hosting alone omits the Node API. Static hosts must route `/prices`, `/shops`, `/basket` and `/receipts` to `app.html`.

## License and credits

The original application code is available under the [MIT License](LICENSE). Third-party software, model weights, fonts, photographs, map data and official notices retain their respective terms. See [sources and credits](public/credits.txt) and [bundled license notices](public/licenses).
