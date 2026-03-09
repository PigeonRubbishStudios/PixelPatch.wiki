# WLED DMX Box

A compact, configurable lighting controller built on **WLED** with a custom **DMX Display usermod**, designed to provide a simple and reliable way to drive addressable LED pixel fixtures via DMX.  
The box offers an intuitive front-panel interface, real-time DMX feedback, and compatibility with a wide range of WS281x / SK6812 LED strips and pixel-based scenic elements.

> Photos of the control box will be added here once available.

---

## Summary

The **WLED DMX Box** is a small-form lighting controller that bridges DMX and WLED, giving you:

- Real-time display of DMX universe and address  
- Automatic network info overlays during setup  
- Sleep mode to conserve power on battery
- One-button access to network information  
- Full WLED feature set for pixel effects and presets
- Wireless DMX Programmability
- Compatibility with virtually any addressable LED strip or fixture  

---

## What This Repo Contains

- **Firmware**
  - WLED source with the custom DMX Display usermod  
  - Configuration examples and presets

- **Hardware Documentation**
  - Wiring diagrams  
  - Assembly notes  
  - Supported display types and pin mapping  

- **Usage Documentation**
  - Setup instructions  
  - Performance usage guide  
  - Troubleshooting section  

---

## Design Philosophy

The **WLED DMX Box** was originally created as a simple, reliable pixel controller for the switchboard lighting in a production of **_The Hello Girls_**.  
Those fixtures required a compact, inexpensive solution that allowed the lighting designer to program and control each pixel from the lighting console via DMX, as well as wireless connectivity to both power and DMX.

- **Low-Cost Construction**  
  Use inexpensive, widely available components.

- **Quick Readability**  
  Clear OLED readout for DMX address + universe in low-light environments.

- **Flexibility**  
  Should work with *any* addressable LED strip or pixel-based lighting prop.

- **Modularity**  
  Built as a WLED usermod so behavior can evolve without rewriting the system.

---

## Quick Links

- [Hardware Overview](Hardware-Overview)  
- [Wiring & Assembly](Wiring-&-Assembly)  
- [Firmware Overview](Firmware-Overview)  
- [Flashing the Firmware](Flashing-the-Firmware)  
- [Initial Setup & Configuration](Initial-Setup-&-Configuration)  
- [Performance Usage](Performance-Usage)  
- [Troubleshooting](Troubleshooting)  
- [Developer Notes](Developer-Notes)  

---
