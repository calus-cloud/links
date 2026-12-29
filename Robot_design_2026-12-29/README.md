# Metal robot design, 29 December 2026
32 motors: 16 XM540, 8 MX-64, 4 MX-106, 4 MX-28 (one per gripper).

| Folder | What it is |
|---|---|
| 1_metal_robot | The 0.8 mm mild steel links (84 pieces), the printed core and dock, and models of the whole robot |
| 2_gripper | The gripper that is also the foot, 4 per robot |

## 1_metal_robot
For the workshop: `Metal_links_MS_0.8mm.pdf` and the `DXF` folder. Parts marked OPTIONAL are not needed for this robot.
`core_and_dock`: 2 cores, 2 lids and 2 sets of dock parts (dock2_*), 3D printed; designed for PETG, strength in ABS not checked. To buy: 4 steel pins 6 x 45 mm, 2 small servos (about 22.8 x 12.2 mm), 4 M3 x 30 screws + nuts, 4 M3 set screws, 8 M3 x 10 screws, 8 magnets 10 x 1.5 mm.

## 2_gripper
Two moving jaws, one MX-28 (0 to 55 deg). ABS for the hard parts, TPU for soles and pads.
There are two bases, hand_arm_base and hand_leg_base. Both fit this robot; the files make 2 of each.
Screws for all 4: 4x M5 x 30 countersunk + nut, 16x M2 x 8, 16 MX-28 case screws, 16x M3 x 16, 48x M3 x 10.
Wrist (J7) limit: -100 to +110 deg.

## Checked in CAD
6 poses without clashes (arm base on all four); the leg base was checked through the whole wrist movement.
## Not done
No link or robot has been load tested. Walking and cable routing are not checked. Set up joint zeros, directions and motor IDs before moving the robot.
