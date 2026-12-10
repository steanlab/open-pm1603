# Open1603: Polimaster PM1603 IrDA Protocol & Web Companion

Open1603 provides an open IrDA protocol specification and a standalone browser-based WebUSB application for reading data and configuring the Polimaster PM1603 radiation dosimeter watch. For a detailed hardware overview of Polimaster dosimeter watches and their infrared communication history, see the original Russian review article on [Habr](https://habr.com/ru/articles/467661/).

## Why This Project Exists

Polimaster designed the PM1603 in a sealed IP6x watch enclosure with no wired ports. While the earliest revision used a proprietary IR interface, subsequent PM1603 revisions adopted standard IrDA before newer Polimaster products transitioned to Bluetooth Low Energy.

Using the official legacy desktop software (Personal Dose Tracker) on modern systems introduces several practical barriers:

| Limitation in Legacy Software | Impact on Users |
| :--- | :--- |
| Windows-only .NET 4.0 desktop architecture | No native support for Android, Linux, or macOS |
| Mandatory MySQL Server and `rdt` database setup | Requires installing and configuring a local SQL server with `admin` credentials even for quick threshold or clock adjustments |
| Legacy `AF_IRDA` kernel dependency | Microsoft removed or hid built-in IrDA support in modern Windows 10 and 11 builds, often forcing users onto Windows 7 virtual machines |
| Scarce recommended hardware | Official support recommends the discontinued ACTiSYS ACT-IR4002US adapter |
| Bloated multi-device bundle | Ships heavy reporting frameworks and drivers for unrelated models just to manage one watch |

Open1603 solves this by documenting the PM1603 binary protocol in [PROTOCOL.md](PROTOCOL.md) and providing a single-file `index.html` WebUSB tool that runs directly in Chrome on Android (via USB-OTG) or desktop browsers.

## Live Web App (GitHub Pages)

Open the hosted `index.html` page in Chrome on Android with a USB-OTG cable or in desktop Chrome/Edge. Because the app talks directly to hardware USB registers via **WebUSB**, it specifically targets **SigmaTel STIr4200** USB-to-IrDA bridges (`VID: 0x066F`, `PID: 0x4200`, such as the `WBT-3052 Rev:2`). Android Chrome accesses the bridge directly without extra drivers, while Windows requires binding the adapter to `WinUSB`.

## Watch Pairing Instructions

Press the left `MODE` button repeatedly until the watch enters PC IR exchange mode, then briefly press the right `SET` button to enable the IR transceiver. Place the watch IR window 5 to 15 cm in front of the IrDA adapter. The watch exits IR standby automatically after roughly one minute of inactivity, or you can hold the left `MODE` button to exit manually.

## Compatible IrDA Hardware

PM1603 watches communicate over standard IrDA SIR (9600 bps XID discovery, negotiating up to 115.2 kbps) using IrLMP and TinyTP without IrCOMM. Adapters built around the chipsets below offer reliable IrDA 1.3 and Linux support (and also work with Polar watches and trackers).

| Interface | Chipset | Known Compatible Adapters |
| :--- | :--- | :--- |
| USB to IrDA | KC Technologies IRXpress KC82C180 | Tekram iRmate IR-410U, ACTiSYS ACT-IR200U |
| USB to IrDA | Sigmatel STIr4116 / STIr4200 / STIr4210 / STIr4220 | Deltron U2 IrDA, ACTiSYS ACT-IR2000UL, ACT-IR4000US, ACT-IR4002US, ACT-IR4010U, ACT-IR4020U |
| USB to IrDA | Moschip MCS7780 / MCS7781 / MCS7784 | ACTiSYS MosChip FR01U |
| RS232 to IrDA | HP HSDL-7000, Vishay TOIM3232 / TOIM4232, ACTiSYS ACT IR220VACF | ACTiSYS ACT-IR220L+ |

Avoid inexpensive microcontroller-based USB-IrDA clones built around `Cypress CY7C63723`, `WD969`, or `KS969` chips, which fail SIR timing requirements or lack stable drivers. Fake dongles can often be recognized visually by a sparse PCB carrying only a generic microcontroller, a crystal oscillator, and an IR receiver. Note that the Linux kernel removed built-in `AF_IRDA` sockets in kernel 4.17, so modern Linux and embedded setups require a userspace IrDA stack or a microcontroller implementation.

## Embedded and Flipper Zero Integration

Consumer IR receivers (38 kHz demodulators such as the `TSOP-75338TR` inside the Flipper Zero) cannot receive unmodulated IrDA pulses. Microcontroller projects require an IrDA SIR physical transceiver such as a Vishay `TFBS4711` or `TFDU4101` paired with an IrDA SIR UART ENDEC (for example, `USART1` on the Flipper Zero STM32WB55 via GPIO pins 13 and 14) and a software IrLAP, IrLMP, IAS, and TinyTP stack.

## Features Supported by the Web App

| Category | Capabilities |
| :--- | :--- |
| Live Telemetry | Serial number, manufacturing date, firmware ID, battery percentage and ADC thresholds, accumulated dose, dose rate, and local/UTC clock sync |
| Configuration | Display units (`mSv` or `mR`), two dose rate thresholds, two dose thresholds, audible alarms, watch button dose-reset lock, and watch menu screen visibility |
| Sub-Display & History | DER and DE sub-menu options, logging interval (1 to 1440 min), cyclic vs. linear buffer mode, full 1000-record download, rate chart, CSV export, and dose/history reset |

## Disclaimer

This project is an independent community tool provided for educational and interoperability purposes. It is not certified for life-safety or regulatory radiation protection applications. Always verify critical alarm thresholds and watch configuration directly on the device screen.
