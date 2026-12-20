## Getting started

Open an example from this folder, read its local README and source configuration, select the matching board and port, install the required libraries, and upload using the documented serial settings.

# IPEM SIX | ESP32C5 ATM90E32 IoT Mains Power Energy Monitor

## Reference documents

- [Board devices and functions](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/Board-Devices-and-Functions)
- [CT clamps](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---CT-Clamps)
- [Rogowski coils](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---Rogowski-Coils)
- [ATM90E32 register reference](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/ATM90E32-Registers)
- [ATM90E32AS firmware example values](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/ATM90E32AS-firmware-example-values)

<!-- ditronix-code-index -->
## Example index

**Arduino IDE board** · Select **ESP32C5 Dev Module** under **Tools → Board → ESP32 Arduino**. Open the example sketch and select the connected port.

### Getting started

| Example or folder | What it provides |
| --- | --- |
| [C5 Default Port Mapping](C5_Default_Port_Mapping/) | Open the default ESP32-C5 serial console and confirm it prints the startup message. |
| [GetMAC Serial Test](GetMAC_Serial_Test/) | Print the Wi-Fi MAC address and ESP chip identifier on the serial console. |

### Inputs, outputs and I²C peripherals

| Example or folder | What it provides |
| --- | --- |
| [ADS1115 ADC Test](ADS1115_ADC_Test/) | Read the four ADS1115 channels and print the calculated and scaled voltages. |
| [EEPROM ReadOnly Test](EEPROM_ReadOnly_Test/) | Read stored EEPROM data and write to address 10 for timing, despite the ReadOnly name. |
| [EEPROM WriteRead Test](EEPROM_WriteRead_Test/) | Exercise EEPROM access. Check the sketch for writes before running on a board with saved settings. |
| [GP14 Mixed Mode GPIO Test](GP14_Mixed_Mode_GPIO_Test/) | Exercise a GPIO as both an input and an output. |
| [GPIO Input Test](GPIO_Input_Test/) | Read and report input states against the test setup. |
| [I2C Port Scanner Test](I2C_Port_Scanner_Test/) | List addresses that acknowledge on the I²C bus. |
| [OPTO PWM Test](OPTO_PWM_Test/) | Drive the opto-isolated output with a PWM test signal. |
| [PWM Test](PWM_Test/) | Drive the configured PWM output and observe its response. |
| [RGB LED Test](RGB_LED_Test/) | Exercise the addressable RGB LED output. |
| [TMP102 Test](TMP102_Test/) | Read temperature from the TMP102 sensor. |
| [User Button Test](User_Button_Test/) | Observe the user-button input and its reported state. |

### Communications

| Example or folder | What it provides |
| --- | --- |
| [RS-485 EN Toggle Test](RS-485_EN_Toggle_Test/) | Toggle the RS-485 transceiver direction pin for a bench check. |
| [RS 485 Comms RX Test](RS_485_Comms_RX_Test/) | Listen for RS-485 traffic at 9600 baud, 8N1 and report incoming data on the serial console. |
| [RS 485 Comms TX Test](RS_485_Comms_TX_Test/) | Send the IPEM SIX test message at 9600 baud, 8N1 to a receiving device. |
| [WiFi Scan Test](WiFi_Scan_Test/) | Scan for nearby Wi-Fi networks and report them to serial. |

### Display and storage

| Example or folder | What it provides |
| --- | --- |
| [MicroSD Test](MicroSD_Test/) | Exercise microSD file operations. Use a test card for write tests. |
| [OLED Test](OLED_Test/) | Exercise the OLED display and verify the output shown. |
| [Panel Test](Panel_Test/) | Check the display panel and its controls. |
<!-- /ditronix-code-index -->

------------

This folder contains Example Source Code.

  The purpose of the test code is to cycle through the various main functions of the board, as shown below, as part of board bring up testing.

  PlatformIO code will automatically load required libraries and configure board.   See platformio.ini for information,

  Remember!  If ESP32-C5 based:
  - You may set the BAUD rate to 921600 to speed up flashing.
  - The SDK does NOT need external power to flash and will take Power from the USB 5V.
  
  This test code is OPEN SOURCE and formatted for easier viewing.  Although is is not intended for real world use, it may be freely used, or modified as needed.
  It is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.

[Project README](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor#readme)

## Further information

| Project resources | Community and support |
| --- | --- |
| [Code examples](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/tree/main/Code) for firmware and sketches | [Discussions](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/discussions) for questions and feedback |
| [Datasheets and information](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/tree/main/Datasheets%20and%20Information) for hardware documentation | [Issues](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/issues) for bug reports and fixes |
| [Certification](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/tree/main/Certification) for project and component records | [Contact DitroniX](https://ditronix.net/pages/contact) |
| [Project documentation](https://ditronix.github.io/projects/ipem-six/) · [Product brochure](https://ditronix.github.io/projects/ipem-six/brochure/) | [Other DitroniX projects](https://github.com/DitroniX?tab=repositories) |

[Hackster](https://www.hackster.io/DitroniX) · [X / Twitter](https://twitter.com/DitroniX) · [LinkedIn](https://www.linkedin.com/in/g8puo/) · [Support the STEM projects](https://www.buymeacoffee.com/DitroniX)

**Dave Williams · Maidstone, UK**

Electronics engineer, software developer, R&D support, RF engineering, product certification and testing, and STEM ambassador.

## STEM

**Supporting [STEM Learning](https://www.stem.org.uk/)**

Life is one long exciting learning curve, help others by setting the seed to knowledge.

<p align="center"><a href="https://www.stem.org.uk/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Learning.png" alt="DitroniX supporting STEM Learning" width="49%"></a> <img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Ambassadors%20Volunteer.png" alt="STEM Ambassadors Volunteer" width="49%"></p>
