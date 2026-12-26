# Gluten Clues product data

This is the product file made from [Open Food Facts](https://world.openfoodfacts.org) that the Gluten Clues app uses. It is free to download, use and share under the license below.

**Download:** [off.db.gzip](https://github.com/kateamllc/gluten-clues-data/releases/latest/download/off.db.gzip) (about 50 MB). Older versions are under [Releases](https://github.com/kateamllc/gluten-clues-data/releases). The newest version is the file in app versions 1.0.0 (23) and (24).

## Credit and license

Contains information from [Open Food Facts](https://world.openfoodfacts.org), which is made available under the [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

This database is a modified version of Open Food Facts and is available under the same license. The full text is in [LICENSE](LICENSE). Any rights in individual contents of the database are licensed under the [Database Contents License 1.0](https://opendatacommons.org/licenses/dbcl/1-0/).

If you share this data or a changed version of it, keep the credit to Open Food Facts and the same license.

Open Food Facts did not make or approve this file or the app.

## What we changed

- Only products sold in the United States, with a valid barcode, are kept.
- Each product has our own answer about gluten and a short reason, both worked out by a program.
- A few records that we know are incomplete, such as pretzels that list only their seasoning, are moved by hand to "check the label". This only happens where the program found no gluten ingredients or did not have enough information.
- Product names include the brand and are shortened to 70 characters.
- Ingredient lists are cut at 1,500 characters. Lists that could not be read are left empty.
- Email addresses typed into a product name are removed.

## Format

The file is a gzipped SQLite database.

| Table | Columns |
|---|---|
| `p` | `code` barcode as a number, without leading zeros<br>`v` answer, see below<br>`d` day the record last changed, in days since January 1, 2000<br>`name` product name<br>`w` reason, an `id` in `why`<br>`ing` ingredient list, packed with zlib |
| `why` | `id`, `text` |
| `dict` | `id`, `bytes` the zlib dictionary needed to unpack `ing` |
| `meta` | `k`, `v` source, license and build date |

| `v` | Answer |
|---|---|
| 1 | Labeled gluten-free |
| 2 | Contains gluten |
| 3 | Check the label |
| 4 | No gluten ingredients found |
| 5 | Not enough information |

To read it with Python:

```python
import gzip, sqlite3, zlib

with gzip.open("off.db.gzip") as f, open("off.db", "wb") as out:
    out.write(f.read())

db = sqlite3.connect("off.db")
words = db.execute("SELECT bytes FROM dict").fetchone()[0]
for code, answer, name, reason, ing in db.execute(
    "SELECT p.code, p.v, p.name, why.text, p.ing FROM p JOIN why ON why.id = p.w LIMIT 5"
):
    ingredients = zlib.decompressobj(zdict=words).decompress(ing).decode() if ing else ""
    print(code, answer, name, reason, ingredients, sep=" | ")
```

## Please note

The answers are a guide and can be wrong, old or missing a warning. They are not medical advice. Always check the package.
