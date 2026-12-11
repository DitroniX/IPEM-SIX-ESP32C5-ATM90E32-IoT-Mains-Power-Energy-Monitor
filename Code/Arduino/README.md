# IPEM SIX | ESP32C5 ATM90E32 IoT Mains Power Energy Monitor

<!-- ditronix-code-index -->
## Example index

Open the selected sketch from its own folder in Arduino IDE. Use the board, libraries and serial settings specified in the sketch or its own README, then select the board and port before uploading.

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
  - Set the BOARD to ESP32-C5 DEV MODULE (or similar).
  - You may set the BAUD rate to 921600 to speed up flashing.
  - The SDK does NOT need external power to flash and will take Power from the USB 5V.
  
  This test code is OPEN SOURCE and formatted for easier viewing.  Although is is not intended for real world use, it may be freely used, or modified as needed.
  It is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.

## **Further Information**

Additional information, and other technical details on this project, may be found in the related repository pages.

**Repository Folders**

 - **Code** *(Code examples for Arduino  IDE, Raspberry Pi and PlatformIO)*
 -  **Datasheets and Information** *(Component Datasheets, Schematics, Board Layouts, Photos, Technical Documentation)*
 - **Certification** *(Related Repository Project or Part, Certification Information)*

**Repository Tabs**

 - **Wiki** *(Related Repository Wiki pages and Technical User Information)*
 - **Discussions** *(Related Repository User Discussion Forum)*
 - **Issues** *(Related Repository Technical Issues and Fixes)*

***

We value our Customers, Users of our designs and STEM Communities, all over the World . Should you have any other questions, or feedback to share to others, please feel free to:

* Visit the related [Project](https://github.com/DitroniX?tab=repositories) *plus the related* **Discussions** and **Wiki** Pages.  See tab in each separate repository.
* **Project Community Information** can be found at https://www.hackster.io/DitroniX
* [DitroniX.net Website - Contact Us](https://ditronix.net/contact/)
* **Twitter**: [https://twitter.com/DitroniX](https://twitter.com/DitroniX)
* [Supporting the STEM Projects - BuyMeACoffee](https://www.buymeacoffee.com/DitroniX)
*  **LinkedIN**: [https://www.linkedin.com/in/g8puo/](https://www.linkedin.com/in/g8puo/)

***Dave Williams, Maidstone, UK.***

Electronics Engineer | Software Developer | R&D Support | RF Engineering | Product Certification and Testing | STEM Ambassador

## STEM

**Supporting [STEM Learning](https://www.stem.org.uk/)**

Life is one long exciting learning curve, help others by setting the seed to knowledge.

![DitroniX Supporting STEM](https://hackster.imgix.net/uploads/attachments/1606838/stem_ambassador_-_100_volunteer_badge_edxfxlrfbc1_bjdqharfoe1_xbqi2KUcri.png?auto=compress%2Cformat&w=540&fit=max)
