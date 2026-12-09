# Supplier Specification — VaultKey USB Contact Protector

## Parts to manufacture

1. Upper contact hood: 0.25 mm stainless steel, formed to the supplied STEP geometry.
2. Lower backing plate: 0.25 mm stainless steel, matched to the hood.
3. Insulating spacer: 0.45 mm FR4 or PET, electrically non-conductive.

The nominal protector envelope is 12.00 mm wide × 4.50 mm high, with a 12.00 mm exposed insertion projection from the enclosure nose. The metal parts are separate from the FDM printed housing. Use the STEP files for three-dimensional shape reference and confirm the manufacturing flat pattern / bend allowance with the supplier.

## Contact windows

J1 is positioned at (11, 25) mm with a −90° footprint rotation. The long axis of each contact pad therefore runs along board Y. Window sizes are listed as X × Y, in millimetres, relative to the KiCad PCB datum.

| Contact | Centre X | Centre Y | Window X × Y |
|---|---:|---:|---:|
| GND | 6.00 | 21.50 | 1.80 × 7.40 |
| D+ | 6.00 | 24.00 | 1.60 × 6.40 |
| D− | 6.00 | 26.00 | 1.60 × 6.40 |
| VBUS | 6.00 | 28.50 | 1.80 × 7.40 |

These are nominally 0.20 mm per-edge oversize relative to the pad envelopes. Compare the windows to the actual manufactured PCB before approving the metal component. The supplied SVG is an aperture layout reference, not a certified fabrication flat pattern.

## Finish and electrical constraints

- Deburr and radius all insertion edges; no sharp edge may scrape the host USB-A receptacle.
- Keep window edges free of burrs and preserve open contact access.
- Preserve the nominal 1.95 mm internal contact-tongue cavity.
- Do not add guessed latch slots; retention features require validation against the target receptacle or gauge.
- Keep the stainless guard electrically unbonded unless the PCB is formally revised with an approved grounding / ESD strategy. Never connect it to VBUS.
- The assembly is a custom mechanical protector, not a certified USB connector shell and not USB-IF certified.
