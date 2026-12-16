# Mythikcal food data

Product databases used by the Mythikcal calorie tracker for **offline barcode scanning**: the app looks
barcodes up on the phone, so scans work without signal. Only a barcode these files have no nutrition
values for is checked online with Open Food Facts.

**Contains data from [Open Food Facts](https://openfoodfacts.org), available under the
[Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/).** These files are
derivative databases and are themselves made available under the ODbL 1.0. Individual contents are
under the [Database Contents License (DbCL) 1.0](https://opendatacommons.org/licenses/dbcl/1-0/).
Open Food Facts does not endorse this project.

## Files (see Releases)

| File | Products | What's in it |
|---|---|---|
| `barcodes-core-2026-12-12-v3.db` | 393,281 | Built into the app: every product sold in Eastern Europe and the Balkans, Lidl and Profi own brands from every country, and European products scanned at least 3 times on Open Food Facts |
| `barcodes-europe-2026-12-12-v3.db` | 2,160,711 | Optional download in the app: products sold in Europe |
| `barcodes-north-america-2026-12-12-v3.db` | 845,573 | Optional download in the app: products sold in US & Canada |
| `barcodes-latin-america-2026-12-12-v3.db` | 108,069 | Optional download in the app: products sold in Latin America & Caribbean |
| `barcodes-asia-2026-12-12-v3.db` | 141,660 | Optional download in the app: products sold in Asia |
| `barcodes-africa-middle-east-2026-12-12-v3.db` | 96,420 | Optional download in the app: products sold in Africa & Middle East |
| `barcodes-oceania-2026-12-12-v3.db` | 116,279 | Optional download in the app: products sold in Australia & Pacific |
| `barcodes-world-2026-12-12-v3.db` | 3,233,023 | Optional download in the app: every product on Open Food Facts |

Every product has a name, energy, protein, carbohydrate and fat that pass the checks below. Products
without usable values are left out. A product sold in several regions is in each of their files; which
country is in which file is in `regions.mjs`. Older releases have an earlier layout.

All are SQLite 3 files with the same layout: table `p` (one row per barcode), view `products`
(normal units, per 100 g or per 100 ml), FTS5 index `p_fts` on name and brand, table `incomplete`
(empty since `-v3`), and table `meta` (source
export date, licence, scope, units). `gtin` is the barcode as a number with leading zeros
removed. Open Food Facts' text form is that number padded to 13 digits, keeping only the last 8 when it
starts with 00000.

## How they were made

From the Open Food Facts nightly CSV export (`en.openfoodfacts.org.products.csv.gz`):

- products were selected as described above;
- rows with no usable name were removed; so were rows with missing or impossible values;
  energy was checked against protein, carbohydrate and fat;
- kcal was taken from kJ where that fitted the macros better;
- values were rounded (0.1 g; salt 0.01 g; whole kcal), and text was shortened.

No images are included. The build scripts are attached to each release (`build-barcodes.mjs`,
`gtin.mjs`, `regions.mjs`). The export date is in each file's `meta` table.
