# VaultKey Enclosure — Manufacturing Package

**Repository destination:** `case/`
**PCB reference:** VaultKey USB Rev E
**CAD source:** `VaultKey_Enclosure.FCStd`
**Generator macro:** `VaultKey_Enclosure_Generator.FCMacro`
**Manufacturing status:** prototype / first-article release; physical validation required

## Start here

This folder is organized for a print shop or Hack Club manufacturing review. The native FreeCAD model is the source of truth. The STL files are already exported from the saved solids in the supplied FreeCAD document; do not substitute an older CAD revision or scale the meshes.

### Main files

| File / folder | Purpose |
|---|---|
| `VaultKey_Enclosure.FCStd` | Editable FreeCAD enclosure document supplied by the owner; file/document label normalized for this release |
| `VaultKey_Enclosure_Generator.FCMacro` | Parametric generator and PCB-STEP alignment / clearance audit |
| `VaultKey_PCB_Assembly_RevE.step` | Current PCB assembly reference required by the macro |
| `STL/` | Individual FDM parts and fit-test coupons in millimetres |
| `STEP/` | USB protector components, acrylic window and full enclosure assembly STEP |
| `manufacturing/` | Print instructions, assembly procedure, supplier specification, BOM, inspection checklist and CAD references |

### Reopen or regenerate in FreeCAD

1. Open `VaultKey_Enclosure.FCStd` to inspect the saved enclosure model.
2. To regenerate from the current board STEP, open FreeCAD (1.1 or later recommended) and execute `VaultKey_Enclosure_Generator.FCMacro`.
3. Select `VaultKey_PCB_Assembly_RevE.step` when prompted. Keep it beside the macro in the `case/` folder.
4. Review `StepAlignment`, `GeometryIntegrity` and `ClearanceAudit` in the model tree. Stop if component anchors fail, shapes are invalid, or unexpected intersections are reported.
5. The generator can save a native FreeCAD document, an assembly STEP, separate USB-protector STEP files and individual STL parts to a selected output directory.

## Enclosure specification

- Two-piece shell with smooth industrial styling and a subtle perimeter groove.
- Engraved `VAULTKEY` wordmark above the OLED, matching the approved model view.
- Four raised, functional navigation caps: UP, DOWN, SELECT and BACK.
- Adafruit 1.3-inch SSD1306 OLED with a separate removable 1.0 mm clear acrylic window.
- Single 1.10 mm reset pinhole aligned to SW5; BOOT recovery pads remain inaccessible.
- Status LED with a separate translucent light pipe.
- Flush underside CR2032 battery service door with snap-fit flexures.
- Concealed magnetic closure using 8 × Ø4 × 2 mm disc magnets.
- PCB secured by 4 × M2.5 × 6 mm pan-head self-tapping screws into PLA pilot bores; no brass inserts.
- USB protector comprises a 0.25 mm stainless top hood, 0.25 mm stainless backing plate and 0.45 mm insulating spacer.

## Manufacturing division

**FDM PLA:** lower housing, upper lid, four navigation caps, battery access door, LED light pipe and fit-test coupons. See `STL/` and `manufacturing/PRINT_SETTINGS.md`.

**Non-FDM components:** the OLED window is cut from 1.0 mm clear acrylic; the USB hood/backing plate are fabricated from 0.25 mm stainless; the spacer is 0.45 mm FR4 or PET. See the component STEP files and supplier / cut-profile drawings.

## BOM integration

The mechanical BOM addendum contains 12 new entries with professional references (`MECH-*`, `HWR-*`, `OPT-*`, `USB-*`, `ADH-*`). The exact append-only patch is `manufacturing/BOM_APPEND.patch`. From the repository root, apply it with:

```bash
git apply case/manufacturing/BOM_APPEND.patch
```

The patch appends to `fabrication/assembly/VaultKey_USB_BOM.csv` and preserves the original electronic rows. It was prepared against the repository BOM blob `1ed41ea143b1ed58593a3f886cfbb3e763391894` fetched on 3 December 2026. A merged snapshot is included at `manufacturing/VaultKey_USB_BOM_WITH_MECHANICAL_ITEMS.csv`. Review the patch and the staged diff before committing. If the repository BOM has changed since that blob, rebase or regenerate the patch rather than forcing it.

After applying the patch, commit the folder and BOM update from the repository root:

```bash
git add case/ fabrication/assembly/VaultKey_USB_BOM.csv
git diff --cached --check
git commit -m "Add VaultKey enclosure manufacturing package"
git push origin main
```

## Prototype boundary

The saved solid geometry and exported meshes pass static BREP validity checks. This does not prove printability, assembly fit or USB compatibility. Print the fit coupons first and complete `manufacturing/FIRST_ARTICLE_INSPECTION.md`. Verify the intended host USB-A receptacle, contact alignment, extraction and retention on a physical article. The custom metal guard is mechanically protective only, electrically unbonded, and not USB-IF certified.
