# Box Scanner

Warehouse NFC inventory & reconciliation web app (`index.html`) with built-in Camera QR Code lookup, Excel CSV reconciliation/export, and an offline Virtual NFC Simulator.

---

## Standardized Box Location Code Format

Every box code follows a standardized format showing **Room → Rack → Level → Section**:

```text
RM<Room>-R<Rack>-L<Level>-S<Section>
```

| Part | Prefix | Meaning | Format Rule | Examples |
| :--- | :---: | :--- | :--- | :--- |
| **Room** | `RM` | Which room or zone | 2-digit number (or letter/code) | `RM01`, `RM02`, `RMA` |
| **Rack** | `R` | Which rack / shelving unit | 2-digit number (zero-padded) | `R01`, `R02`, `R12` |
| **Level** | `L` | Which shelf level (bottom = `01`) | 2-digit number (zero-padded) | `L01`, `L02`, `L03` |
| **Section** | `S` | Which bay/section along the rack | 2-digit number (zero-padded) | `S01`, `S04`, `S05` |

### Examples
- **`RM01-R02-L03-S04`** → Room `01` · Rack `02` · Level `03` · Section `04`
- **`RM01-R01-L01-S01`** → Room `01` · Rack `01` · Level `01` · Section `01`
- **`RM02-R03-L01-S05`** → Room `02` · Rack `03` · Level `01` · Section `05`

### Notes
- **Auto-padding:** Single-digit numbers are zero-padded automatically inside the app (`1` → `01`), so codes sort cleanly in Excel (`R02` before `R10`).
- **CSV export:** The box-by-box CSV export automatically splits each standardized code into separate **`Room`**, **`Rack`**, **`Level`**, and **`Section`** columns.
- **Legacy codes:** Older codes that do not follow `RMxx-Rxx-Lxx-Sxx` still load, and show an amber **`Non-standard`** badge so staff know which stickers should be updated.
- **Compact size:** Each code is only 16 characters (16 bytes), leaving plenty of space on an **NTAG216** sticker (850-byte limit).

---

## NFC Sticker & QR Code Format

```text
BOX RM01-R02-L03-S04
DR-PVC-16-BLK,150
MT-HDPE-20-BLU,6x25
```

- **Line 1:** `BOX <LOCATION_CODE>`
- **Following lines:** `<UNIQUE_ID>,<QTY>` (supports plain numbers like `150` or multiplication like `6x25` → `150`).
- **QR codes** can also contain just the box code (`RM01-R02-L03-S04`), JSON (`{"box":"RM01-R02-L03-S04"}`), or a URL (`?box=RM01-R02-L03-S04`).

---

## Repository Files

- `index.html` — Redesigned Box Scanner app (Light/Dark theme, Sim Lab, Camera QR scanner, standardized location builder, reconciliation & CSV export)
- `index.original.html` — Original Box Scanner HTML file kept for reference
- `products.csv` — Sample 8-item product catalogue (`Unique ID, Type, Material, Size, Colour, Length, Unit, Master Qty`)
- `box_scanner_tutorial.pptx` — 9-slide PowerPoint tutorial with annotated callout boxes
- `box_scanner_tutorial.html` — Interactive web slideshow version of the tutorial
