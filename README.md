# Air Quality Monitor V3 (SEN66)

An indoor air quality monitor built from one sensor and one board. The Sensirion SEN66 measures particulates, CO2, VOC and NOx indices, temperature and humidity, and a Seeed Studio XIAO ESP32-C6 sends the readings to Home Assistant through ESPHome.

Full write-up: [dskelley.com/aqm-v3.html](https://www.dskelley.com/aqm-v3.html)

## Files
- `first_flash_working.yaml`: the ESPHome config
- Case files (3MF): [in the website repo](https://github.com/dillon-kelley/Personal-Website/tree/main/models/AQM3)

## Wiring
The SEN66 is soldered straight to the XIAO: SDA on GPIO22, SCL on GPIO23. Power comes from the XIAO's USB-C port.

## Setup
1. Replace the placeholder API key, OTA password and hotspot password in the config with your own.
2. Set `wifi_ssid` and `wifi_password` in your ESPHome `secrets.yaml`.
3. Install it over USB the first time. Home Assistant should then discover the device.

Readings update every 15 seconds.

## Other versions
[V1](https://github.com/dillon-kelley/Air-Quality-Sensor) · [V2](https://github.com/dillon-kelley/Air-Quality-Monitor-2---SEN55) · [Comparison](https://www.dskelley.com/aqm.html)

## License
Free to use, change and share for non-commercial purposes: [PolyForm Noncommercial 1.0.0](LICENSE.md). This covers the files in this repo, not the case files in the website repo.
