<!-- Please do not change this logo with link -->

<a target="_blank" href="https://www.microchip.com/" id="top-of-page">
   <picture>
      <source media="(prefers-color-scheme: light)" srcset="images/mchp_logo_light.png" width="350">
      <source media="(prefers-color-scheme: dark)" srcset="images/mchp_logo_dark.png" width="350">
      <img alt="Microchip Technologies Inc." src="https://www.microchip.com/content/experience-fragments/mchp/en_us/site/header/master/_jcr_content/root/responsivegrid/header/logo.coreimg.100.300.png/1605828081463/microchip.png">
   </picture>
</a>

# Self-Capacitance Touch Sensors Example Using QT7 Xplained Pro and PIC18F56Q71 Curiosity Nano

This example showcases a self-capacitance touch application using the PIC18F56Q71 Curiosity Nano board in combination with the QT7 Xplained Pro extension board. The project offers user feedback for touch events either through the on-board LEDs on the QT7 XPRO or by displaying data on a PC using MPLAB® Data Visualizer over USB.

## Related Documentation

- [PIC18F56Q71 Curiosity Nano Hardware User Guide](https://ww1.microchip.com/downloads/aemDocuments/documents/MCU08/ProductDocuments/UserGuides/PIC18F56Q71-CuriosityNano-HW-UG-DS50003481.pdf)
- [QT7 Xplained Pro User's Guide](https://ww1.microchip.com/downloads/aemDocuments/documents/OTH/ProductDocuments/UserGuides/QT7XplainedProUserGuide50002725A.pdf)

## Software Used

- [MPLAB® X IDE v6.25.0](https://www.microchip.com/en-us/development-tools-tools-and-software/mplab-x-ide) or newer
- [MPLAB® XC8 v3.0.0](https://www.microchip.com/en-us/tools-resources/develop/mplab-xc-compilers/xc8) or newer
- [MPLAB® Code Configurator (MCC) v5.6.2](https://www.microchip.com/mplab/mplab-code-configurator) or newer
- [Microchip PIC18F-Q Series Device Support v1.28.451](https://packs.download.microchip.com/) or newer

## Hardware Used

- [PIC18F56Q71 Curiosity Nano Evaluation Kit](https://www.microchip.com/en-us/development-tool/ev01g21a)
- [Curiosity Nano Touch Adapter](https://www.microchip.com/en-us/development-tool/ac80t88a)
- [QT7 Xplained Pro Extension Kit](https://www.microchip.com/en-us/development-tool/ATQT7-XPRO)
- Type-B Micro USB cable

## Setup

The PIC18F56Q71 Curiosity Nano is mounted on the Curiosity Nano Touch Adapter which has two extension headers. The QT7 Xplained Pro is connected to the extension header 1, as shown below.

<br>![pic18f56q71_qt7](images/pic18f56q71_qt7.jpg)<br>

## Operation

Once the setup is ready, open the application project in IDE, build the project and program the target board. Button and slider touch events are indicated by LEDs on the QT7 XPRO and can be monitored in the MPLAB Data Visualizer.

### Other Features

- The project supports unidirectional tuning

### Monitoring Touch Data in MPLAB Data Visualizer 

Configure the COM port:
   - Select Auto-configure in __Variable Streamers__ tab
   - Select the correct COM port in source
   - Configuration files are stored as part of the project source files
   - In Auto-configure options, browse the `pic18f56q71-curiosity-nano-qt7-mplab-mcc.X/mcc_generated_files/touch/datastreamer/` project folder and click _Select Folder_
   - Update the Baud Rate to 115200 in the COM settings
   - Start streaming for COM data

For more detailed procedure for Data Visualization, refer to the [Visualize Touch Data Using MPLAB® Data Visualizer](https://onlinedocs.microchip.com/oxy/GUID-1B9D4635-2151-4E5D-9BFB-EE9E513397AC-en-US-13/GUID-8F2641B0-4039-483B-9BE6-5141EE667743.html).

### Known Issues
None.

## Summary

This example project showcases how to interface the QT7 Self-Capacitance extension header with the PIC18F56Q71 microcontroller. It leverages the Analog-to-Digital Converter (ADC) in Capacitive Voltage Divider (CVD) mode to enable touch sensing and supports Universal Asynchronous Receiver and Transmitter (UART) communication on the PIC18F56Q71. The application detects touch inputs from the self-capacitance buttons and slider on the QT7 XPRO board. When a touch is registered, the corresponding LED for each button or slider position lights up. Additional touch parameters can be monitored in MPLAB Data Visualizer using the provided datastreamer files.
