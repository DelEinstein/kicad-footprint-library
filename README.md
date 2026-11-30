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
├── symbols/        # Schematic symbol libraries (.kicad_sym)
├── footprints/     # Footprint library (DB_Footprints.pretty)
├── 3dmodels/       # STEP / WRL models (where not using KiCad built-ins)
└── docs/           # Datasheet references and verification notes
```

---

## Naming convention

Each footprint gets two names:

| Name type | Format | Example |
|---|---|---|
| Library name (KLC style) | `Package_Variant` | `SOT-23` |
| IPC-7351 name | `<Family><Pitch>P<Span>X<Height>-<Pins><Density>` | `SOT95P240X111-3N` |

- **Pitch, span, height** are in hundredths of a millimetre (0.95 mm → `95`)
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
| BSS138 (N-ch MOSFET) | onsemi | SOT-23-3, Case 318 | `DB_Footprints:SOT-23` | `SOT95P240X111-3N` | [BSS138/D Rev. 7](https://www.onsemi.com/pdf/datasheet/bss138-d.pdf) | In progress |

### BSS138: SOT-23 (onsemi Case 318, Issue AU)

**Pinout (Style 21):** 1 = Gate, 2 = Source, 3 = Drain

**Package (nominal):** body 2.90 x 1.30 mm, lead span 2.40 mm, max height 1.11 mm

**Land pattern:** onsemi recommended mounting footprint

| Pad | X (mm) | Y (mm) | Size (mm) |
|---|---|---|---|
| 1 (G) | -0.975 | -0.95 | 0.95 x 0.56 |
| 2 (S) | -0.975 | +0.95 | 0.95 x 0.56 |
| 3 (D) | +0.975 | 0 | 0.95 x 0.56 |

**Difference from KiCad built-in `Package_TO_SOT_SMD:SOT-23`:** KiCad's version uses an IPC-7351 calculated land pattern; this one uses the manufacturer's recommended pattern. *(Notes to be added after comparison.)*

---

## References

- IPC-7351B, *Generic Requirements for Surface Mount Design and Land Pattern Standard*
- [KiCad Library Convention (KLC)](https://klc.kicad.org)
- Manufacturer datasheets, linked per part above

## License

MIT, free to use and adapt. Always verify footprints against the datasheet for your exact part before ordering boards.