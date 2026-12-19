# Box Scanner

## Box Code Format

```text
RM<Room>-R<Rack>-L<Level>-S<Section>
```

- **RM** = Room (e.g. `RM01`)
- **R** = Rack (e.g. `R02`)
- **L** = Level on the rack, bottom = `01` (e.g. `L03`)
- **S** = Section on the rack (e.g. `S04`)

Single digits are zero-padded automatically (`1` → `01`).

### Examples
- `RM01-R02-L03-S04` — Room 01, Rack 02, Level 03, Section 04
- `RM02-R03-L01-S05` — Room 02, Rack 03, Level 01, Section 05

## NFC / QR Format

```text
BOX RM01-R02-L03-S04
DR-PVC-16-BLK,150
MT-HDPE-20-BLU,6x25
```

Line 1 is `BOX <CODE>`. Each line after that is `<SKU>,<QTY>` (e.g. `6x25` = `150`).

## Files
- `index.html` — Main app
- `index.original.html` — Original version (reference)
- `products.csv` — Sample product list
- `box_scanner_tutorial.pptx` / `.html` — User guide slides
