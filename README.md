# KiCad Footprint Library

Schematic symbols, PCB footprints and 3D models for **KiCad 10**, built by hand from manufacturer datasheets and checked against **IPC-7351** and the **KiCad Library Convention (KLC)**.

Maintained by **Del Besabella**, Licensed Electronics Engineer.

---

## Why this library exists

A wrong footprint can scrap a whole production run of boards. This library is my practice in building parts the way a PCB librarian should: from the manufacturer's own package drawing, with every dimension traceable and every part verified before use.

---

## Repository structure

```
kicad-footprint-library/
|-- footprints/
|   `-- DB_Footprints.pretty/      # Footprint library (one .kicad_mod per footprint)
|-- symbols/
|   `-- DB_Symbols.kicad_sym       # Schematic symbol library
|-- fp-lib-table                   # Registers DB_Footprints as a project library
|-- sym-lib-table                  # Registers DB_Symbols as a project library
|-- kicad-footprint-library.kicad_pro / .kicad_sch / .kicad_pcb   # KiCad project
|-- 3dmodels/                      # (planned) Custom STEP models built from datasheet dimensions
`-- docs/                          # (planned) Datasheet references and verification notes
```

All library paths use `${KIPRJMOD}` (the project folder) and 3D models use `${KICAD10_3DMODEL_DIR}`, so the project opens on any machine without editing paths.

### Using this library
1. Clone the repository and open `kicad-footprint-library.kicad_pro` in KiCad 10.
2. `DB_Symbols` and `DB_Footprints` load automatically as project libraries.

---

## Naming convention

Each footprint gets two names:

| Name type | Format | Example |
|---|---|---|
| Library name (KLC style) | `Package_Variant` | `SOT-23` |
| IPC-7351 name | `<Family><Pitch>P<Span>X<Height>-<Pins><Density>` | `SOT95P240X111-3N` |

- **Pitch, span, height** are in hundredths of a millimetre (0.95 mm = `95`)
- **Span** is the nominal lead tip-to-tip dimension from the datasheet
- **Height** is the maximum package height
- **Density level:** `N` = Nominal (default), `M` = Most, `L` = Least

The IPC-7351 name is recorded in each footprint's description field.

---

## Layer conventions

| Layer | Contents |
|---|---|
| F.Cu / F.Paste / F.Mask | SMD pads |
| F.Fab | Package body outline at nominal size, pin-1 chamfer, `${REFERENCE}` |
| F.SilkS | Body outline outside the pads, plus a pin-1 marker. Never overlaps a pad. |
| F.Courtyard | 0.25 mm clearance around pads and body |

- **Origin:** centre of the package
- **Orientation:** pin 1 at top-left (KLC / IPC-7351 zero orientation)

---

## Verification checklist

Each part is checked against these before it is marked "Verified":

1. Pad size and position match the datasheet's recommended land pattern, or the IPC-7351 calculation if none is given
2. Pinout matches the datasheet pin style (symbol pin numbers = footprint pad numbers)
3. Body outline on F.Fab matches the nominal package dimensions
4. Courtyard clears all pads and the body by 0.25 mm
5. Silkscreen does not overlap any pad or exposed copper
6. 3D model is aligned with the pads in the 3D viewer
7. Footprint Checker in KiCad reports no errors
8. Compared with KiCad's built-in equivalent; any difference is explained below

---

## Parts

| Part | Manufacturer | Package | Footprint | IPC-7351 name | Datasheet | Status |
|---|---|---|---|---|---|---|
| BSS138 (N-ch MOSFET) | onsemi | SOT-23-3, Case 318 | `DB_Footprints:SOT-23` | `SOT95P240X111-3N` | [BSS138/D Rev. 7](https://www.onsemi.com/pdf/datasheet/bss138-d.pdf) | Verified |
| LM358 (dual op-amp) | Texas Instruments | SOIC-8, TI D0008A (JEDEC MS-012 AA) | `DB_Footprints:SOIC-8_3.9x4.9mm_P1.27mm` | `SOIC127P600X175-8N` | [SLOS068AB](https://www.ti.com/lit/ds/symlink/lm358.pdf) | Verified |

### BSS138: SOT-23 (onsemi Case 318, Issue AU)

**Pinout (Style 21):** 1 = Gate, 2 = Source, 3 = Drain

**Package (nominal):** body 2.90 x 1.30 mm, lead span 2.40 mm, max height 1.11 mm

**Land pattern:** onsemi recommended mounting footprint

| Pad | X (mm) | Y (mm) | Size (mm) |
|---|---|---|---|
| 1 (G) | -0.975 | -0.95 | 0.95 x 0.56 |
| 2 (S) | -0.975 | +0.95 | 0.95 x 0.56 |
| 3 (D) | +0.975 | 0 | 0.95 x 0.56 |

**Layers:** F.Fab body 1.30 x 2.90 mm with pin-1 chamfer (0.1 mm line); F.Courtyard +/-1.70 mm (0.05 mm line); F.SilkS outside the body with the top line extended over pad 1 as the pin-1 marker (0.12 mm line)

**3D model:** `${KICAD10_3DMODEL_DIR}/Package_TO_SOT_SMD.3dshapes/SOT-23.step` (legs and pin-1 dot checked against pads in the 3D viewer)

**Footprint Checker:** 0 errors, 0 warnings

**Comparison with KiCad built-in `Package_TO_SOT_SMD:SOT-23`:**

| | This footprint (onsemi) | KiCad built-in (JEDEC TO-236) |
|---|---|---|
| Pad 1 position | (-0.975, -0.95) | (-0.9375, -0.95) |
| Pad size | 0.95 x 0.56 mm | 1.475 x 0.60 mm |
| Pad shape | Rectangle | Rounded rectangle, 25% |
| Outer pad edge to edge | 2.90 mm | 3.35 mm |
| Inner pad edge (from centre) | 0.50 mm | 0.20 mm |
| Courtyard | Rectangle | Stepped, follows pads and body |
| Pin-1 silk marker | Extended top line | Triangle |

Why they differ: KiCad's footprint is generated by script from the generic JEDEC TO-236 outline using IPC-7351 fillet calculations, which add toe and heel copper to cover the full lead tolerance range of any manufacturer's part. onsemi's recommended pattern is tuned to their own Case 318 package, so its pads are shorter and more compact. Both are valid for reflow; the onsemi pattern saves board space, while the KiCad pattern gives larger fillets and is more tolerant of hand soldering and multi-source parts.

### LM358: SOIC-8 (TI package D0008A)

**Pinout (TI, top view):** 1 = OUT1, 2 = IN1-, 3 = IN1+, 4 = V-, 5 = IN2+, 6 = IN2-, 7 = OUT2, 8 = V+. Pads are numbered counter-clockwise: 1 to 4 down the left side, 5 to 8 up the right side.

**Package (nominal):** body 3.90 x 4.90 mm, lead span 6.00 mm, max height 1.75 mm, pitch 1.27 mm

**Source note:** TI's controlling dimensions are in inches; the millimetre values in brackets are rounded conversions (row spacing .213 in = 5.41 mm, printed as 5.4). The rounded mm values were used. TI draws pin 1 at the top-left, so no rotation was needed.

**Land pattern:** TI example board layout (datasheet page 55): pads 1.55 x 0.60 mm, rounded rectangle R0.05, rows 5.4 mm apart (centre to centre), non-solder-mask-defined, paste 1:1 with pads (page 56).

| Pad | Pin | X (mm) | Y (mm) |
|---|---|---|---|
| 1 | OUT1 | -2.7 | -1.905 |
| 2 | IN1- | -2.7 | -0.635 |
| 3 | IN1+ | -2.7 | +0.635 |
| 4 | V- | -2.7 | +1.905 |
| 5 | IN2+ | +2.7 | +1.905 |
| 6 | IN2- | +2.7 | +0.635 |
| 7 | OUT2 | +2.7 | -0.635 |
| 8 | V+ | +2.7 | -1.905 |

**Layers:**
- F.Fab: body 3.90 x 4.90 mm (X +/-1.95, Y +/-2.45), 0.1 mm line, pin-1 chamfer 0.975 mm (25% of the 3.9 mm side)
- F.Courtyard: +/-3.73 x +/-2.70 mm, 0.05 mm line. X is set by the pads (outer edge 3.475 + 0.25, rounded up), Y by the body (2.45 + 0.25)
- F.SilkS: top and bottom lines only at Y = +/-2.56 (body edge + 0.11), 0.12 mm line; the top line extends left to X = -3.475 as the pin-1 marker. No side lines, because the body edges run over the pads. Silk-to-pad clearance 0.295 mm
- Text: REF** (F.SilkS) at (0, -3.4); Value (F.Fab) at (0, 3.4); `${REFERENCE}` (F.Fab) at (0, 0)

**3D model:** `${KICAD10_3DMODEL_DIR}/Package_SO.3dshapes/SOIC-8_3.9x4.9mm_P1.27mm.step` (8 legs and pin-1 dot checked against pads)

**Footprint Checker:** 0 errors, 0 warnings

**Comparison with KiCad built-in `Package_SO:SOIC-8_3.9x4.9mm_P1.27mm`:**

| | This footprint (TI) | KiCad built-in (IPC / JEDEC) |
|---|---|---|
| Pad centre X | +/-2.7 | +/-2.475 |
| Pad size | 1.55 x 0.60 mm | 1.95 x 0.60 mm |
| Outer pad edge (toe) | 3.475 | 3.45 |
| Inner pad edge (heel) | 1.925 | 1.50 |
| Pad Y positions / numbering | Same | Same |
| Courtyard | Rectangle | Stepped |
| Pin-1 silk marker | Extended top line | Triangle |

Why they differ: the toe edges almost match; the difference is at the heel. JEDEC MS-012 allows a foot length of 0.41 to 1.27 mm. KiCad's IPC-calculated pads must cover the worst case for any manufacturer (shortest span with the longest foot puts the heel at 2.90 - 1.27 = 1.63 mm from centre), so they reach in to 1.50 mm. TI's pattern only has to fit TI's own leads, so it stops at 1.925 mm.

---

## Symbols

| Symbol | Reference | Footprint | Manufacturer | MPN | Status |
|---|---|---|---|---|---|
| `DB_Symbols:BSS138` | Q | `DB_Footprints:SOT-23` | onsemi | BSS138 | Verified |
| `DB_Symbols:LM358` | U | `DB_Footprints:SOIC-8_3.9x4.9mm_P1.27mm` | Texas Instruments | LM358DR | Verified |

### BSS138 symbol

Started from KiCad's `Transistor_FET:BSS138`, then every pin and field checked against the onsemi datasheet and corrected where needed.

| Pin | Name | Electrical type | Datasheet (Style 21) |
|---|---|---|---|
| 1 | G | Input | Gate |
| 2 | S | Passive | Source |
| 3 | D | Passive | Drain |

**Fields changed from the KiCad original:**
- Footprint: `Package_TO_SOT_SMD:SOT-23` changed to `DB_Footprints:SOT-23` (this library's verified footprint)
- Datasheet: outdated link replaced with the current onsemi BSS138/D Rev. 7 URL
- Added `Manufacturer` = onsemi and `MPN` = BSS138 (hidden fields, used for the BOM and purchasing)
- Keywords extended for searching

**Integration test:** the symbol was placed in a schematic and the PCB updated from it. The linked footprint loaded automatically, and the pad nets confirmed the mapping: pad 1 = Q1-G, pad 2 = Q1-S, pad 3 = Q1-D. The fab-layer `${REFERENCE}` text resolved to Q1 inside the body outline. The test placement was not kept in the project.

### LM358 symbol (multi-unit)

Started from KiCad's `Amplifier_Operational:LM358`, a derived symbol in KiCad's library. It was flattened into a standalone symbol when copied into `DB_Symbols`, then every pin and field was checked against the TI datasheet.

The symbol has three units, which share one reference (U1A, U1B, U1C) and become one SOIC-8 footprint on the PCB:

| Unit | Pin | Name | Electrical type | TI pin |
|---|---|---|---|---|
| A | 1 | OUT | Output | OUT1 |
| A | 2 | - | Input | IN1- |
| A | 3 | + | Input | IN1+ |
| B | 5 | + | Input | IN2+ |
| B | 6 | - | Input | IN2- |
| B | 7 | OUT | Output | OUT2 |
| C | 4 | V- | Power input | V- |
| C | 8 | V+ | Power input | V+ |

**Fields changed from the KiCad original:**
- Footprint: empty, set to `DB_Footprints:SOIC-8_3.9x4.9mm_P1.27mm`
- Datasheet: old `lm2904-n.pdf` link replaced with TI's current LM358 datasheet (SLOS068AB)
- Description: generic "DIP-8/SOIC-8/TO-99-8" replaced with the SOIC-8 part only
- Added `Manufacturer` = Texas Instruments and `MPN` = LM358DR (SOIC, tape and reel, Active in TI's orderable table; LM358D and LM358DRG4 are Obsolete)
- Output pins 1 and 7 were unnamed; named `OUT` so net names identify them
- Keywords extended for searching

**Integration test:** units A, B and C were placed in a schematic, annotated as U1A, U1B and U1C, and the PCB updated from them. One footprint (U1) was created, and the pad nets confirmed the mapping: U1A-OUT-Pad1, U1A---Pad2, U1A-+-Pad3, U1C-V--Pad4, U1B-+-Pad5, U1B---Pad6, U1B-OUT-Pad7, U1C-V+-Pad8. The first test also caught a symbol placed without its footprint link; it was fixed by saving the library symbol and updating the schematic from the library. The test placement was not kept in the project.

---

## References

- IPC-7351B, *Generic Requirements for Surface Mount Design and Land Pattern Standard*
- [KiCad Library Convention (KLC)](https://klc.kicad.org)
- JEDEC MS-012 (SOIC outline) and TO-236 (SOT-23 outline)
- Manufacturer datasheets, linked per part above

## License

MIT, free to use and adapt. Always verify footprints against the datasheet for your exact part before ordering boards.