# Bill of Materials

**Final design:** one suspension corner (Design 1 base) with the wheel driven by a motor and resting on a roller; mechanical bike brake; sensors read by an Arduino. All prices in **CAD**. goBILDA prices listed in USD are converted at 1 USD = 1.36 CAD. *est.* = estimated cost (custom or 3D-printed part).

**ID prefixes:** W = wheel, B = brakes, S = suspension, D = drivetrain, E = electronics, F = frame.

## Summary

| Subsystem | Owner | Subtotal (CAD) |
|---|---|---:|
| Wheel | Rio12-eng (#16) | 80.06 |
| Brakes | diegogeloso (#18) | 44.62 |
| Suspension | mateo-arana (#17) | 63.03 |
| Drivetrain | mateo-arana (#19) | 45.33 |
| Electronics | omerwatch (#20) | 33.91 |
| Frame | Team (CAD #24) | 66.21 |
| **Total, parts priced** | | **333.16** |

Budget (Spec 6, #39): $500.00. Remaining for parts not yet priced (below): $166.84.

## Parts

| ID | Part | Specification | Source (part no.) | Qty | Unit (CAD) | Total (CAD) |
|---|---|---|---|:---:|---:|---:|
| **Wheel** | | | | | | |
| W-01 | Wheel and tire, pre-mounted | 1/5 scale, 192 mm OD × 72 mm wide; 14 mm centre hole, mounts on goBILDA 16 mm / 32 mm hole pattern | goBILDA 3616-0014-0192 [1] (US$39.99) | 1 | 54.39 | 54.39 |
| W-02 | Wheel hub | 12 mm REX bore Hyper Hub; 16 mm pattern threaded holes + 4 holes on 32 mm pattern | goBILDA 1313-1632-4012 [2] (US$12.99) | 1 | 17.67 | 17.67 |
| W-03 | Wheel screws | M4 screws, wheel and rotor to hub | goBILDA [3] (est.) | 4 | 2.00 | 8.00 |
| | **Wheel subtotal** | | | | | **80.06** |
| **Brakes** | | | | | | |
| B-01 | Brake rotor | 70 mm OD, 1.88 mm 304 stainless; centre hole and 4 × M4 holes to match hub W-02 | SendCutSend (est.) | 1 | 17.00 | 17.00 |
| B-02 | Bike brake kit | Mechanical (cable-actuated) bike brake kit | Amazon | 1 | 11.87 | 11.87 |
| B-03 | Caliper mounts | PETG; bracket to upright and stand on base | 3D printed (est.) | 1 | 2.25 | 2.25 |
| B-04 | Hand lever + mount | PETG; M5 metal pivot; switch pocket and cable stops built in | 3D printed (est.) | 1 | 2.00 | 2.00 |
| B-05 | Brake cable + housing kit | Galvanized slick cable, 1.6 mm; housing 1500 mm | Trek | 1 kit | 6.50 | 6.50 |
| B-06 | Fasteners + return spring | M5 pivot screws and locknuts, M4 screws, M4 heat-set inserts, compression spring | MyFab stock (est.) | 1 set | 5.00 | 5.00 |
| | **Brakes subtotal** | | | | | **44.62** |
| **Suspension** | | | | | | |
| S-01 | Flanged ball bearing | 12 mm ID, 32 mm OD, 10 mm thick | goBILDA 1601-1032-0012 | 4 | 8.61 | 34.44 |
| S-02 | Upright | Bearing housing | 3D printed | 1 | 5.00 | 5.00 |
| S-03 | Spherical rod end | PHS6, M6 × 1.0 female thread | Harfington PHS6 | 1 pack (2 pcs) | 11.59 | 11.59 |
| S-04 | Upper wishbone | Control arm | 3D printed | 1 | 6.00 | 6.00 |
| S-05 | Lower wishbone | Control arm | 3D printed | 1 | 6.00 | 6.00 |
| | **Suspension subtotal** | | | | | **63.03** |
| **Drivetrain** | | | | | | |
| D-01 | Wheel driveshaft | 12 mm REX shaft, cut to length | goBILDA 12 mm REX | 1 | 8.31 | 8.31 |
| D-02 | Telescopic universal-joint shaft | 12 mm keyed bore, 160–190 mm | BOLTTE 02GA-B12-L160/190 | 1 | 30.00 | 30.00 |
| D-03 | Motor-side shaft | 12 mm hex shaft, cut to length | goBILDA | 1 | 7.02 | 7.02 |
| | **Drivetrain subtotal** | | | | | **45.33** |
| **Electronics** | | | | | | |
| E-01 | DC gearmotor with encoder | 24 V, 30:1, 6 mm D-shaft; encoder gives wheel speed | E-S Motor 37SG-545-30-EN | 1 | 29.25 | 29.25 |
| E-02 | Accelerometer | 10 × 50 × 5 mm board; camber angle | Report ref. [8] | 2 | 2.33 | 4.66 |
| | **Electronics subtotal** | | | | | **33.91** |
| **Frame** | | | | | | |
| F-01 | Base frame | 20 × 20 mm V-slot extrusion, 2130 mm total (213 cm × $0.17/cm) | DNB3D 2020 V-slot | 1 | 36.21 | 36.21 |
| F-02 | Motor bracket | 3 mm aluminum plate | SendCutSend (est.) | 1 | 10.00 | 10.00 |
| F-03 | Roller bracket | 3 mm aluminum plate | SendCutSend (est.) | 2 | 10.00 | 20.00 |
| | **Frame subtotal** | | | | | **66.21** |
| | **TOTAL (parts priced)** | | | | | **333.16** |

## In the design but not yet priced

| Part | Needed for | Owner |
|---|---|---|
| Roller, roller shaft and 2 bearings | Wheel rests on the roller (final design) | mateo-arana |
| Roller speed sensor | Third speed reading (final design, Spec 5) | omerwatch |
| Arduino microcontroller | Reads the three sensors (Spec 5) | omerwatch |
| Motor driver | Runs E-01 | omerwatch |
| 24 V DC power supply | Spec 4 (≤ 24 V) | omerwatch |
| Emergency stop switch | Spec 4 | omerwatch |
| Brake-lever limit switch (Digi-Key, ≈ $1.72, 19-week lead time, see #46) | Cuts motor power when braking; fits B-04 pocket | omerwatch |
| Shock absorbers, 1/5 RC (spring + damper) | Spec 1 and 2; selection in #32 | mateo-arana |
| Motor-to-shaft coupler (6 mm D to 12 mm hex) | Connects E-01 to D-03 | mateo-arana |
| Wiring and connectors | Electronics | omerwatch |

## Interfaces to confirm in CAD (#24, #30)

- [ ] B-01 rotor bolts to the W-02 hub with the wheel (4 × M4 on goBILDA pattern); hole sizes from the goBILDA STEP file
- [ ] D-02 U-joint has a 12 mm **keyed** bore; D-01 is 12 mm REX and D-03 is 12 mm hex. Confirm the bore fits, or change D-02
- [ ] E-01 has a 6 mm D-shaft; D-03 is 12 mm hex. Needs the coupler above

## Sourcing risks and alternatives

- goBILDA parts (W-01, W-02, S-01, D-01, D-03): see contingency #47
- Brake-lever limit switch lead time: see contingency #46

## References

1. goBILDA Wasteland Wheel, 192 mm × 72 mm (3616-0014-0192): https://www.gobilda.com/wasteland-wheel-192mm-diameter-72mm-width/
2. goBILDA 1313 Series Hyper Hub, 12 mm REX bore (1313-1632-4012): https://www.gobilda.com/1313-series-hyper-hub-12mm-rex-bore/
3. goBILDA hardware (M4 screws): https://www.gobilda.com/
