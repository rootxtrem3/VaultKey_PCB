# Assembly and Service Guide — VaultKey Enclosure

## Procured hardware and materials

- 8 × Ø4 × 2 mm disc magnets
- 4 × M2.5 × 6 mm pan-head plastic self-tapping screws
- 1 × 1.0 mm clear acrylic OLED window, cut to the supplied profile
- 0.25 mm stainless sheet for the USB contact hood and backing plate
- 0.45 mm non-conductive FR4 or PET insulating spacer
- Small quantity of non-conductive adhesive suitable for magnets
- CR2032 cell (already in the electronic BOM)

## Assembly sequence

1. Print and inspect the fit coupons first. Confirm the M2.5 pilot-hole fit, magnet retention, button cap engagement and battery-door flexure behaviour using the actual purchased parts.
2. Have the metal supplier fabricate the upper contact hood and lower backing plate from the supplied STEP. Deburr and radius every insertion edge. Verify that all four pad windows remain clear and aligned.
3. Install the USB spacer, backing plate and upper hood in the enclosure's capture features. Keep the spacer flat and ensure metal does not cover the exposed PCB contacts.
4. Place the PCB on its four supports, align the four Ø2.7 mm NPTH mounting holes and install the four M2.5 × 6 mm screws. Tighten only until seated; do not strip the PLA posts.
5. Dry-fit the lid and base. Check the polarity of every magnet pair before bonding. Bond magnets only after confirming the seam closes evenly.
6. Cut and finish the 1.0 mm clear acrylic window to 31.40 × 17.40 mm with R1.1 mm corners. Fit it to the internal ledge; it must not touch the OLED module.
7. Fit the four button caps and the status LED light pipe. Confirm free travel and that no switch is preloaded at rest.
8. Verify the 1.10 mm reset pinhole is centred over SW5. BOOT recovery pads remain inaccessible.
9. Fit the CR2032 service cover from the underside. Its exterior face must sit flush with the lower housing.
10. Close the enclosure. Inspect the perimeter seam, all four buttons, OLED visibility, battery access and USB opening. Do not force a misaligned magnetic seam closed.

## Electrical and USB precautions

- The stainless protector is an electrically unbonded mechanical guard. Do not connect it to VBUS. The PCB has no defined shell-ground tab; any deliberate ground bond requires a PCB and ESD review.
- Do not allow burrs, paint, film or adhesive to cover a contact pad.
- Verify insertion depth, orientation, continuity and extraction gently in the intended host USB-A receptacle.
- This custom protector has no certified latch geometry and is not USB-IF certified. Retention must be validated with the intended host receptacle or a suitable gauge.
