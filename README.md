# Smart Energy Meter Code Project

ESP8266 + PZEM-004T v3.0 based smart energy meter with local web dashboard.

## Files

- `Faculty Publication Portal\citation-updater.py.ino`
- `Smart_Energy_Meter_Documentation.md`
- `secrets-example.h`
- `secrets.h` (local, ignored by git)

## Features

- Reads real-time power and power factor from PZEM-004T
- Estimates cumulative energy usage in kWh
- Hosts web page dashboard over Wi-Fi (HTTP port 80)

## Setup

1. Copy `secrets-example.h` to `secrets.h`.
2. Configure Wi-Fi credentials in `secrets.h`.
3. Open `.ino` in Arduino IDE and upload to ESP8266.

## Security

- Never commit `secrets.h`.
- If credentials were ever public, rotate them.

## License

MIT License (see `LICENSE`).

