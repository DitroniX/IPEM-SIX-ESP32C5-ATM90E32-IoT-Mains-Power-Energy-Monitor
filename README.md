# IPEM SIX | ESP32C5 | DUAL ATM90E32AS IoT Mains Power Energy Monitor

<!-- ditronix-project-overview -->
IPEM SIX monitors mains voltage, current, power and energy using an ESP32-C5, two ATM90E32AS metering devices and six current inputs.
<!-- /ditronix-project-overview -->

<!-- ditronix-guide-links -->
## Find a guide

[Getting started](https://docs.ditronix.net/projects/ipem-six/ABC-of-Set-Up-and-Configuration) · [Jumper settings](https://docs.ditronix.net/projects/ipem-six/Jumper-Configurations) · [Home Assistant](https://docs.ditronix.net/projects/ipem-six/Home-Assistant---ESPHome) · [FAQ](https://docs.ditronix.net/projects/ipem-six/FAQ) · [Board updates](https://docs.ditronix.net/projects/ipem-six/Updates) · [Discussions](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/discussions)
<!-- /ditronix-guide-links -->

<!-- ditronix-project-at-a-glance -->
## Board at a glance

| What it offers | Details |
| --- | --- |
| Metering | Two independent ATM90E32AS devices and six current channels. |
| Sensors | CT clamps or Rogowski coils, selected for each channel. |
| Connectivity | ESP32-C5 wireless networking and an RS-485 interface. |
| Expansion | SPI and I²C ports for a compatible display panel and peripherals. |
| Development | Arduino, PlatformIO and board-specific ESPHome examples. |
<!-- /ditronix-project-at-a-glance -->




## Reference documents

- [ATM90E32 register reference](https://ditronix.github.io/projects/ipem-six/ATM90E32-Registers)

[CT Clamps](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---CT-Clamps) · [Rogowski Coils](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---Rogowski-Coils) · [ATM90E32AS firmware example values](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/ATM90E32AS-firmware-example-values)

**Supporting STEM Electronic Internet of Things & Home Automation Technology for Smart Energy Monitoring**


## [YouTube Video](https://www.youtube.com/watch?v=qVG5GQhBSsg)
[![IPEM SIX YouTube Video](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/blob/main/Images/IPEM%20SIX%20-%20Splash.PNG?raw=true)](https://www.youtube.com/watch?v=qVG5GQhBSsg)



![IPEM SIX overview](Images/IPEM%20SIX%20-%20Overview.png)

![IPEM SIX board](Images/IPEM%20SIX%20Top.png)

![IPEM SIX Connections](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/blob/main/Documents/Diagrams/IPEM%20SIX%20-%20Terminal%20Connections.png)

**IPEM SIX**  is a self-contained, powerful ATM90E32 based, Smart Home and Industry Automation, Real-Time [Mains Power Energy Monitor](https://ditronix.github.io/projects/ipem-six/What-is-a-Power-Energy-Monitor.html) Board, and Kit.  No soldering required.

**IPEM SIX** C5 provides a complete energy monitoring platform:

✅ 6 Current channels for either CT Clamps or Rogowski Coil  
✅ Dual ATM90E32AS polyphase metering  
✅ Import/export detection  
✅ Per-channel energy tracking  
✅ Per-bank energy tracking  
✅ Home Assistant native integration (ESPHome)  
✅ WiFi diagnostics   
✅ Health monitoring  
✅ Configurable load alerts  
✅ OTA updates  
✅ ESP32-C5 performance platform 2.4GHz and 5GHz bands 

Designed as a professional-grade residential and small commercial energy monitoring solution.

### Top Level

* ESP32-C5
* ATM90E32AS x 2 Independent. Each ATM90E32AS has its own Xtal.
* Six x CT Clamp Inputs / Ragowski Coil
* 1, 2 and 3 Phases, Delta 3P3W, Y or Δ
* Terminal Blocks
* AC/DC Powered (Like original IPEM)
* RS485 Interface (MODBUS, DMX, DMX512 etc.)
* OPTO Output (Galvanically Isolated)
* ADC Inputs (16bit,)
* GPIO Input/Output

### ESPHome

Full integration has been provided for [IPEM SIX within Home Assistant](https://ditronix.github.io/code/Home-Assistant-Dev/YAML%20Examples/IPEM%20SIX/).

### Current Monitoring and Interfaces
A range of the mains current sensors (CT Clamps) maybe connected. This allows for **IPEM SIX** to be used for both lower current Home systems and Industrial or commercial installations.

 - The accurate **[Atmel ATM90E32AS](https://ww1.microchip.com/downloads/aemDocuments/documents/OTH/ProductDocuments/DataSheets/Atmel-46003-SE-M90E32AS-Datasheet.pdf)** is used for Enhanced Poly-Phase High-Performance Wide-Span Energy Metering, with fast SPI data communications to an Espressif **ESP32-C5 MCU**.
 - The board can **safely monitor a range of mains AC circuits**, from Single phase, Split or Dual phase (such as USA), and  Three phase 3P3W Delta. Full 50 Hz and 60 Hz.
 - An onboard accurate **16bit ADC** allows for monitoring of DC voltages up to 80V.
   
 - The **RS485** port allows interfacing to other local or remote sensors and monitors.
  
 - A **galvanically isolated OPTO output** can be used to safely connect or drive a range of external systems or devices.
   
 - Two **expansion ports**, SPI and I2C, facilitate an optional display panel, including MicroSD card.
 
 -  **MicroSD card**, for buffering or logging data.  This is mounted in the display panel.
   
 - The IPEM SIX has been designed to be compact, with an option to fit into a **DIN enclosure**, for cabinet or rack installations.

 ### Safety First
As with all our boards, safety is paramount, with AC sensing being from lower voltage inputs, through galvanically isolated mains transformers. Examples are bell transformers. This allows the IPEM SIX to fully safely function at voltages below 20V.  

## AC Monitoring
All AC Mains is safely and galvanically isolated using a low voltage transformer.  Examples are bell transformers.

### Supports AC Monitoring Around The [World](https://en.wikipedia.org/wiki/Mains_electricity_by_country)

-   **Europe and UK** which typically is 230 V @ 50 Hz
    -   With ranges around 216 V to 253 V
    
-   **USA and Canada** which typically is 120 V or 230 V @ 60 Hz
    -   With ranges around 114 V to 126 V

-   **Japan** which typically is 100 V @ 50 Hz or 60 Hz
    -   Eastern Japan is 50 Hz, and Western Japan is 60 Hz
-   **World** typically is 220V-240 V @ 50 Hz

### Where can IPEM SIX be used?

The IPEM SIX board can be used in a number of projects and installations such as:

-   Home
-   Education
-   Offices
-   Commercial
-   Factories
-   Farms
-   EV Charging
-   Smart Metering
-   Greenhouses 
-   Factories 
-   Industry  
-   Solar Farms 
-   Wind Farms 
-   Off Grid Systems


## Purchase

Buy IPEM SIX boards and complete kits directly from DitroniX. The complete kit includes a GR34 DIN enclosure and display panel. Check the eBay store for current listings.

<p align="center"><a href="https://ditronix.net/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/DitroniX%20Shop.png" alt="DitroniX Shop" width="49%"></a> <a href="https://www.ebay.co.uk/usr/ditronixuk"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/eBay%20Shop.png" alt="DitroniX eBay Store" width="49%"></a></p>

## Updates

-   26-07-29 - IPEM SIX now in stock.
-   26-07-09 - FLIX Lite for IPEM SIX uploaded.  This is a bring up application and is flashed to all boards prior to shipping.
-   26-06-20 - Added a complete IPEM SIX - [ESPHome Home Assistant Integration](https://ditronix.github.io/code/Home-Assistant-Dev/YAML%20Examples/IPEM%20SIX/).
-   26-06-17 - IPEM SIX Proto boards sucessfuly completed testing. Now in production.
-   26-06-04 - IPEM SIX design in complete and Proto board in production. Still plan for availability around end of June.
-   26-05-30 - Update: The IPEM SIX is still planned for June, although has shifted back slighty due to other projects.
-   26-04-08 - Target Manufacture June 2026
-   26-04-08 - Project Information Review
-   26-03-21 - In Beta Development 
-   26-03-20 - Project Launched

## Preliminary Information and Spec to follow 

[Feature List Comparison](https://ditronix.net/pages/compare-mains-power-energy-monitors)

### Availability

**IPEM SIX, either a SDK Board, or complete kit along with the optional Display Board and DIN enclosure, is available now, from the https://ditronix.net/ Shop

## Further information

| Project resources | Community and support |
| --- | --- |
| [Code examples](Code/) for firmware and sketches | [Discussions](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/discussions) for questions and feedback |
| [Datasheets and information](Documents/) for hardware documentation | [Issues](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/issues) for bug reports and fixes |
| [Certification](Documents/Certification/) for project and component records | [Contact DitroniX](https://ditronix.net/contact/) |
| [Project wiki](https://ditronix.github.io/projects/ipem-six/) for setup and technical guidance | [Other DitroniX projects](https://github.com/DitroniX?tab=repositories) |

[Hackster](https://www.hackster.io/DitroniX) · [X / Twitter](https://twitter.com/DitroniX) · [LinkedIn](https://www.linkedin.com/in/g8puo/) · [Support the STEM projects](https://www.buymeacoffee.com/DitroniX)

**Dave Williams · Maidstone, UK**

Electronics engineer, software developer, R&D support, RF engineering, product certification and testing, and STEM ambassador.

Tags: 	1-3 Phase, 2.4GHz, 3P3W, 5GHz, 90E32, Agriculture, ATM90E32, Board, Delta, Digital Temperature Sensor, EEPROM, Energy Monitor, ESP32-C5, Farming, Home, Home Assistant, Housing, Industry, IoT, IPEM, Mains Monitoring, MicroSD, Poly-Phase Metering, Remote Monitoring, RTC, SDK, Smart Home, Smart Industrial, Solar, Star, STEM, Thread, TMP102, UART, Wi-Fi 6, Zigbee, 2.4GHz, 5-20V DC Input, ADC, Agriculture, Bluetooth, DIN Enclosure, Display, Educational, EEPROM, ESP32-C5, IPEM SIX, Expansion Interface, Farming, Inputs, Galvanic Isolated Output, Home Assistant, I2C Interface, Industrial, IoT, JST 12W 1mm, JST 6W 1mm, JST SH, MicroSD, OLED, Opto Isolator, RadioLib, RGB WS2812, RS485, RS-485, DMX, DMX512, RTC, Solar Farm, SPI Interface, STEM, Tactile Button, Thread, Type C, User Panel, Wi-Fi, WS2811, WS2812, Zigbee, Thread

## STEM

**Supporting [STEM Learning](https://www.stem.org.uk/)**

Life is one long exciting learning curve, help others by setting the seed to knowledge.

<p align="center"><a href="https://www.stem.org.uk/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Learning.png" alt="DitroniX supporting STEM Learning" width="49%"></a> <img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Ambassadors%20Volunteer.png" alt="STEM Ambassadors Volunteer" width="49%"></p>

## Repository layout

- [Documents](Documents/): [schematics](Documents/Schematics/), [datasheets](Documents/Datasheets/), [diagrams](Documents/Diagrams/), [jumper graphics](Documents/Jumpers/), [guides](Documents/Guides/) and [certification](Documents/Certification/).
- [Images](Images/): canonical product photographs, logos and application images.
- [Code](Code/): Arduino and PlatformIO examples, with their existing firmware files.

The Wiki and documentation site use the assets in this repository. The shared documentation publisher updates the website; GitHub Desktop can pull the same source files.
