# AeroBlinker
Custom PCB w/ KiCAD that reads Receiver Signals to control strong lights and flash patterns. Includes a constant current regulator to ensure consistent brightness ~100 ft in the air towed from a RC plane flying through a relatively large course - Aeronautics Team.

Read [JOURNAL.md](https://github.com/toyJig/AeroBlinker/blob/main/JOURNAL.md) for the logged process!
JLCPCB BOM is located [here](https://github.com/toyJig/AeroBlinker/blob/main/jlcpcb/production_files/BOM-AeroBlinker.csv)!

<img width="513" height="334" alt="image" src="https://github.com/user-attachments/assets/e7677326-788c-4ba5-908d-73313c869b29" />

| Features: |
| -------- |
| A small STM32F042F6P6 MCU that decodes PWM frequencies to control a MOSFET |
| USB-C flashing and a LDO regulator for the USB-C VBUS (the STM can't handle 5V) |
| An on-board 3.3v Buck Convertor to step down efficiently from 1S or 2S Voltages |
| Connectors to connect up to 3 LEDs with (Can wire more in series if needed) |

<img width="654" height="468" alt="image" src="https://github.com/user-attachments/assets/b7071b7f-a524-4b5a-ba0b-97c8dab67d2c" />

View the PCB Here!:

[![View PCB on KiCanvas](https://hack.club/pcb-badge)](https://kicanvas.org/?repo=https%3A%2F%2Fgithub.com%2FtoyJig%2FAeroBlinker)


## Bill of Materials (BOM)

| Designators | Component / Footprint | Type | Qty | LCSC Part | Unit Price | Subtotal | Link |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `U1` | STM32F042F6P6TR (`TSSOP-20_4.4x6.5mm_P0.65mm`) | Microcontroller | 1 | `C81000` | $1.7842 | $1.78 | [LCSC](https://www.lcsc.com/product-detail/C2969989.html?s_z=s_p_STM32F042F6P6TR) |
| `U2` | USBLC6-2SC6 (`SOT-23-6`) | TVS Diode Array | 1 | `C2827654` | $0.0453 | $0.05 | [LCSC](https://www.lcsc.com/product-detail/C2827654.html) |
| `U5` | XC6206P332MR-G (`SOT-23-3`) | Voltage Regulator | 1 | `C5446` | $0.1297 | $0.13 | [JLCPCB](https://jlcpcb.com/partdetail/TorexSemicon-XC6206P332MRG/C5446) |
| `U6` | MPQ3362GJ-AEC1-Z (`TSOT-23-8`) | LED Driver IC | 1 | `C3194309` | $3.00 | $3.00 | [DigiKey](https://www.digikey.com/en/products/detail/monolithic-power-systems-inc/mpq3362gj-aec1-z/14670475) |
| `D3`, `D4`, `D5` | B5819W_SL (`D_SOD-123`) | Schottky Diode | 3 | `C8598` | $0.0239 | $0.07 | [LCSC](https://www.lcsc.com/product-detail/C8598.html) |
| `L2` | 3.3u (`IND-SMD_L4.0-W4.0_0.47UH04209.5A`) | Inductor | 1 | `C438931` | $0.16 | $0.16 | [JLCPCB](https://jlcpcb.com/partdetail/Cybermax-3_3uH_20/C438931) |
| `C1`, `C2`, `C4`, `C5`, `C6`, `C8`, `C10`, `C11`, `C12` | Ceramic Capacitors — 100n (`C1525`, qty 3), 10uF (`C19702`, qty 2), 1uF (`C52923`, qty 2), 22u (`C45783`, qty 1), 4.7nF (`C1538`, qty 1) (`C_0402_1005Metric`, `C_0603_1608Metric`, `C_0805_2012Metric`) | Ceramic Capacitors | 9 | `C1525`, `C19702`, `C52923`, `C45783`, `C1538` | | | [LCSC 100nF](https://www.lcsc.com/product-detail/C1525.html) / [LCSC 10uF](https://www.lcsc.com/product-detail/C19702.html) / [JLCPCB 1uF](https://jlcpcb.com/partdetail/53938-CL05A105KA5NQNC/C52923) / [LCSC 22uF](https://www.lcsc.com/product-detail/C45783.html) / [JLCPCB 4.7nF](https://jlcpcb.com/partdetail/1890-0402B472K500NT/C1538) |
| `R1`, `R2`, `R3`, `R6`, `R7`, `R8`, `R9`, `R10`, `R11` | Resistors — 0.56 (`C423099`, qty 2), 10K (`C25744`, qty 2), 1K (`C11702`, qty 1), 40K (`C49654409`, qty 1), 5K1 (`C25905`, qty 2), 75K (`C25798`, qty 1) (`R_0402_1005Metric`) | Resistors | 9 | `C423099`, `C25744`, `C11702`, `C49654409`, `C25905`, `C25798` | | | [LCSC 10k](https://www.lcsc.com/product-detail/C25744.html) / [LCSC 1k](https://www.lcsc.com/product-detail/C11702.html) / [LCSC 5.1k](https://www.lcsc.com/product-detail/C25905.html) / [LCSC 75k](https://www.lcsc.com/product-detail/C25798.html) |
| `SW1` | SW_Push — KMR221NGLFS (`SW-SMD_L3.9-W3.0-P4.45`) | Tactile Switch | 1 | `C269272` | $0.5392 | $0.54 | [JLCPCB](https://jlcpcb.com/partdetail/CK-KMR221NGLFS/C269272) |
| `J1`, `J2`, `J3` | LED_GND — JST B2B-XH-A (`JST_XH_B2B-XH-A_1x02_P2.50mm_Vertical`) | Connector | 3 | `C158012` | $0.0372 | $0.11 | [JLCPCB](https://jlcpcb.com/partdetail/B2B-XH-A(LF)(SN)/C158012) |
| `J4` | BATT — JST B2P-VH (`JST_VH_B2P-VH_1x02_P3.96mm_Vertical`) | Connector | 1 | `C160315` | $0.056 | $0.06 | [LCSC](https://www.lcsc.com/product-detail/C160315.html) |
| `J5` | RECEIVER — JST B2B-XH-A (`JST_XH_B2B-XH-A_1x02_P2.50mm_Vertical`) | Connector | 1 | `C158012` | $0.0372 | $0.04 | [JLCPCB](https://jlcpcb.com/partdetail/B2B-XH-A(LF)(SN)/C158012) |
| `J6` | USB_C_Receptacle_USB2.0_16P — GCT USB4105-GF-A-060 (`USB_C_Receptacle_GCT_USB4105-xx-A_16P_TopMnt_Horizontal`) | USB-C Connector | 1 | `C3025063` | $1.4803 | $1.48 | [LCSC](https://www.lcsc.com/product-detail/C3025063.html) |
| **PCB + SMT Assembly (incl. Extended Parts)** | Custom PCB Fabrication, SMT Assembly & Extended Part Fees ($3.07 per extended part) | PCB & Assembly | 1 | — | $21.10 | $21.10 | [JLCPCB](https://cart.jlcpcb.com/smt-order/?pcbFileNo=2b37bc0ce4a24f12931a14cced9621b4) |
| **Parts Subtotal** | **Single assembled board (partial — excludes unpriced parts)** | — | — | — | — | **$26.58** | — |

Subtotals are calculated for one assembled board using the lowest-quantity unit prices retrieved (`1+` where listed, or the lowest available LCSC/JLCPCB tier shown in search results) and rounded to two decimal places.
