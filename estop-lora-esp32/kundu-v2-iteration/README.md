# E-Stop Transmitter: Kundu v2 Iteration

Status: untested prototype

## Overview
Self-contained handheld E-Stop transmitter. Replaces the v1 ESP32 dev board and Adafruit RFM9x breakout with bare modules on one 2-layer board.

## Hardware
- MCU: ESP32-WROOM-32E (MD1)
- Radio: RFM95W-915S2 LoRa module (U1), 915 MHz
- Power: 9 V battery (BA9VPC holder, BT1), TPS62162 buck converter (U2) to 3.3 V
- Antenna: edge-mount SMA connector (J1), routed RF trace
- Inputs: E-Stop switch (SW1), BOOT (SW2), RESET (SW3)
- Indicator: LED (D1) with 220 ohm resistor
- Programming: 4-pin header (P1)

## Layout
- 2-layer, 1.6 mm, 88 x 61 mm
- GND pours on both layers, stitched with vias
- Antenna keepout around the ESP32 antenna; ESP32 antenna overhangs the board edge
- Dedicated clearance rule for the ANT trace

## Planned tests
- Verify 3.3 V at the buck converter output before populating other parts
- Program the ESP32 over P1, confirm SPI communication with the RFM95W
- Measure antenna S11 at 915 MHz
- Measure E-Stop latency at range

