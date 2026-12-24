# THERMOSTAT HY02B05 — Tuya Protocol v1 & v3 (ESPHome / Home Assistant)

Unified custom ESPHome external component and configuration for the HY02B05 thermostat
(TYWE3S / ESP8266), supporting both **Tuya MCU Protocol v1** and **Protocol v3**.

## Why Use This Custom External Component?

Standard built-in ESPHome `tuya` components target Protocol v3 and fail to initialize
or expose full schedule control on Protocol v1 thermostats. Instead of maintaining two
separate implementations, this repository provides a single custom C++ external
component (`tuya`) that automatically detects the MCU protocol version on the fly:

- **Tuya Protocol v1:** handles custom initialization sequences, retains the active
  operating Mode (DP 4) in ESP flash (`my_global_mode`), triggers schedule reporting
  (DP 119–122) on boot, and filters out invalid commands when the thermostat is off
  or locked.
- **Tuya Protocol v3**: automatically switches to v3 state
  handling, supports `WIFI_SELECT` / `WIFI_RESET` for proper display Wi-Fi indicator
  feedback, and works seamlessly with the exact same shared YAML logic and Lovelace
  dashboard.

> **About this project:** This project started when I only had Protocol v1 thermostats.
> The main goal was to get the schedule datapoints (DP 119–122), which are hard to
> access on v1 and aren’t exposed by the built-in ESPHome `tuya` component — I
> wanted the full thermostat functionality in Home Assistant / Lovelace. Another
> key point is that the Wi‑Fi status indication behaves differently between the two
> protocols, and I mapped the statuses separately for each version. To avoid
> reinventing the wheel, I took the stock custom `tuya` component from ESPHome and
> reworked it. The Protocol v1 version was built first; since then, so for Protocol
> v3 I only had to add a few minor adjustments.




## Repository Structure

| Path | Description |
|------|-------------|
| `thermostat-hy02b05-v1.yaml` / `thermostat-hy02b05-v3.yaml` | Main ESPHome device configuration files for Protocol v1 and v3 |
| `secrets.yaml` | Example secrets file (Wi-Fi credentials, API keys, OTA password) |
| `device/` | Shared YAML logic (`hy02b05_version_1_and_3.yaml`), v1-specific extensions (`hy02b05_version_1.yaml`), base hardware settings (`general.yaml`) |
| `components/my_components/tuya_uart/thermostats/tuya/` | Unified custom C++ external component supporting both Protocol v1 and v3 |
| `lovelace_thermostat.yaml` | Complete Home Assistant Lovelace dashboard card configuration |
| `foto/` | Hardware photos and flashing pinout references |

## Installation & Flashing Guide

### 1. Connect the ESP (TYWE3S) to your USB-UART programmer

- You do **not** need to unsolder the ESP module from the board.
- Place a jumper between **RESET** and **GND** on connector **JP1**
  (see photos in `foto/`) to hold the MCU in reset while flashing.
- Recommended: back up the original factory firmware first using `esptool`.

```text
TYWE3S      ->  USB-UART (3.3V)
VCC (3.3V)  ->  3V3
GND         ->  GND
TX (TXD0)   ->  RX
RX (RXD0)   ->  TX
GPIO0       ->  GND (close on power-up, release after 2–3 seconds)
```

### 2. Copy project files to Home Assistant (Local Setup)

Copy `components/`, `device/`, `secrets.yaml`, and the relevant
`thermostat-hy02b05-v*.yaml` file to your `/config/esphome/` directory.

### 3. Configure device credentials

- Add your Wi-Fi credentials, API key, and OTA password to `secrets.yaml`.
- Set your zone prefix in `installation_area: "dom - ..."` and update
  `reload_config: "climate.dom_termostat"` to match your generated Home Assistant
  climate entity ID.

### 4. Compile and flash

- Compile the firmware in ESPHome and flash it to the TYWE3S module.
- Disconnect the programmer, remove the RESET–GND jumper, and power on the thermostat.

> **OTA password note:** `password_ota` is enabled by default for extra safety when
> managing multiple identical thermostats. To disable it, comment out `password_ota`
> completely in the YAML (leaving empty quotes `""` still sets an empty password).

### Alternative: Remote Installation via GitHub Packages (No Manual File Copying)

Instead of manually copying folders to `/config/esphome/`, you can pull the configuration and custom component directly from this GitHub repository. 

Create a new device in ESPHome, make sure all required keys from `secrets.yaml` are added to your local `/config/esphome/secrets.yaml`, and paste the following configuration:

```yaml
# HY02B05 TYUA (tywe3s)) PROTOCOL VERSION 1

# Simply omitting a value in the firmware’s "password_ota" (configuration/metadata) does not
# eliminate the empty value—even empty quotation marks still act as a "passport" entry.
# To get rid of it completely, you need to comment it out in the code itself.  
substitutions:
  hostname: "thermostat-hy02b05-v1"                             # device name 
  #key_api: ""  
  password_ota: ""                                              # set the device profile via an over-the-air (OTA) firmware update
  installation_area: "dom -..."                                 # location zone
  # Replace with your actual climate entity_id
  #  This device name is required so that values  within the 
  #  Home System Lovelace interface can change without the 
  #  interface itself needing to be reloaded. 
  #  (In particular, this was done to record the maximum and 
  #  minimum temperatures following a change.)
  reload_config: "climate.dom_termostat"                         # Replace with your actual climate entity_id

packages:
  thermostat_base:
    url: https://github.com/SergyiSviderskii/esphome-tuya-thermostats-hy02b05
    ref: main
    files:
      - device/thermostats/general.yaml
      - device/common/function/thermostats/hy02b05_version_1.yaml
      - device/common/function/thermostats/hy02b05_version_1_and_3.yaml
    refresh: 1d # Use 'never' to lock the version, or '1d' to check for updates daily
```
```yaml
# HY02B05 TYUA (tywe3s)) PROTOCOL VERSION 3

# Simply omitting a value in the firmware’s "password_ota" (configuration/metadata) does not
# eliminate the empty value—even empty quotation marks still act as a "passport" entry.
# To get rid of it completely, you need to comment it out in the code itself.  
substitutions:
  hostname: "thermostat-hy02b05-v3"                             # device name 
  #key_api: ""  
  password_ota: ""                                              # set the device profile via an over-the-air (OTA) firmware update
  installation_area: "dom -..."                                 # location zone
  # Replace with your actual climate entity_id
  #  This device name is required so that values  within the 
  #  Home System Lovelace interface can change without the 
  #  interface itself needing to be reloaded. 
  #  (In particular, this was done to record the maximum and 
  #  minimum temperatures following a change.)
  reload_config: "climate.dom_termostat"                         # Replace with your actual climate entity_id

packages:
  thermostat_base:
    url: https://github.com/SergyiSviderskii/esphome-tuya-thermostats-hy02b05
    ref: main
    files:
      - device/thermostats/general.yaml
      - device/common/function/thermostats/hy02b05_version_1_and_3.yaml
    refresh: 1d # Use 'never' to lock the version, or '1d' to check for updates daily
```
## Lovelace Dashboard (`lovelace_thermostat.yaml`)

The included `lovelace_thermostat.yaml` provides a complete dashboard card utilizing
all entities exposed by this custom external component (including 6-period schedule
editing with chronology validation, save/cancel buffering, and engineering settings).

To use it in Home Assistant: create a Masonry view, add a Manual card, paste the YAML
from `lovelace_thermostat.yaml`, and replace `dom_termostat` with your device name.

## Troubleshooting: Protocol MCU Stuck at `init_state: 4` (Unbrick Guide)

On Protocol v3, writing malformed or out-of-order bytes into the 9‑byte schedule
datapoints (DP 119–122) causes the main MCU’s internal EEPROM schedule parser to
hang during boot. This lock persists even after reflashing the factory Tuya
firmware or removing the backup battery — it only clears when valid schedule
frames are written over UART.

> **Schedule chronology:** schedule point times must follow in ascending order.
> The time of the first point must not be later than the time of the second
> point, the second — not later than the third, and so on through all six
> points. If this rule is violated, the values are considered invalid, the MCU
> hangs and stops reporting datapoints — exactly the situations described above.

I’ve encountered this issue firsthand. While working mostly with Protocol v1 in
the past, I’d occasionally notice similar oddities but didn’t dig into them — they
were rare and usually resolved themselves. With Protocol v3, however, the problem
became much more prominent and painful: once invalid values reach the MCU, it hangs
and stops reporting any datapoints. The thermostat itself remains physically
functional, but the MCU refuses to talk.

What made it especially tricky was that standard recovery steps didn’t work. I
flashed back the dumped factory Tuya firmware, but the MCU still didn’t see the
ESP module — no amount of resets or factory resets helped. This pointed to a
corruption in the schedule table stored in the MCU’s flash memory.

Even with unrecognized entities in Home Assistant, I could still send commands
(like lock/unlock or key events) — the thermostat accepted them but never replied
with status updates. Since the schedule (workdays/weekends) is the largest data
block, I suspected it was the culprit. To fix it, I created a temporary ESPHome
template button that sent valid 9‑byte schedule frames for DP 119–122. After
sending the frames and power‑cycling the unit, the MCU recovered and started
reporting all datapoints again.

If you’re working with DP 119–122, be aware: this kind of hang is not uncommon,
and it won’t go away by itself.

### Recovery steps

1. Temporarily add and press a template button in ESPHome to write valid 9-byte
   schedule frames (`0x06` command) for DP 119 (`0x77`) through DP 122 (`0x7A`):

```yaml
button:
  - platform: template
    name: "Unbrick Schedule DP 119-122"
    on_press:
      - uart.write: [0x55, 0xAA, 0x00, 0x06, 0x00, 0x0C, 0x77, 0x00, 0x09, 0x06, 0x00, 0x14, 0x08, 0x00, 0x0F, 0x0B, 0x1E, 0x0F, 0xF8]
      - delay: 300ms
      - uart.write: [0x55, 0xAA, 0x00, 0x06, 0x00, 0x0C, 0x78, 0x00, 0x09, 0x0D, 0x1E, 0x0F, 0x11, 0x00, 0x0F, 0x16, 0x00, 0x0F, 0x16]
      - delay: 300ms
      - uart.write: [0x55, 0xAA, 0x00, 0x06, 0x00, 0x0C, 0x79, 0x00, 0x09, 0x06, 0x00, 0x14, 0x08, 0x00, 0x0F, 0x0B, 0x1E, 0x0F, 0xFA]
      - delay: 300ms
      - uart.write: [0x55, 0xAA, 0x00, 0x06, 0x00, 0x0C, 0x7A, 0x00, 0x09, 0x0D, 0x1E, 0x0F, 0x11, 0x00, 0x0F, 0x16, 0x00, 0x0F, 0x18]
```
2. Power-cycle the thermostat (turn 220V OFF for 10s and ON) or trigger Wi-Fi pairing mode.

### Note: 
>I would also like to mention that these thermostats appear in another [repository](https://github.com/SergyiSviderskii/Smart-Heater-ASUTP) of mine as well. 
>There is a very minor difference between the firmware versions: the one in this repository does not include the heartbeat module or the switching control for power-level
>adjustment. The relevant sections of code have been commented out to avoid overloading the channel with unnecessary [signals](./device/common/function/thermostats/hy02b05_version_1_and_3.yaml).
