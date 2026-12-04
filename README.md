# Smart Collar — BLE Posture Wearable (nRF52832)

> **Portfolio showcase.** This repository describes the system and my role in it. The firmware is proprietary to ThingsLinker, so no source code is published here.

## Overview
A coin-cell-powered BLE wearable that monitors posture and alerts the wearer when they slouch. It is built on the Nordic **nRF52832** with **Zephyr RTOS / nRF Connect SDK**.

## My Role
I wrote the TL_Beacon wearable firmware and led bring-up of the new custom smart-collar PCB.

## System Architecture

```mermaid
flowchart LR
    ACC[LIS2DH12<br/>accelerometer] --> FW
    subgraph SoC["nRF52832 · Zephyr / NCS"]
        FW[Posture detection]
        BLE[BLE stack]
        OTA[BLE OTA DFU]
    end
    FW --> ALERT[Slouch alert]
    FW --> BLE
    BLE <--> APP[BLE central device]
    APP -- firmware update --> OTA
    BAT[CR2032 coin cell] --- SoC
```

## Key Features
- **Posture and slouch detection** from LIS2DH12 accelerometer data.
- **BLE connectivity** to a central device.
- **BLE OTA firmware updates**, so devices are updated in the field without cables.
- **Ultra-low-power design** that runs on a CR2032 coin cell.
- **Custom PCB bring-up**, debugged with a SEGGER J-Link.

## Tech Stack
nRF52832 · Zephyr RTOS · nRF Connect SDK · BLE / OTA DFU · LIS2DH12 · SEGGER J-Link

---
*© ThingsLinker. Shared for portfolio purposes only.*
