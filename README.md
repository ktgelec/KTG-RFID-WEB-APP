# Box Scanner — Warehouse NFC Inventory & Reconciliation

A browser-based warehouse stocktake and NFC (NTAG216) box-tagging app for KTG Electronics. It reads and writes plain-text NFC stickers / QR codes on storage boxes and reconciles counted quantities against the master Excel inventory (`products.csv`).

---

## Repository Structure

```text
KTG-RFID-WEB-APP/
├── index.html                  # Previous version of the app (main address, unchanged)
├── new.html                    # Redesigned app: Count, Check, Finish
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

The app loads `products.csv` from the website by itself and picks up new versions each time it opens. To use another list, choose a CSV or Excel file under **Finish → Change product list**; the app keeps that file until you change it.

---

### 2. NFC / QR Tag Format
Each box has an **NTAG216** NFC sticker (850-byte limit) storing plain text:

```text
BOX <CODE>
<SKU>,<QTY>
<SKU>,<QTY>
```

- **Line 1** must start with `BOX ` followed by the box code (e.g., `BOX BOX-01` or `BOX RM01-S02-L03-B1`).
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

- **Standard location:** `RM<Room>-S<Shelf>-L<Level>[-B<Box>]`
  - **RM** = Room (e.g. `RM01`)
  - **S** = Shelf (e.g. `S02`), or `S00` if the box is not on a shelf
  - **L** = Level on the shelf, bottom = `01` (e.g. `L03`), or `L00` if there is no level
  - **B** = Box on that level, optional (e.g. `B1`)
  - Single-digit rooms, shelves and levels are zero-padded automatically (`1` → `01`).
  - Example: `RM01-S02-L03-B1` — Room 01, Shelf 02, Level 03, Box B1.
- **Custom box names:** e.g. `BOX-01`, `BOX-02-D04`, `BOX-03-B7`. These work the same way everywhere in the app.

---

### 4. Writing Pre-Built Box Files (`boxes/`) to NFC Tags
1. Open the matching `.txt` file in `boxes/` (e.g. `boxes/BOX-01.txt`).
2. Copy its exact text content and write it as an NDEF Text record onto the box's NTAG216 sticker (using an NFC writer app or the **Save to sticker** button inside `new.html`).
3. Once written, tapping the sticker in `index.html` immediately loads the box and all its items.

---

### 5. Scanning, Editing & Reconciliation Workflow (`new.html`)
There are two versions, and both work:

- **Previous version:** `https://ktgelec.github.io/KTG-RFID-WEB-APP/`
- **Redesigned version:** `https://ktgelec.github.io/KTG-RFID-WEB-APP/new.html`

On the same phone they share the same saved count and product list, so use one at a time. The steps below describe the redesigned version.

It has three steps, shown as tabs at the bottom.

1. **Count:** Open the app in Chrome on Android, press **Start scanning**, and hold the phone against each box sticker. You can also **Scan QR code** or **Add by hand**. The newest box opens so you can check its numbers; quantities accept `125` or `5x25`. After a change, press **Save to sticker** so the sticker matches.
2. **Check:** Compares what you counted with the expected quantity (`Master Qty`) for every item: *Still to find*, *Extra*, *Matches* or *Needs a look*. Numbers settle once every box is in.
3. **Finish:** Send the count, or save the item totals and the box list as CSV files.

To start over, press **Clear all boxes** under the box list or on the **Finish** tab. It asks first, and you can undo it straight away.

**Colours:** blue = do this next, green = done or matches, amber = please check, red = failed or removes something.

**Practice:** Choose **Menu → Practice without stickers** to try everything in any browser. Practice boxes are never saved and never mix with the real count.
