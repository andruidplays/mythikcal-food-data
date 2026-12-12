# Mythikcal food data

Product databases used by the Mythikcal calorie tracker for **offline barcode scanning**: the app looks
barcodes up on the phone, so scans work without signal. Only a barcode that isn't in these files is
checked online with Open Food Facts.

**Contains data from [Open Food Facts](https://openfoodfacts.org), available under the
[Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/).** These files are
derivative databases and are themselves made available under the ODbL 1.0. Individual contents are
under the [Database Contents License (DbCL) 1.0](https://opendatacommons.org/licenses/dbcl/1-0/).
Open Food Facts does not endorse this project.

## Files (see Releases)

| File | Products | What's in it |
|---|---|---|
| `barcodes-core-<date>.db` | 307,295 | Built into the app: every product sold in Romania or Moldova with nutrition values, Lidl products from every country, and European products scanned at least 3 times on Open Food Facts |
| `barcodes-world-<date>.db` | 3,233,023 | Optional download in the app: every product on Open Food Facts with a name, energy, protein, carbohydrate and fat |

Both are SQLite 3 files with the same layout: table `p` (one row per barcode), view `products`
(normal units, per 100 g or per 100 ml), FTS5 index `p_fts` on name and brand, and table `meta`
(source export date, licence, scope, units). `gtin` is the barcode as a number with leading zeros
removed. Open Food Facts' text form is that number padded to 13 digits, keeping only the last 8 when it
starts with 00000.

## How they were made

From the Open Food Facts nightly CSV export (`en.openfoodfacts.org.products.csv.gz`):

- products were selected as described above;
- rows with no name or with missing or impossible values were removed, and energy was checked against
  protein, carbohydrate and fat;
- kcal was taken from kJ where that fitted the macros better;
- values were rounded (0.1 g; salt 0.01 g; whole kcal), and text was shortened.

No images are included. The build scripts are attached to each release (`build-barcodes.mjs`,
`gtin.mjs`). The export date is in each file's `meta` table.
