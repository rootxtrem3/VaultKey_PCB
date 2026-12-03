# First-Article Inspection — VaultKey Enclosure

## A. CAD and source validation

- [ ] Open `VaultKey_Enclosure.FCStd` in FreeCAD and confirm the document opens and recomputes without errors.
- [ ] If regenerating from the macro, run `VaultKey_Enclosure_Generator.FCMacro` and select the included `VaultKey_PCB_Assembly_RevE.step`.
- [ ] Confirm the 13/13 component-envelope anchor audit succeeds.
- [ ] Review `GeometryIntegrity`, `StepAlignment` and `ClearanceAudit` in the FreeCAD model tree.
- [ ] Compare the saved FreeCAD model with the STL exports in `STL/`.

## B. Printed fit coupons

- [ ] M2.5 pilot coupon: test 1.8 / 2.0 / 2.2 mm pilots with the actual screw; no splitting or stripped threads.
- [ ] Magnet coupon: test Ø4.10 / Ø4.25 / Ø4.40 mm pockets with the actual magnets.
- [ ] Button guide and retention coupons: verify smooth travel, no switch preload and secure cap retention.
- [ ] Battery door coupon: confirm repeated gentle flex cycles without whitening, cracking or permanent deformation.
- [ ] Acrylic window trial: confirm 1.0 mm sheet seats level and is removable without contacting the OLED.

## C. USB protector

- [ ] Hood and backing plate edges are smooth and burr-free.
- [ ] All four contact apertures align with the fabricated J1 contacts.
- [ ] The 0.45 mm dielectric spacer is present, flat and retained.
- [ ] Metal does not cover exposed contacts or unintentionally touch other PCB copper.
- [ ] No connection to VBUS or unreviewed ground bond exists.
- [ ] Confirm insertion, extraction, orientation and electrical continuity in the intended host receptacle.
- [ ] Confirm connector retention; do not assume standard latch compatibility.

## D. Full enclosure

- [ ] PCB aligns with all four Ø2.7 mm NPTH holes.
- [ ] Four M2.5 × 6 mm screws seat without stripping or cracking PLA posts.
- [ ] Eight magnets have correct opposing polarity and remain retained.
- [ ] Lid and lower housing close flush without forcing the seam.
- [ ] All four buttons actuate and return freely.
- [ ] OLED is fully visible and the acrylic does not touch the module.
- [ ] Reset pinhole aligns with SW5; BOOT recovery pads remain covered.
- [ ] CR2032 cover is flush and passes repeated service cycles.
- [ ] USB works in the assembled case without intermittent connection or abnormal heating.

## Release gate

- [ ] FreeCAD recompute and macro export complete successfully on the target FreeCAD version.
- [ ] Editable FCStd, assembly STEP, metal STEP files and individual printable STLs open in their intended applications.
- [ ] The first physical article passes the checks above.

This package is a prototype / first-article manufacturing release. Do not approve production quantities until the physical checks are signed off.
