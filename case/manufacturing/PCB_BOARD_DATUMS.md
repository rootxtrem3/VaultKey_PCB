# PCB Datums — VaultKey USB Rev E

This mechanical reference uses the latest committed `VaultKey_USB.kicad_pcb` placement geometry and the supplied `VaultKey_PCB_Assembly_RevE.step`.

| Item | Datum |
|---|---|
| Board X bounds | 0.0000–115.6339 mm |
| Board Y bounds | 0.0000–50.0000 mm |
| Main body / tongue transition | X = 15.1339 mm; USB tongue region Y = 19–31 mm |
| STEP substrate thickness | 1.510 mm measured; nominal PCB = 1.600 mm |
| Enclosure USB nose | X = 12.0000 mm |
| Exposed USB insertion projection | 12.0000 mm |
| PCB tongue support inside enclosure | 3.1339 mm beyond the case nose |
| Enclosure rear edge | X = 119.1339 mm |
| Enclosure side bounds | Y = −7.0000–57.0000 mm |
| Mounting holes | (19.1339,3.5), (18.1339,47), (111.6339,3.5), (111.1339,46) mm; Ø2.7 NPTH |

The raw STEP assembly uses negative Y (−50..0). The FreeCAD generator mirrors it into the positive KiCad PCB coordinate frame, then aligns the board front datum to Z = 9.20 mm.

The macro validates 13 selected component envelopes against the supplied assembly: SW1–SW5, BT1, DS1, U1–U5 and D1. The detailed target placement / envelope table is in `PCB_COMPONENT_ANCHORS.csv`. A passing static anchor check is not a physical fit certification.
