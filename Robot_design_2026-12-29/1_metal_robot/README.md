# Universal metal links in 0.8 mm mild steel
Send `Metal_links_MS_0.8mm.pdf` and the `DXF` folder. Quantities: `PARTS_LIST.csv` (84 pieces for 32 motors, 52 for 24; parts marked OPTIONAL are not needed for these robots).

Every C link and every bracket has the same 4 corner screws (M2.5, 42.4 mm square). Any of MX-28, MX-64, MX-106, XM540 follows any other, turned 0, 90, 180 or 270 deg.
- C links: strip, 2 folds, open half circle at the horn. Brackets: L, 1 fold, two per motor, feet outwards. Inside radius 0.8 mm.
- C_link_XM540 also goes on the MX-64, with one ring_MX64 on each side.
- MX-28: C_link_MX28 with two printed 4 mm rings (`step/ring_MX28_print_4mm.stl`).
- holder_MX106 has the 20 mm M3 square of the robot core and fits only there. Use bracket_MX106 anywhere else.
- Back of the motor: XM540 needs its 2.85 mm idler disc, MX motors their idler horn.
- Do not mix with older sets (aluminium or the first steel version).

## Checked in CAD
All 16 motor pairs in 4 directions: fit, screws and nuts clear, turn clear to +/-115 deg (use +/-110). 32-motor robot: 7 poses without clashes. The last joint of each limb is 1 mm nearer than in the aluminium robot. With the current gripper (`src/metal_robot.py`): 6 poses without clashes; wrist J7 -100 to +110 deg (it touches at -110).

## Stress (own thin-shell calculation, `src/fe.py`; within about 9% of hand formulas on simple strips). Yield taken as 210 MPa
| Part | Load | Away from the screws |
|---|---|---|
| C_link_XM540 | XM540 stall | 120 MPa |
| C_link_MX106 | MX-106 stall | 190 MPa |
| C_link_MX28 | next XM540 stall | 60 MPa |
| Brackets XM540, MX-64, MX-106 | XM540 stall, any direction | 70 to 100 MPa |
| bracket_MX28 | XM540 stall | 225 MPa, slightly over: limit such a neighbour to 80% torque |
| holder_MX106 on the core | next XM540 stall | 270 MPa, over: limit joint 2 to 75% torque |
Right at the screws the values are higher (about 100 to 400 MPa) and depend on the mesh; small dents there are possible.

## Not done
Nothing made or load tested. Impacts, fatigue, cables and walking not checked. The 24-motor robot was not pose-checked with these parts.
