# TP-LINK TP-PA7017 AV1000 Gigabit Powerline Wi-Fi Adapter — Hardware & Network Analysis

## Overview

This is a writeup for a 1 day sideproject I wanted to embark on. I'm fairly happy with the progress and will continue this in the coming weeks.
This readme documents the initial steps toward reverse engineering a consumer-grade AV1000 Dual-Band Wi-Fi adapter. The primary objectives are:

* Identify and map hardware components for potential firmware extraction.

* Analyze the device’s network traffic and behavior to identify potential vulnerabilities.

* Explore both hardware-based and software based exploitation techniques.

* **Important Note: The firmware is available online but I am operating as if it is not.**

## Hardware Reconnaissance

### Initial Disassembly

* The device housing had no visible seam or latch, requiring exploratory disassembly.![IMG_20250809_160835634](https://github.com/user-attachments/assets/4752650d-3ab6-4d9a-9e12-b19d0054eea0)


* During the first attempt, the process was destructive and rendered the board of one adapter non-functional.![IMG_20250809_182847598](https://github.com/user-attachments/assets/3b33bf98-6bc2-47c0-95c7-7602c0c9cb04)


* Lessons learned will allow for a non-destructive opening in subsequent attempts.![IMG_20250809_183222511](https://github.com/user-attachments/assets/f1c6ed47-7cfd-47d3-b454-0adb1be8339e)


Radio Band Assumptions
* Manufacturer specifications indicate: AC750 Dual Band (5 GHz & 2.4 GHz).
* Other devices in the same category may operate on Wi-Fi 6E bands, but this model follows the standard Wi-Fi 5 dual-band profile.

Components Identified

    Network Chip: Broadcom BCM60350KRFBG

    Transformer: HST-18001 

### UART Discovery

Located a suspected UART port (unlabeled) with four pins:![IMG_20250809_184439922 - Painted](https://github.com/user-attachments/assets/1821a085-4eec-4904-893e-f702f1077263)


* Pin 1 (closest to edge): Likely VCC
* Pin 2: Likely GND
* Pins 3 & 4: Presumed TX/RX lines

Continuity testing was used to map these assumptions.

Next step: use a second unit to access these pins non-destructively and attempt firmware extraction.

### Planned Hardware Approach:

Acquire a third identical adapter.
Perform a non-destructive opening to preserve functionality.
Connect to the suspected UART interface using a USB-to-UART adapter.
Attempt to dump firmware for static analysis and reverse engineering.

## Non-Physical / Network-Based Approach (Priority First)

Packet Observation

* Capture traffic on both ends of the device (Computer → Adapter → Adapter → Router) to inspect behavior.

* Special focus on detecting 802.1Q / VLAN tagging and whether tagging is handled internally by the adapters.

Potential Network Exploits to Investigate

* Forced disconnects

* Forced reroutes

* ARP poisoning 

Active Fuzzing

* Use Scapy or similar tools to fuzz headers, protocol fields, and packet structures.

* Analyze device stability and behavior under malformed or unexpected traffic.

Firmware Analysis (if obtained)

Reverse engineer the firmware to: 

  * Understand exact packet handling logic.

  * Identify potential vulnerabilities in packet parsing or stack processing.

  * Locate functions that handle VLAN tagging, routing, and ARP responses.


## Lessons Learned

* The first disassembly attempt was destructive, but it revealed pinout and chip information.

* The main chipset primarily acts as a packet handler — suggesting that a network-layer attack may be promising.

* Future work will prioritize traffic manipulation and protocol fuzzing before investing further in physical firmware extraction. 

## Next Steps

* Perform a controlled, non-destructive hardware teardown on a new unit.
* Attempt UART-based firmware extraction.
* Begin packet capture and analysis for VLAN and ARP behavior.
* Develop and run Scapy-based fuzzing campaigns targeting protocol handling.
* If firmware is obtained, conduct static reverse engineering for deeper insight.
