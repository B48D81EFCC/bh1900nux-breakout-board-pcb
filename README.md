# BH1900NUX Breakout Board PCB
*KiCad project files for a breakout board using the Rohm Semiconductor BH1900NUX temperature sensor.*
## Miniature Temperature Sensor

![Miniature Temperature Sensor ](assets/BH1900NUX-pcb-01-top-small.png)



## Overview
The breakout board simplifies the integration of the **BH1900NUX temperature sensor** into your projects.  
The main goal of this PCB is a compact T-shaped design whose sensor stem is dimensioned for a stainless steel sleeve with a 5 mm inner diameter. The connector head remains outside the sleeve.

### Features
- **T-shaped outline:** 7.808 × 22.179 mm, approximately 111.65 mm²
- **Sensor stem:** 3.87 mm wide with 0.3 mm tip chamfers
- Connector compatible with many I²C ecosystems
- **A0 pin** supported (JP1 solder jumper on the back)
- **A1 pin** supported (JP2 solder jumper on the back)
- **A2 pin** supported (JP3 solder jumper on the back)
- **ALERT pin** not exposed and explicitly marked as no-connect; it is not tied to GND

### JST SH connector pinout

| Pin # | Function |
|-------|----------|
| 1     | GND      |
| 2     | 3.3V     |
| 3     | SDA      |
| 4     | SCL      |

The pinout layout is widely used across different vendors of breakout boards with JST SH connector, allowing to use multiple different sensors on one bus more easily. Although the pin layout is (often) the same, each vendor uses their own brand names (e.g: Qwiic/STEMMA, μŠup, easyC)

> [!CAUTION]
> The design is not 5V compliant and 5V will destroy the sensor.  
> **Use 3.3V only.** 

### 5 mm sleeve fit and insulation

The stem is nominally 3.87 mm wide and the bare PCB is 1.6 mm thick. For a centered rectangular cross-section, the geometric fit is:

| Assumed total populated height | Cross-section diagonal | Nominal diametral reserve in a 5 mm sleeve |
|-------------------------------|------------------------|---------------------------------------------|
| 1.6 mm (bare PCB)             | 4.19 mm                | 0.81 mm                                     |
| 2.2 mm                        | 4.45 mm                | 0.55 mm                                     |
| 2.5 mm                        | 4.61 mm                | 0.39 mm                                     |

These are nominal geometric calculations, not a guaranteed fit. PCB and sleeve tolerances, solder fillets, actual component height, warpage, and the insulation all reduce the available clearance. Verify the fit with the actual sleeve and a fully assembled board before production.

> [!CAUTION]
> **Stainless steel is electrically conductive.** Use a verified electrically insulating inner liner, coating, or potting with suitable thickness and temperature rating; do not rely on solder mask alone. Provide strain relief at the connector head/transition so cable and insertion loads are not transferred to the sensor stem.

---
# 3D Render images

![BH1900NUX Breakout Board top](assets/BH1900NUX-pcb-01-top.png)
*Figure: Revised T-shaped board, component side*

![BH1900NUX Breakout Board angled top](assets/BH1900NUX-pcb-02-top.png)
*Figure: Revised component placement and routing, angled top view*

![BH1900NUX Breakout Board angled bottom](assets/BH1900NUX-pcb-01-back.png)
*Figure: Revised board, angled solder side*

![BH1900NUX Breakout Board bottom](assets/BH1900NUX-pcb-01-bottom.png)
*Figure: Revised board, solder side with address jumpers JP1–JP3*

# Manufacturing
## BOM
| ID / Ref.| Designator                     | Quantity     | Description                     | Part No.                        |
|----------|--------------------------------|--------------|---------------------------------|---------------------------------|
| R1,R4,R5 | R_0201_0603Metric              | 3            | Resistor, 10k Ohm, SMD          | ERJ-1GNF1002C                   |
| R3,R2    | R_0201_0603Metric              | 2            | Resistor, 3.3k Ohm, SMD         | ERJ-1GNF3301C                   |
| J1       | JST_SH_SM04B-SRSS-TB_1x04      | 1            | 1x04 JST SH 1.0 mm horizontal   | SM04B-SRSS-TB                   |
| U1       | VSON008X2030_ROM               | 1            | Rohm BH1900NUX-TR IC            | BH1900NUX-TR                    |
| C1       | C_0201_0603Metric              | 1            | Capacitor, ceramic 100 nF       | GRT033C81E104KE01D              |

# Project Supporter
![BH1900NUX Breakout Board Front](assets/pcbway-logo.png)

[PCBWay](https://www.pcbway.com/) was so kind to help me to realize this project by sponsoring it.
Overall I am very statisfied with the quality of the PCB.  
If you plan to produce and assembly the board I can recommend using PCBWay.
The board looks high-quality, the corners and edges are cleanly cut, and there are no rough breaks, as is often the case with other boards.
There are no visible residues of flux, which is important not only for aesthetic reasons, but also because flux residues can be corrosive.
  
Moreover my service contact during the order process was very patient with me and helped me to fix two issues I had with my design.  
Have a look on you own below:

![BH1900NUX PCB](assets/PCB-01.jpg)   
![BH1900NUX PCB](assets/PCB-02.jpg)


# Additional resources
[Official BH1900NUX Product Page (ROHM Website)](https://www.rohm.com/products/sensors-mems/temperature-sensor-ics/bh1900nux-product)  
[PCBWay (Offical Website)](https://www.pcbway.com/)  
[BH1900NUX ESPHome component (ESPHome support)](https://esphome.io/components/sensor/bh1900nux/)