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

| File | With nutrition values | Known by name only | What's in it |
|---|---|---|---|
| `barcodes-core-2026-12-12-v2.db` | 307,309 | 67,344 | Built into the app: every product sold in Romania or Moldova, Lidl and Profi own brands from every country, and European products scanned at least 3 times on Open Food Facts |
| `barcodes-world-2026-12-12-v2.db` | 3,233,023 | 1,235,057 | Optional download in the app: every product on Open Food Facts |

"With nutrition values" means a name, energy, protein, carbohydrate and fat that pass the checks below.
"Known by name only" are products Open Food Facts has without usable values yet; the app recognises them
and asks for the nutrition label once. Older releases (without `-v2`) have the first layout, without
the `incomplete` table.

Both are SQLite 3 files with the same layout: table `p` (one row per barcode), view `products`
(normal units, per 100 g or per 100 ml), FTS5 index `p_fts` on name and brand, table `incomplete`
(barcode, name, brand and pack size of products without usable values), and table `meta` (source
export date, licence, scope, units). `gtin` is the barcode as a number with leading zeros
removed. Open Food Facts' text form is that number padded to 13 digits, keeping only the last 8 when it
starts with 00000.

## How they were made

From the Open Food Facts nightly CSV export (`en.openfoodfacts.org.products.csv.gz`):

- products were selected as described above;
- rows with no usable name were removed; rows with missing or impossible values went to `incomplete`
  without their values, and energy was checked against protein, carbohydrate and fat;
- kcal was taken from kJ where that fitted the macros better;
- values were rounded (0.1 g; salt 0.01 g; whole kcal), and text was shortened.

No images are included. The build scripts are attached to each release (`build-barcodes.mjs`,
`gtin.mjs`). The export date is in each file's `meta` table.
