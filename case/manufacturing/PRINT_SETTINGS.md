# FDM Print Specification — VaultKey Enclosure

## Baseline process

These values are starting recommendations for an outsourced FDM shop. The shop may use its calibrated PLA profile, but should record its actual settings on the first-article inspection.

| Parameter | Starting value |
|---|---:|
| Material | PLA |
| Nozzle | 0.40 mm |
| Layer height | 0.20 mm |
| Line width | 0.45 mm |
| Perimeters / walls | 4 |
| Top / bottom layers | 5 |
| Infill | 30% gyroid or grid |
| Screw posts / magnet bosses | Solid walls or local 100% modifier |
| Supports | Off by default; add only where the slicer preview requires them |
| Brim | Optional 4–6 mm |

Use the filament manufacturer's temperature recommendations. Keep filament dry, inspect first-layer adhesion and review the slicer preview of every small opening before printing the enclosure. Do not scale the STL files. Units are millimetres.

## Part orientation

- `Lower_Housing.stl`: underside exterior floor face on the build plate; cavity and PCB supports face upward.
- `Upper_Lid.stl`: outer roof face on a clean plate; cavity faces upward. Inspect the OLED opening, the engraved VAULTKEY logo and the perimeter groove in the preview.
- `Battery_Access_Door.stl`: flush exterior face on the build plate; do not place support between the flexure arms.
- `Navigation_Button_*.stl`: inspect symbol orientation and stem quality; minimize support.
- `LED_Light_Pipe.stl`: use translucent PLA if available; light transmission depends on filament and print settings.
- `*_Fit_Coupon.stl`: print flat without supports.

The 1.0 mm acrylic OLED window and the stainless / insulating USB-protector parts are not FDM parts; their STEP and SVG references are supplied separately.

## Fit coupons required before the full print

1. `M2_5_Pilot_Fit_Coupon.stl`: compare Ø1.8 / Ø2.0 / Ø2.2 mm pilot holes using the actual M2.5 × 6 mm plastic self-tapping screw. Select a fit that does not crack or strip the PLA boss.
2. `Magnet_Pocket_Fit_Coupon.stl`: test Ø4.10 / Ø4.25 / Ø4.40 mm pockets with the actual 4 × 2 mm magnets.
3. `Battery_Door_Fit_Coupon.stl`: cycle the service cover; stop if the cantilever tabs whiten, crack or take a permanent set.
4. `Button_Guide_Fit_Coupon.stl` and `Button_Retention_Test_Cap.stl`: verify button travel, cap retention and no switch preload.

Do not silently resize the model. Apply only calibrated XY / hole compensation approved by the print shop, and record it.
