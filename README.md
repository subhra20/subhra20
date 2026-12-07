<h1 align="center">Subhrajit Majumder</h1>

<p align="center">
  <b>Post Graduate Senior Embedded Software Architect</b><br>
  Bootloaders · secure OTA · industrial gateways · RTOS · edge AI on STM32 and Renesas<br>
  <i>M.Tech Embedded Systems, CDAC Mohali · Granted patent in multi-axis OCT imaging · Kolkata, India</i>
</p>

<p align="center">
  <a href="https://subhra20.github.io"><img src="https://img.shields.io/badge/Portfolio-subhra20.github.io-0a7c86?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/subhrajit-majumder-260218127"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:subhrajitkpc@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://www.upwork.com/freelancers/~0128662c9844906911"><img src="https://img.shields.io/badge/Upwork-14a800?style=for-the-badge&logo=upwork&logoColor=white" alt="Upwork"></a>
  <a href="https://www.hackster.io/subhrajitkpc"><img src="https://img.shields.io/badge/Hackster.io-2C3454?style=for-the-badge&logo=hackster&logoColor=white" alt="Hackster"></a>
</p>

---

## About

Four years of production firmware for defence radios, eye scanners, battery packs and factory floors, all built to keep working long after I've left the room.

I design **fail-safe bootloaders, secure over-the-air updates, industrial gateways and RTOS systems**, and I write down the spec, the audit and the root cause, not only the patch.

- 🏭 **Now:** industrial dataloggers and gateway development, industrial smart sensors at M. B. Control & Systems, Kolkata
- 🚀 **Shipped (Mar 2026):** an end-to-end FOTA platform with a dual-bank bootloader, rollback and AES-256 encrypted payloads
- 📜 **Patent granted (Feb 2026):** *An ArMAC based system and method thereof*, No. 202441061476
- 🧪 **On my bench:** STM32N6 edge vision and audio DSP pipelines on the Neural-ART NPU
- 🤝 **Open to:** senior and lead embedded roles (Kolkata, hybrid or remote), research collaborations, and freelance work via [Upwork](https://www.upwork.com/freelancers/~0128662c9844906911)

---

## Selected work

| Project | What it does | Stack |
|---|---|---|
| **Modbus RTU ⇄ TCP converter with gateway support** | Bidirectional RTU-to-TCP and TCP-to-RTU bridge for RS-232, RS-485 and SDI-12 field devices, with unit-ID routing and a table-driven embedded web UI | Renesas FSP · ThreadX · NetX Duo |
| **BLE sensor and power gateway** | Battery-powered gateway polling RS-485 Modbus sensors and streaming live data to a mobile app over a custom BLE JSON protocol | STM32WBA · ThreadX · BLE · USB-PD |
| **FOTA bootloader and secure OTA** | Dual-bank A/B flash with CRC checks and automatic rollback, REST command channel, AES-256 payloads | Renesas RA/RX · ThreadX · AES-256 |
| **[TetraGate](https://github.com/subhra20/TetraGate)** | Four-channel LoRa gateway, one radio per SPI bus and FreeRTOS task, AES-128-CMAC authenticated nodes, touch UI and browser console | STM32F429 · FreeRTOS · LoRa |
| **[STM32 LoRa library for RFM9xW](https://github.com/subhra20/STM32-LoRa-Firmware-for-RFM9XW-Multi-Channel-Gateway-Support)** | Lightweight HAL driver exposing every LoRa parameter, tested on F407, F429ZI and G030 | STM32 HAL · C |
| **5G OCT imaging and eye tracking** | Hardware and firmware lead for an ophthalmic OCT device: 4-axis motor control, IR eye tracking, 5G offload (the work behind the patent) | Motion control · IR · 5G |
| **16-cell 48 V battery management** | Cell balancing, SoC estimation, multi-level fault protection and an LVGL Wi-Fi dashboard | BMS · LVGL |
| **6-channel defence LoRa cluster** | RTOS-based parallel LoRa gateway for border surveillance with adaptive channel allocation | RTOS · LoRa |
| **AIoT plant disease detection** | Edge-AI crop disease detection driving precision spray actuators | Jetson · computer vision |

More detail, diagrams and bench data: **[subhra20.github.io](https://subhra20.github.io)**

---

## Toolbench

| | |
|---|---|
| **Languages** | Embedded C, C++ |
| **MCUs** | STM32 (N6, WBA, F4, G0), Renesas RA/RX, ESP32 |
| **RTOS** | Azure RTOS / ThreadX, NetX Duo, FileX, USBX, FreeRTOS |
| **Protocols** | Modbus RTU/TCP, RS-232/485, SDI-12, BLE, LoRa, CAN, SPI, I²C |
| **Security** | AES-256, AES-CMAC, CRC-32, secure boot, OTA authentication |
| **Memory** | Data flash, NOR/QSPI, EEPROM, wear-levelling, dual-bank layouts |
| **Edge AI & DSP** | Neural-ART NPU, CMSIS-DSP, Helium, NVIDIA Jetson |
| **Toolchains** | Renesas e2 studio, STM32CubeIDE, Keil MDK, LVGL, Git |

---

## Research

- 📜 **Patent** · *An ArMAC based system and method thereof*, No. 202441061476, granted 20 Feb 2026
- 📄 *Smart Watertap Control System*, IJAEM, Vol. 3, Issue 7, 2021
- 📄 *Wise Chatbot Based on AI*, IJSRED, Vol. 4, Issue 4, 2021
- ✍️ [Unlocking the power of W25Q flash memory: a firmware deep dive](https://www.linkedin.com/pulse/unlocking-power-w25q-flash-memory-deep-dive-firmware-majumder-knhhc/)

## Education

- **M.Tech, Embedded Systems**, CDAC Mohali (MeitY, Govt. of India), 2020–2022
- **B.Tech, Electronics & Communication**, St. Thomas College of Engineering & Technology, Kolkata, 2017–2020
- **Diploma, Electronics & Telecommunication**, Kingston Polytechnic College, Kolkata, 2014–2017

---

<p align="center">
  📫 <a href="mailto:subhrajitkpc@gmail.com">subhrajitkpc@gmail.com</a> · <a href="https://www.linkedin.com/in/subhrajit-majumder-260218127">LinkedIn</a> · <a href="https://subhra20.github.io">Portfolio</a>
</p>
