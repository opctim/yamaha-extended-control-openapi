# Yamaha Extended Control (Unofficial OpenAPI Specification)

This repository contains an **unofficial OpenAPI 3.0 specification** for the Yamaha Extended Control (YXC) API, used by Yamaha MusicCast-enabled devices (AV receivers, wireless speakers, soundbars, and more).

The YXC API allows developers to integrate with Yamaha devices over Ethernet or Wi-Fi, enabling control of power, volume, inputs, sound programs, network settings, Bluetooth, AirPlay, and more.

⚠️ **Disclaimer**: This project is **not affiliated with or endorsed by Yamaha**. It is based on publicly available information and reverse-engineering efforts. Use at your own risk.

---

## Features

- 📡 **Device Information**
  - Query model, firmware version, serial number, and supported features.
- 🔊 **Zone Control**
  - Manage power, volume, mute, inputs, and DSP sound programs for each zone (`main`, `zone2`, `zone3`, `...`).
- 🎛 **Audio Settings**
  - Adjust EQ, tone control, bass extension, dialogue lift, subwoofer level, and more.
- 📻 **Tuner**
  - Access AM/FM/DAB playback info and presets.
- 💿 **Network & USB / CD**
  - Control playback from USB storage or network sources.
- ⏰ **Clock & Timers**
  - Set system time, sleep timers, and alarms.
- 📲 **Distribution (Link)**
  - Manage MusicCast device linking for multi-room audio.
- 🔌 **Network & Connectivity**
  - Configure wired/wireless LAN, Bluetooth, AirPlay PIN, and MAC filters.
- ⚙️ **Advanced Functions**
  - Request reboots, IR control, system settings, and more.

---

## Getting Started

### Prerequisites

- A Yamaha MusicCast-enabled device (e.g., RX-V, WXA, WXC, MusicCast speakers, etc.).
- Device must be connected to your local network (Ethernet or Wi-Fi).
- The IP address of your device.

### Usage

1. Clone this repository:

   git clone https://github.com/yourusername/yamaha-extended-control-openapi.git
   cd yamaha-extended-control-openapi

2. Open the OpenAPI spec (`yamaha-extended-control.yaml`) in your favorite tool, e.g.:
   - [Swagger Editor](https://editor.swagger.io/)
   - [OpenAPI Generator](https://api.openapi-generator.tech/index.html)

3. Generate a client in your favorite language

4. Start exploring the endpoints!

---

## Contributing

Contributions, improvements, and corrections are welcome!  
If you find missing endpoints or incorrect schema details, feel free to submit a pull request.

---

## License

This project is released under the [MIT License](https://opensource.org/license/mit).  
Yamaha and MusicCast are trademarks of Yamaha Corporation. All rights reserved.
