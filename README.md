# Marauder C5 — BLE Web Control

A single-page **Web Bluetooth** control panel for an ESP32-C5 running
[ESP32 Marauder](https://github.com/justcallmekoko/ESP32Marauder) with the BLE
control firmware (Nordic UART Service). It drives the Marauder serial CLI over
Bluetooth, so the device needs only power — no USB, no Wi-Fi.

## Use it

1. Power the ESP32-C5 (e.g. a power bank). It advertises as **Marauder-C5**.
2. Open this page in **Chrome or Edge** (desktop, or Android). *(iOS/Safari has
   no Web Bluetooth.)*
3. Tap **Connect** and choose the device.
4. Type a command or use the buttons. Try `help`.

Hosting it on GitHub Pages gives an HTTPS link you can open on a phone and
**Add to Home screen** for offline, PC-free use.

## Notes
- Launching a **Wi-Fi** scan/attack keeps the BLE link up.
- Launching a **BLE** feature (blespam/findmy/sniffbt) briefly drops the link;
  it reconnects automatically when that op ends.
