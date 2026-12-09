# VaultKey Enclosure — Validation Report

## Source files

- Native FreeCAD model: the user-supplied, approved enclosure document, packaged as `VaultKey_Enclosure.FCStd`.
- PCB reference: the user-supplied updated Rev E assembly, packaged as `VaultKey_PCB_Assembly_RevE.step`.
- FreeCAD itself was not installed in the build environment. The saved BREP objects in the approved FCStd were read and checked directly with Open CASCADE; the FreeCAD macro was syntax-compiled but was not executed in the FreeCAD GUI.

## Saved-shape integrity and manufacturing exports

| Source object | BREP validity | Export | STL triangles / STEP status | File size |
|---|---:|---|---:|---:|
| `Lower_Housing` | PASS | `STL/Lower_Housing.stl` | 5,352 triangles | 267,684 bytes |
| `Upper_Lid` | PASS | `STL/Upper_Lid.stl` | 8,628 triangles | 431,484 bytes |
| `ButtonCap_UP` | PASS | `STL/Navigation_Button_UP.stl` | 2,166 triangles | 108,384 bytes |
| `ButtonCap_DOWN` | PASS | `STL/Navigation_Button_DOWN.stl` | 2,166 triangles | 108,384 bytes |
| `ButtonCap_SELECT` | PASS | `STL/Navigation_Button_SELECT.stl` | 2,342 triangles | 117,184 bytes |
| `ButtonCap_BACK` | PASS | `STL/Navigation_Button_BACK.stl` | 2,166 triangles | 108,384 bytes |
| `Battery_SnapFit_Door` | PASS | `STL/Battery_Access_Door.stl` | 512 triangles | 25,684 bytes |
| `LED_Light_Pipe` | PASS | `STL/LED_Light_Pipe.stl` | 200 triangles | 10,084 bytes |
| `Button_Guide_Test_Coupon` | PASS | `STL/Button_Guide_Fit_Coupon.stl` | 1,040 triangles | 52,084 bytes |
| `Button_Retention_Test_Cap` | PASS | `STL/Button_Retention_Test_Cap.stl` | 2,406 triangles | 120,384 bytes |
| `M25_Pilot_Test_Coupon` | PASS | `STL/M2_5_Pilot_Fit_Coupon.stl` | 2,056 triangles | 102,884 bytes |
| `Magnet_Pocket_Test_Coupon` | PASS | `STL/Magnet_Pocket_Fit_Coupon.stl` | 832 triangles | 41,684 bytes |
| `Battery_Door_Fit_Coupon` | PASS | `STL/Battery_Door_Fit_Coupon.stl` | 836 triangles | 41,884 bytes |
| `USB_Metal_Top_Hood` | PASS | `STEP/VaultKey_USB_Contact_Hood.step` | STEP write/read complete | 119,215 bytes |
| `USB_Metal_Backplate` | PASS | `STEP/VaultKey_USB_Backing_Plate.step` | STEP write/read complete | 36,534 bytes |
| `USB_Insulating_Spacer` | PASS | `STEP/VaultKey_USB_Insulating_Spacer.step` | STEP write/read complete | 22,691 bytes |
| `OLED_Acrylic_Window` | PASS | `STEP/OLED_Acrylic_Window_1mm.step` | STEP write/read complete | 32,372 bytes |

The full saved assembly was exported to `STEP/VaultKey_Enclosure_Assembly.step`, then read back through the STEP reader successfully. The imported assembly contains 120 solids.

All 13 FDM meshes were written as binary STL. Their recorded file sizes match the binary STL triangle-count headers. The source BREP solids passed `BRepCheck_Analyzer` before mesh or STEP export.

## Geometry and board references

- Approved FreeCAD shape objects are preserved; only the document label was normalized to `VaultKey_Enclosure` in the packaged copy.
- The enclosure body bounds are approximately X=12.00..119.13 mm, Y=−7.00..57.00 mm, Z=0.00..19.40 mm.
- The current PCB board bounds are X=0..115.6339 mm and Y=0..50 mm after the KiCad Y-axis mirror. The raw STEP uses Y=−50..0.
- The PCB substrate STEP measures 1.51 mm; the board specification remains nominally 1.60 mm.
- The USB nose is at X=12.00 mm; the main board body begins at X=15.1339 mm, leaving 3.1339 mm of tongue support inside the housing.
- The J1 footprint is rotated −90°. Contact pad long axes run along board Y; hood apertures are correspondingly narrow in X and long in Y.
- The earlier source-data comparison identified 13/13 selected component envelope anchors matching the updated assembly within the macro tolerances. The macro retains that anchor audit for regeneration in FreeCAD.

## Still required before production

- Open `VaultKey_Enclosure.FCStd` in FreeCAD, recompute the document and review the macro's runtime `StepAlignment`, `GeometryIntegrity` and `ClearanceAudit` results.
- Print and test the fit coupons before printing the complete case.
- Verify USB insertion, contact alignment, contact pressure and retention using the intended host receptacle.
- Verify button travel, OLED window fit, battery-door service cycles, screw retention and magnet polarity on a physical first article.
- The stainless USB protector is mechanical protection only, electrically unbonded, and not USB-IF certified.

Static BREP validation, mesh generation and STEP parsing do not substitute for FreeCAD recompute or physical first-article inspection.
