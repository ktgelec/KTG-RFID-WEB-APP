# Box Scanner — Warehouse NFC Inventory & Reconciliation

A browser-based warehouse stocktake and NFC (NTAG216) box-tagging app for KTG Electronics. It reads and writes plain-text NFC stickers / QR codes on storage boxes and reconciles counted quantities against the master Excel inventory (`products.csv`).

---

## Repository Structure

```text
KTG-RFID-WEB-APP/
├── index.html                  # Main standalone web app (Web NFC, QR scanner, Sim Lab, reconciliation, CSV export)
├── index.original.html         # Original reference version of the app
├── products.csv                # Master product catalogue (419 SKUs: 153 Drum Tubes + 266 Meter Tubes)
├── boxes/                      # Ready-to-copy NFC tag payload files (one .txt file per box)
│   ├── BOX-01.txt
│   ├── BOX-02-D04.txt
│   ├── ...
│   └── BOX-13.txt
├── box_scanner_tutorial.html   # Interactive user guide slides (HTML)
├── box_scanner_tutorial.pptx   # User guide slides (PowerPoint)
└── README.md                   # This file
```

---

## How the System Works

### 1. Master Product Catalogue (`products.csv`)
The web app uses `products.csv` as the source of truth for SKU metadata and expected stock (`Master Qty`).

Columns:
```text
Unique ID,Type,Material,Size,Colour,Length,Unit,Master Qty
```

- **Drum Tubes** (`DT-...`): `Unit` = `rolls`, `Master Qty` = total rolls in stock + display.
- **Meter Tubes** (`MT-...`): `Unit` = `tubes`, `Master Qty` = total tubes (pieces) in stock + display.

Load `products.csv` once in the app's **Product Catalogue** drop zone (it is saved in `localStorage` in your browser).

---

### 2. NFC / QR Tag Format
Each box has an **NTAG216** NFC sticker (850-byte limit) storing plain text:

```text
BOX <CODE>
<SKU>,<QTY>
<SKU>,<QTY>
```

- **Line 1** must start with `BOX ` followed by the box code (e.g., `BOX BOX-01` or `BOX RM01-R02-L03-S04`).
- **Each line after that** is `<Unique ID>,<Quantity>`.
  - `<QTY>` can be a plain number (e.g., `125`) or a bag expression (e.g., `5x25`, which the app evaluates to `125`).
- All payloads in `boxes/` are plain UTF-8 text and fit well under the 850-byte NTAG216 limit (126 B – 472 B).

Example (`boxes/BOX-01.txt`):
```text
BOX BOX-01
MT-804K00021370030-1.2m,125
MT-804K00021600030-1.2m,125
MT-804K00021300030-1.2m,125
MT-804K00021000030-1.2m,125
MT-804K00021900030-1.2m,125
```

---

### 3. Box Code Format
The app supports both structured rack-location codes and custom box labels:

- **Standard rack location:** `RM<Room>-R<Rack>-L<Level>-S<Section>`
  - **RM** = Room (e.g. `RM01`)
  - **R** = Rack (e.g. `R02`)
  - **L** = Level on the rack, bottom = `01` (e.g. `L03`)
  - **S** = Section on the rack (e.g. `S04`)
  - Single digits are zero-padded automatically (`1` → `01`).
  - Example: `RM01-R02-L03-S04` — Room 01, Rack 02, Level 03, Section 04.
- **Custom box codes:** e.g. `BOX-01`, `BOX-02-D04`, `BOX-03-B7`. These work identically in the scanner and are flagged with a `Non-standard` badge until assigned a rack location.

---

### 4. Writing Pre-Built Box Files (`boxes/`) to NFC Tags
1. Open the matching `.txt` file in `boxes/` (e.g. `boxes/BOX-01.txt`).
2. Copy its exact text content and write it as an NDEF Text record onto the box's NTAG216 sticker (using an NFC writer app or the **Tap NFC / RFID to write** button inside `index.html`).
3. Once written, tapping the sticker in `index.html` immediately loads the box and all its items.

---

### 5. Scanning, Editing & Reconciliation Workflow (`index.html`)
1. **Load Catalogue:** Open `index.html` (Chrome on Android for real Web NFC, or any browser using the built-in **NFC & CSV Simulator** tray) and drop in `products.csv`.
2. **Scan Boxes:** Press **Start scanning** and tap each box's NFC sticker (or use **Scan QR** to look up a box by QR code and write/update its sticker).
3. **Edit Quantities:** Expand any scanned box to add SKUs, adjust quantities, or write updated contents back to the NFC tag.
4. **Reconcile:** The app sums every SKU across all scanned boxes and compares **Counted** vs **Excel (`Master Qty`)**, highlighting any **Difference**.
5. **Export:** Export the full reconciliation summary or per-box item breakdown as CSV.
