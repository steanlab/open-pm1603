# Polimaster PM1603 IrDA Interface & Web Companion

This repository provides an open IrDA protocol reference and a standalone browser-based WebUSB application for configuring and reading data from the Polimaster PM1603 radiation dosimeter watch.

## Live Web App (GitHub Pages)

Open the hosted `index.html` page in Chrome on Android (via USB-OTG) or desktop Chrome/Edge to manage the watch without installing native software. Because the web app communicates over **WebUSB** using direct vendor register access, it is built specifically for USB-to-IrDA bridges based on the **SigmaTel STIr4200** chipset (`VID: 0x066F`, `PID: 0x4200`, such as the `WBT-3052 Rev:2`).

On Windows, WebUSB requires the adapter to be bound to the `WinUSB` driver, whereas Android Chrome accesses the USB device directly without extra drivers. For developers building native desktop, Linux, or microcontroller clients, full byte-level protocol details are documented in [PROTOCOL.md](PROTOCOL.md).

## Watch Pairing Instructions

Press the left `MODE` button repeatedly until the watch selects PC IR exchange mode, then briefly press the right `SET` button to activate the IR transceiver. Position the watch IR window 5 to 15 cm in front of the IrDA adapter. The watch automatically leaves IR standby after roughly one minute of inactivity, or you can hold the left `MODE` button to exit manually.

## Compatible IrDA Hardware

Polimaster PM1603 watches use standard IrDA SIR (9600 bps XID discovery, negotiating up to 115.2 kbps) over IrLMP and TinyTP without IrCOMM. Recommended adapters with reliable IrDA 1.3 and Linux support include the chipsets below (which also work with Polar watches and trackers).

| Interface | Chipset | Known Compatible Adapters |
| :--- | :--- | :--- |
| USB to IrDA | KC Technologies IRXpress KC82C180 | Tekram iRmate IR-410U, ACTiSYS ACT-IR200U |
| USB to IrDA | Sigmatel STIr4116 / STIr4200 / STIr4210 / STIr4220 | Deltron U2 IrDA, ACTiSYS ACT-IR2000UL, ACT-IR4000US, ACT-IR4002US, ACT-IR4010U, ACT-IR4020U |
| USB to IrDA | Moschip MCS7780 / MCS7781 / MCS7784 | ACTiSYS MosChip FR01U |
| RS232 to IrDA | HP HSDL-7000, Vishay TOIM3232 / TOIM4232, ACTiSYS ACT IR220VACF | ACTiSYS ACT-IR220L+ |

Avoid generic microcontroller-based USB-IrDA clones using `Cypress CY7C63723`, `WD969`, or `KS969` chips, which frequently fail timing requirements or lack stable drivers. Fake dongles can often be recognized by a sparse PCB carrying only a generic MCU, a crystal oscillator, and an IR receiver. Note also that the Linux kernel removed built-in `AF_IRDA` sockets in kernel 4.17, so modern Linux and embedded projects need either a userspace IrDA stack or a microcontroller implementation.

## Embedded and Flipper Zero Notes

Standard Consumer IR receivers (38 kHz CIR demodulators such as `TSOP-75338TR` inside the Flipper Zero) cannot detect unmodulated IrDA pulses. Embedded integrations require a true IrDA SIR physical transceiver such as a Vishay `TFBS4711` or `TFDU4101` paired with an IrDA SIR UART ENDEC (for example, `USART1` on the Flipper Zero STM32WB55 via GPIO pins 13 and 14) and a software IrLAP, IrLMP, IAS, and TinyTP stack.

## Features Supported by the Web App

| Category | Capabilities |
| :--- | :--- |
| Live Telemetry | Serial number, manufacturing date, firmware ID, battery percentage and ADC diagnostics, accumulated dose, dose rate, and UTC/local clock sync |
| Configuration | Display units (`mSv` or `mR`), two dose rate thresholds, two dose thresholds, audible alarms, watch button dose-reset lock, and watch menu screen visibility |
| Sub-Display & History | DER and DE sub-menu options, logging interval (1 to 1440 min), cyclic vs. linear buffer selection, full 1000-record download, rate chart, CSV export, and history/dose reset |
