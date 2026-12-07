# Bill of Materials

Final BOM for the suspension and brake teaching model. All prices in CAD.

## Summary

| Subsystem | Subtotal (CAD) |
|---|---:|
| Brakes | 34.14 |
| Drivetrain | 45.33 |
| Electronics | 33.91 |
| Frame | 86.21 |
| Hardware | 11.64 |
| Roller | 12.81 |
| Suspension | 63.04 |
| Wheel | 53.00 |
| **Total** | **340.08** |

Budget (Spec 6, #39): $500.00.

## Parts

| Item | Subsystem | CAD name | Component / specification | Vendor / manufacturing method | Vendor part no. | Qty | Unit (CAD) | Total (CAD) |
|---:|---|---|---|---|---|---:|---:|---:|
| 1 | Brakes | B-01_BreakRotor_Al3mm | 3 mm aluminum rotor | SendCutSend | | 1 | 17.00 | 17.00 |
| 2 | Brakes | B-02_BrakeSteelCable | Steel cable, 1.6 mm; housing 1500 mm | Trek Bikes | | 1 | 6.50 | 6.50 |
| 3 | Brakes | B-03_BrakeHandle | PETG hand lever and mount | In-house 3D printing | | 1 | 2.00 | 2.00 |
| 4 | Brakes | B-04_BreakCalliper | Cable-actuated mechanical caliper | Amazon / bike brake kit | | 1 | 8.64 | 8.64 |
| 5 | Drivetrain | D-01_12mmHexShaft_DrivingShaft | 12 mm REX wheel driveshaft | goBILDA / cut to length | | 1 | 8.31 | 8.31 |
| 6 | Drivetrain | D-02_12mmHexShaft_MotorShaft | 12 mm hex motor shaft | goBILDA / cut to length | | 1 | 7.02 | 7.02 |
| 7 | Drivetrain | D-02_TelescopicUniversalJoint | Telescopic joint; 12 mm keyed bore, 160–190 mm | BOLTTE | 02GA-B12-L160/190 | 1 | 30.00 | 30.00 |
| 8 | Electronics | E-01_DCMotor_ESMotor_37SG-545-30-EN | 24 V gearmotor, 30:1, encoder | E-S Motor | 37SG-545-30-EN | 1 | 29.25 | 29.25 |
| 9 | Electronics | E-02_CamberAngleSensor_GY-521_MPU6050 | Upright IMU; two sensors budgeted | GY-521 module | GY-521 / MPU-6050 | 2 | 2.33 | 4.66 |
| 10 | Frame | F-01_BaseFrame_2020Extrusion | 20 × 20 mm extrusion; 2130 mm total | Extrusion stock / cut to length | | 1 | 36.21 | 36.21 |
| 11 | Frame | F-02_MotorBracket_AL3mm | 3 mm aluminum plate | Custom / SendCutSend | | 1 | 10.00 | 10.00 |
| 12 | Frame | F-03_RollerBracket_AL3mm | 3 mm aluminum plate | Custom / SendCutSend | | 2 | 10.00 | 20.00 |
| 13 | Frame | F-04_SuspensionBracket_AL3mm | 3 mm aluminum plate | Custom fabrication | | 2 | 10.00 | 20.00 |
| 14 | Hardware | H-01_M5x10mm_SocketHead | M5 × 10 socket head screw | Bulk hardware / stock | | 12 | 0.35 | 4.20 |
| 15 | Hardware | H-02_T-SlotNut_5278N51 | M5 T-slot nut | Zivon / bulk stock | 2020 M5 (alternative) | 10 | 0.05 | 0.50 |
| 16 | Hardware | H-03_M5x25mm_91290A252 | M5 × 25 alloy steel socket screw | McMaster / bulk stock | 91290A252 | 4 | 0.40 | 1.60 |
| 17 | Hardware | H-04_M5Nut_90591A260 | M5 zinc-plated hex nut | McMaster / bulk stock | 90591A260 | 6 | 0.10 | 0.60 |
| 18 | Hardware | H-05_M5x30mm_91290A194 | M5 × 30 alloy steel socket screw | McMaster / bulk stock | 91290A194 | 2 | 0.62 | 1.24 |
| 19 | Hardware | H-07_M3x10mm_91290A115 | M3 × 10 alloy steel socket screw | McMaster / bulk stock | 91290A115 | 14 | 0.25 | 3.50 |
| 20 | Roller | R-01_12mmHexShaft_RollerShaft | 12 mm REX; 144 mm stock cut to 135 mm | goBILDA / cut to length | 2104-0012-0144 | 1 | 6.81 | 6.81 |
| 21 | Roller | R-02_Roller_3DPrint | PETG ground roller | In-house 3D printing | | 1 | 6.00 | 6.00 |
| 22 | Suspension | S-01_HexBearing_goBILDA_1601-1032-0012 | Flanged bearing | goBILDA | 1601-1032-0012 | 4 | 8.61 | 34.44 |
| 23 | Suspension | S-02_Upright | Custom bearing housing | In-house 3D printing | | 1 | 5.00 | 5.00 |
| 24 | Suspension | S-03_BallJointRod_Harfington_PHS6 | M6 spherical rod end | Harfington | PHS6 (2-pack) | 2 | 5.80 | 11.60 |
| 25 | Suspension | S-04_UpperWishBone | Upper control arm | In-house 3D printing | | 1 | 6.00 | 6.00 |
| 26 | Suspension | S-05_LowerWishBone | Lower control arm | In-house 3D printing | | 1 | 6.00 | 6.00 |
| 27 | Wheel | W-01_Hub_GoBILDA_1313-1632-4012 | 12 mm REX hub; pair purchase | goBILDA | 1313-1632-4012 | 1 | 13.00 | 13.00 |
| 28 | Wheel | W-02_Wheel_GoBILDA_3616-0014-0192 | 192 × 72 mm wheel; pair purchase | goBILDA | 3616-0014-0192 | 1 | 40.00 | 40.00 |
| | | | | | | | **Total** | **340.08** |

## Scope

Reading the sensors (Arduino, data logging and plotting) is out of scope for this design; the encoder and IMU are built in so a readout can be added later (backlog #41). The motor runs from the lab's bench power supply, which is not part of the BOM.

## Sourcing risks

- goBILDA parts (wheel, hub, bearings, shafts): see contingency #47
