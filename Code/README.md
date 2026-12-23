# IPEM SIX | ESP32C5 ATM90E32 IoT Mains Power Energy Monitor

<!-- ditronix-code-introduction -->
Use this folder to explore the code and firmware for **IPEM SIX**. The available folders include `Arduino`, `PlatformIO`. Choose an example for your hardware, read its README, and check its dependencies and configuration before building or uploading.
<!-- /ditronix-code-introduction -->

<!-- ditronix-guide-links -->
## Find a guide

[Getting started](https://docs.ditronix.net/projects/ipem-six/ABC-of-Set-Up-and-Configuration) · [Board devices](https://docs.ditronix.net/projects/ipem-six/Board-Devices-and-Functions) · [Jumper settings](https://docs.ditronix.net/projects/ipem-six/Jumper-Configurations) · [Home Assistant](https://docs.ditronix.net/projects/ipem-six/Home-Assistant---ESPHome) · [FAQ](https://docs.ditronix.net/projects/ipem-six/FAQ) · [Board updates](https://docs.ditronix.net/projects/ipem-six/Updates) · [Discussions](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/discussions)
<!-- /ditronix-guide-links -->

## Reference documents

- [Board devices and functions](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/Board-Devices-and-Functions)
- [CT clamps](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---CT-Clamps)
- [Rogowski coils](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---Rogowski-Coils)
- [ATM90E32 register reference](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/ATM90E32-Registers)
- [ATM90E32AS firmware example values](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/ATM90E32AS-firmware-example-values)

<!-- ditronix-code-index -->
## Example index

Read the chosen example’s README, configuration and source header before building or flashing. Match its board or hardware revision, dependencies, upload port and serial settings to your setup.

### Getting started

| Example or folder | What it provides |
| --- | --- |
| [Arduino](Arduino/) | Standalone Arduino sketches. Open a sketch from its own folder and follow its board and library settings. |
| [PlatformIO](PlatformIO/) | PlatformIO projects with a platformio.ini for target board, libraries, upload and serial settings. |
<!-- /ditronix-code-index -->

## Firmware tree

```text
Code/
├── Arduino/                         Standalone peripheral examples
│   ├── ADS1115_ADC_Test/             ADS1115 ADC
│   ├── C5_Default_Port_Mapping/      Default GPIO mapping
│   ├── EEPROM_ReadOnly_Test/         EEPROM read
│   ├── EEPROM_WriteRead_Test/        EEPROM read/write
│   ├── GetMAC_Serial_Test/           MAC address
│   ├── GP14_Mixed_Mode_GPIO_Test/    Mixed-mode GPIO
│   ├── GPIO_Input_Test/              GPIO inputs
│   ├── I2C_Port_Scanner_Test/        I²C scanner
│   ├── MicroSD_Test/                 microSD
│   ├── OLED_Test/                    OLED
│   ├── OPTO_PWM_Test/                Opto PWM
│   ├── Panel_Test/                   Panel interface
│   ├── PWM_Test/                     PWM output
│   ├── RGB_LED_Test/                 RGB LED
│   ├── RS_485_Comms_RX_Test/         RS-485 receive
│   ├── RS_485_Comms_TX_Test/         RS-485 transmit
│   ├── RS-485_EN_Toggle_Test/        RS-485 enable
│   ├── TMP102_Test/                  TMP102 temperature
│   ├── User_Button_Test/             User button
│   └── WiFi_Scan_Test/               Wi-Fi scan
└── PlatformIO/
    └── FliX Lite Development Code for IPEM SIX/
```

------------


This folder contains Example Source Code.

  The purpose of the test code is to cycle through the various main functions of the board, as shown below, as part of board bring up testing.

  PlatformIO code will automatically load required libraries and configure board.   See platformio.ini for information,

  Remember!  If ESP32-C5 based:
  - Set the BOARD to ESP32-C5 DEV MODULE (or similar).
  - You may set the BAUD rate to 921600 to speed up flashing.
  - The SDK does NOT need external power to flash and will take Power from the USB 5V.
  
  This test code is OPEN SOURCE and formatted for easier viewing.  Although is is not intended for real world use, it may be freely used, or modified as needed.
  It is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.

[Project README](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor#readme)

## Further information

| Project resources | Community and support |
| --- | --- |
| [Code examples](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/tree/main/Code) for firmware and sketches | [Discussions](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/discussions) for questions and feedback |
| [Datasheets and information](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/tree/main/Documents) for hardware documentation | [Issues](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/issues) for bug reports and fixes |
| [Certification](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/tree/main/Documents/Certification) for project and component records | [Contact DitroniX](https://ditronix.net/pages/contact) |
| [Project documentation](https://ditronix.github.io/projects/ipem-six/) · [Product brochure](https://ditronix.github.io/projects/ipem-six/brochure/) | [Other DitroniX projects](https://github.com/DitroniX?tab=repositories) |

[Hackster](https://www.hackster.io/DitroniX) · [X / Twitter](https://twitter.com/DitroniX) · [LinkedIn](https://www.linkedin.com/in/g8puo/) · [Support the STEM projects](https://www.buymeacoffee.com/DitroniX)

**Dave Williams · Maidstone, UK**

Electronics engineer, software developer, R&D support, RF engineering, product certification and testing, and STEM ambassador.

## STEM

**Supporting [STEM Learning](https://www.stem.org.uk/)**

Life is one long exciting learning curve, help others by setting the seed to knowledge.

<p align="center"><a href="https://www.stem.org.uk/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Learning.png" alt="DitroniX supporting STEM Learning" width="49%"></a> <img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Ambassadors%20Volunteer.png" alt="STEM Ambassadors Volunteer" width="49%"></p>
