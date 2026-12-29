# Goods

[← All devices](../devices.md)

- [Goods source](#goods-source)
- [Goods exit](#goods-exit)

## Goods source

<img src="../img/source.webp" width="420" alt="Goods source">

Supplies cartons, totes with parts, empty trays or pallets.

### What you can do

- Supply goods at intervals or on an edge from the PLC.
- Set size, weight, random variation, skew and an item limit.
- Put cartons and totes on system trays.
- Fill totes with up to three kinds of parts with barcodes, or mix in empty totes.
- Set the patterns of barcodes, supplier codes and article numbers.
- Supply goods without a label (default) or with one.
- Add randomly damaged labels: smudged, creased, torn or missing.
- Show it as a machine or as a transparent green block.

**Simulate fault:** No goods are supplied.

### Signals

**Outputs: PLC → device**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `Q_FEED_SRC1000` | 0.0 | BOOL | Supplies one item. Rising edge. Only with *Feeding*: edge from the PLC |

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_CNT_SRC1000` | 1 | BYTE | Items supplied. +1 after every item, returns to 0 after 255 |

### Details

**Trays and totes.** Trays are optional: *Base* is *None* by default, and goods ride directly on the conveyor. A system tray measures 600 × 400 × 50 mm. A carton up to 568 × 368 mm sits in it, and a larger load rests on its edge. An empty tote always weighs 2.2 kg; the scale shows tote, parts and tray together. *Weight from* and *Weight to* apply only to cartons and pallets. Click a tote in the hall to add or remove parts, or change their codes.

| What to read | With what |
|---|---|
| code of a carton or tote | scanner, data *barcode* |
| tray code | scanner from the side, data *tray code* |
| barcodes of the parts | scanner from the top, data *codes of the parts in the tote* |

<details>
<summary><b>All settings (42)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Transport height | 0.8 m | 0–6 m |
| Feeding | automatic | automatic; edge from the PLC |
| Time interval | 4 s | 0.2–600 s |
| Interval randomness | 0 % | 0–90 % |
| Item limit (0 = none) | 0 | 0–10000 |
| Random skew | 0 ° | 0–45 ° |
| Appearance | transparent block | transparent block; machine |
| Type | Carton | Carton; Tote / KLT container; Pallet with load; Empty tray |
| Base | None | None; System tray 600 × 400 mm |
| Goods label | None | None; with a barcode |
| Tray label | None | None; with a barcode |
| Material | standard | standard; steel, seen by an inductive sensor |
| Pallet load | complete, wrapped in film | complete, wrapped in film; cartons, no film; empty pallet |
| Totes | with contents | with contents; empty; some empty, at random |
| Tote contents: Share of empty totes | 30 % | 0–100 % |
| Tote contents: Part 1 | Ball bearing 6205 | none; Ball bearing 6205; Contactor 9 A; Digital input module; Photo eye; Power supply 24 V, 5 A; M8×40 screws, 100 pcs; Filter cartridge; Drive belt; Gear motor 0.12 kW; Other part (name and weight below) |
| Tote contents: Part 1: quantity | 4 | 1–20 |
| Tote contents: Part 2 | Contactor 9 A | none; Ball bearing 6205; Contactor 9 A; Digital input module; Photo eye; Power supply 24 V, 5 A; M8×40 screws, 100 pcs; Filter cartridge; Drive belt; Gear motor 0.12 kW; Other part (name and weight below) |
| Tote contents: Part 2: quantity | 2 | 1–20 |
| Tote contents: Part 3 | none | none; Ball bearing 6205; Contactor 9 A; Digital input module; Photo eye; Power supply 24 V, 5 A; M8×40 screws, 100 pcs; Filter cartridge; Drive belt; Gear motor 0.12 kW; Other part (name and weight below) |
| Tote contents: Part 3: quantity | 1 | 1–20 |
| Tote contents: Other part: name | Spare part | text |
| Tote contents: Other part: unit weight | 0.5 kg | 0.001–50 kg |
| Tote contents: Part marking | RFID tag | RFID tag; barcode; barcode and RFID tag; no marking |
| Tote contents: Part code pattern | CZ{n:6} | {n:6} counter, {r:4} random digits, {sku} part symbol |
| Tray weight | 1.5 kg | 0.2–10 kg |
| Tray code pattern | TACA{n:4} | text |
| Length | 0.4 m | 0.1–1.4 m |
| Width | 0.3 m | 0.1–1.2 m |
| Height | 0.25 m | 0.05–2 m |
| Random size variation | 0 % | 0–40 % |
| Weight from | 2 kg | 0.05–1500 kg |
| Weight to | 12 kg | 0.05–1500 kg |
| Colour | #c69c6d | any colour |
| Label: Label type | small: unit number only | small: unit number only; logistic: unit number, supplier and article |
| Label: Label quality | always perfect | always perfect; random, some damaged |
| Label: Share of damaged labels | 10 % | 0–100 % |
| Label: Unit number pattern | 590{n:7} | {n:7} counter, {r:4} random digits, {sup}, {sku}, {sscc} SSCC number |
| Label: Supplier codes | DST-1001; DST-2044; DST-3170 | Separate with semicolons |
| Label: Articles (SKU) | SKU-100; SKU-200; SKU-300 | Separate with semicolons |
| Contents | Spare parts | text |
| Label: Label on | all sides and top | all sides and top; left side; right side; top |

</details>

↑ Top · [All devices](../devices.md)

## Goods exit

<img src="../img/sink.webp" width="420" alt="Goods exit">

Removes goods at the end of the line and counts them.

### What you can do

- Set the length, width and height of the zone, also by dragging in the hall.
- Use the counter or the pulse to check that everything arrived.
- Show it as a machine or as a transparent red block. It also works up to 0.5 m below the transport height.

**Simulate fault:** No effect in this version.

### Signals

**Inputs: device → PLC**

| Tag | Place | Type | Meaning |
|---|---|---|---|
| `I_DONE_SINK1000` | 0.0 | BOOL | An item has been received. 200 ms pulse |
| `I_CNT_SINK1000` | 3 | BYTE | Items received. +1 after every item, returns to 0 after 255 |

<details>
<summary><b>All settings (5)</b></summary>

| Setting | Default | Range or choices |
|---|---|---|
| Zone length | 0.4 m | 0.1–5 m |
| Width | 0.6 m | 0.2–5 m |
| Transport height | 0.8 m | 0–6 m |
| Zone height | 1 m | 0.1–3 m |
| Appearance | transparent block | transparent block; machine |

</details>

↑ Top · [All devices](../devices.md)
