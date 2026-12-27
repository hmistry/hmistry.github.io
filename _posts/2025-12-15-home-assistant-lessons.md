---
layout: post
title: "Home Assistant: Lessons Learned"
date: 2025-12-15
last_modified_at: 2026-12-26
categories: home-diy
tags: home-assistant
excerpt_separator: <!--more-->
---

My first 3 months of using Home Assistant (HA) on a Raspberry Pi 5 were unreliable: frequent database corruption, failed boots and data loss. After researching and addressing the root causes, Home Assistant has now been stable and running smoothly for 18+ months and counting.

Below are my current setup, the experience-based tips that keep it stable, and a log of maintenance procedures for future reference.

*Updated December 2026: added my hardware and app list, long-term history with InfluxDB, recording offline device states, using Claude for dashboards, and Raspberry Pi and ESP32 bootloader updates.*

<!--more-->

## My Current Setup

This is what works well for me.

### Hardware

- Raspberry Pi 5 8GB
- Raspberry Pi heatsink
- 27W USB-C PD power supply
- M.2 NVMe HAT
- 128GB M.2 NVMe SSD
- Raspberry Pi 5 case (needs to fit the HAT+SSD)

### Useful Apps (Add-ons) and Integrations

- **MariaDB:** stable, performant database. SQLite kept getting corrupted after a few weeks of use.
- **InfluxDB:** stores states and measurement data at their recorded timestamps.
- **Uptime Kuma:** checks internet and Wi-Fi uptime.
- **HomeKit Bridge / HomeKit Device:** see and control devices using HomeKit.
- **Cloudflared:** access HA over the internet through a secure tunnel.
- **Advanced SSH & Terminal:** console access.
- **FileBrowser:** good file browsing UI with a text editor.

## Stability Fixes

### 1. SD Card → SSD (Most Important Fix)

- Problem:
  - SD cards failed repeatedly once backups exceeded ~100 MB
  - Resulted in database file corruption and failed boots

- Fix:
  - Avoid SD cards entirely for long-term HA installs
  - Use an NVMe SSD for main disk

### 2. SQLite → MariaDB (Second Most Important Fix)

- Problem:
  - SQLite database corruption occurred frequently
  - Unsure whether root cause was SD card I/O, SQLite itself, or bad (entity) data
  - Lost historical data multiple times and had to start fresh

- Fix:
  - Switch recorder to MariaDB (HA add-on)
  - Much more stable, even with large backup sizes and data migrations during updates

### 3. Backups (Off-Device) (Third Most Important Thing)

- Problem:
  - On-device backups don’t help when storage fails or file corruption occurs

- Fix:
  - Back up frequently
  - Download backups off the HA disk periodically
  - Download and store backup encryption key off-device, see `Settings → System → Backup → Configure Backup Settings → Download Emergency Kit`
  - Worst-case you minimize data loss to your most recent backup or easily restore all the devices, integrations, and configurations for a fresh start

### 4. "Disable → Change → Enable" Strategy For Modifying Entities

- Problem:
  - Modifying or deleting entities while active sometimes preceded DB issues
  - Using uninitialized entities in templates caused unpredictable behavior

- Fix:
  - Disable entities before modifying or deleting
  - Re-enable after changes made and allow time for update events if applicable

### 5. Be Patient With Boot / Shutdown

- Problem:
  - HA appears “hung” during boot or shutdown
  - Power-cycling too early made things worse by increasing file corruption risk

- Fix:
  - Wait several minutes for Raspberry Pi to shut down processes or boot up
  - Raspberry Pi is not a high-performance computer

### 6. HA Upgrades Can Fail On Reboot

- Problem:
  - Failed boots after HA upgrades
  - Components with custom logic can fail after a reboot due to missing or uninitialized states

- Fix:
  - Backup before every upgrade (download to off-device)
  - Harden custom logic/formulas against uninitialized, unknown, unavailable, none, or null states (see this [post on states][haUnknownStates])
  - Use the Template Editor under `Developer Tools → Template` to test your formulas or state values
  - Check `Developer Tools → Statistics` and fix any issues
  - Check logs for any critical errors before and after upgrading under `Settings → System → Logs` and select the services/add-ons in the dropdown button
  - Use "Disable → change → enable" strategy when modifying entities
  - Sometimes starting fresh (without importing bad historical data) is necessary

### 7. Always Validate Changes to `configuration.yaml`

- Problem:
  - Invalid YAML configuration can prevent HA from booting

- Fix:
  - Run "Check Configuration" under `Developer Tools → YAML → Check Configuration` after making changes and before restarting HA

## Data History

### 8. Keep Detailed Long-Term History in InfluxDB

- Problem:
  - HA keeps full state history for 10 days by default (`purge_keep_days` in the recorder)
  - Sensor measurements are also saved as 5-minute statistics and deleted on the same schedule. After that, only hourly min, max, and mean values remain (see [long-term statistics][haLongTermStats]).
  - This is sufficient for normal use, but not for detailed analysis of older data. For example, hourly values cannot show how fast a room's temperature rises or falls, in minutes, or correlate those changes with different heater modes (states).

- Fix:
  - Use InfluxDB to store the sensor data and states that need accurate timestamps
  - Set up the connection under `Settings → Devices & services → Add Integration → InfluxDB`
  - Choose what to store in `configuration.yaml`, by single entity or by pattern:

    ```yaml
    influxdb:
      include: # limits what's sent
        entities: # single entities
          - sensor.hvac_mode
          - binary_sensor.heater_running
        entity_globs: # all entities that match a pattern
          - sensor.*_temperature
          - sensor.*_humidity
    ```

  - Without an `include` or `exclude` filter, every entity is sent
  - Check the configuration (see #7) and restart HA to apply the changes

### 9. Record the State of Offline Devices

- Problem:
  - When a device goes offline, its entities change to `unavailable`. An entity with no value yet is `unknown`.
  - `unknown` and `unavailable` states are not sent to InfluxDB, so you cannot derive good usage stats or correlate data with when a device was offline or online

- Fix:
  - Add a template sensor that reports these states as `offline`:

    ```jinja
    {% raw %}{{ 'offline' if states('sensor.xyz_state') in ['unavailable', 'unknown'] else states('sensor.xyz_state') }}{% endraw %}
    ```

  - Add the template sensor to the InfluxDB `include` list (see #8)
  - Use this for text states only. A sensor with a unit of measurement must be numeric, so `offline` is not a valid value for it.

## Dashboards

### 10. Clear Cache to Fix Broken Dashboards

- Problem:
  - Energy, Logs, or History pages fail to load but other dashboards work

- Fix:
  - Test dashboard in a private browser window
  - If it works, clear caches
  - Desktop browser: hard reload / clear cache
  - iOS app: `Settings → Debug → Reset Frontend Cache`

### 11. Use Claude to Build Dashboards, Without Direct Access to HA

- Problem:
  - Claude is really helpful for creating dashboards, but I have not given it direct access to my HA

- Fix:
  - Give Claude a sanitized copy of the HA files to work on:
    - Dashboard YAML
    - `configuration.yaml`
    - Automations and scripts YAML
    - Entity list or registry
  - Before sharing the files, I manually remove location coordinates, tokens, API keys, and secrets

## Maintenance Log

### 12. Update the Raspberry Pi 5 Bootloader

- Problem:
  - [Home Assistant OS 18.0][haos18] needs a Raspberry Pi 5 bootloader dated 2025-02-12 or newer. With an older one, display output can stop early in boot.

- Fix:
  - Make a backup and update the bootloader with one of these methods:
    1. Before the OS update, with a display and keyboard connected to the Raspberry Pi. Enter `login` to get to the OS prompt, then run:

       ```shell
       rpi-eeprom-update -a
       ```

    2. Before the OS update, use Raspberry Pi Imager to write a bootloader update image to a spare SD card, and boot from it
    3. Right after the OS update, over SSH:

       ```shell
       ha os boards raspberrypi firmware update # use this after HAOS 18.0
       ```

### 13. Update the ESP32 Bootloader (ESPHome)

- Problem:
  - ESPHome logs showed this on an ESP32 device:

    ```text
    ESPHome version 2026.6.4 compiled on 2026-07-05 13:41:25 -0700
    ESP32 Chip: ESP32 rev3.1, 2 core(s)
    Chip rev >= 3.0 detected. Set minimum_chip_revision: "3.1" under esp32 > framework > advanced to reduce binary size
    Bootloader too old for OTA rollback and SRAM1 as IRAM (+40KB). Flash via USB once to update the bootloader
    ```

  - Normal wireless (OTA) updates do not replace the bootloader

- Fix:
  - Option 1: flash once via USB, as the log says
  - Option 2 (what I used): update it wirelessly. Full steps are in [Upgrading ESP32 bootloader wirelessly using ESPHome][esp32Bootloader]. In short:
    1. Temporarily allow bootloader updates over OTA and install:

       ```yaml
       ota:
         - platform: esphome
           allow_partition_access: true
       ```

    2. From the ESPHome container shell, flash the bootloader and check the logs:

       ```shell
       cd /config/esphome
       esphome upload --bootloader your-device.yaml
       esphome logs your-device.yaml
       ```

    3. Only after the log says the bootloader supports SRAM1 as IRAM, remove `allow_partition_access`, add the settings below, and install again:

       ```yaml
       esp32:
         framework:
           advanced:
             minimum_chip_revision: "3.1" # match the revision in your log
             sram1_as_iram: true
       ```

  - Do not interrupt the bootloader flash, and do not enable `sram1_as_iram` on the old bootloader. Either can leave the device unbootable until it is flashed via USB.

### 14. Pairing Bluetooth Keyboard / Mouse via CLI to RPi

- Reference: [Pairing Bluetooth Devices][pairBTDevices]
- Shell Commands used:

  ```shell
  # On your computer terminal
  ssh pi@raspberrypi.local

  # On the Raspberry Pi
  sudo bluetoothctl
  agent on
  default-agent
  scan on
  # Wait for device address
  scan off
  devices # To print list of devices found and their addresses
  # Replace AA:BB:CC:DD:EE:FF with your device address below
  pair AA:BB:CC:DD:EE:FF
  connect AA:BB:CC:DD:EE:FF
  trust AA:BB:CC:DD:EE:FF # Allows RPi to trust device and reconnect on reboot
  ```

### 15. NVMe SSD Installation

- References:
  - [Raspberry Pi Boot Guide][rpiBootGuide]
  - [HA install on Raspberry Pi 5 with NVMe SSD][rpiSSDHAInstall]

### 16. Recover Files From a Failed HAOS Boot and No Off-Device Backup

- Notes
  - Credits to HA community forum contributors for the solution (sorry, I lost the link to where I found it)
  - You can recover all the config files or on-device backups if you have the encryption key to unlock it on restore
  - [FileBrowser add-on][haFileBrowser]: GUI File browser
  - [Advanced SSH & Terminal add-on][haTerminal]: SSH Terminal
- Steps:
  1. Original HA SD card fails to boot - put aside
  2. Use a new SD card and install a fresh copy of Home Assistant on it
  3. Put the new SD card in Raspberry Pi and set up a new HA instance (no restoring backups)
  4. Install Advanced SSH/Terminal and FileBrowser add-ons
  5. Config SSH/Terminal and disable protection mode
  6. Insert failed SD card via USB port on Raspberry Pi
  7. Wait for notification in Settings saying multiple HAOS detected... make note of the USB path eg /dev/sda8 but do not fix
  8. In HA SSH Terminal, do the following:

     ```shell
     # login to correct container shell to access usb
     sudo docker exec -it homeassistant /bin/bash
     mkdir /config/tmp # create a tmp folder
     mount /dev/sda8 /config/tmp # mount SD card usb to tmp folder
     # => now you can browse files on bad SD card in FileBrowser under the mounted folder /config/tmp

     # To copy files over to new SD card HAOS:
     cd /config
     mkdir old_data
     cp -r /config/tmp/supervisor old_data/
     # => now all the files from the bad SD card are in the new HAOS /config/old_data

     # unmount USB
     umount /config/tmp
     exit # exits the docker bash shell and brings you back to your terminal shell
     ```

  9. Use FileBrowser to download /config/old_data
  10. Re-enable SSH/Terminal protection mode

## Summary

What ultimately stabilized my Home Assistant setup:

- SSD instead of SD card
- MariaDB instead of SQLite
- Defensive entity handling strategy
- Hardened custom logic/formula use in components
- Taking precautions when upgrading and having backup copies

Now Home Assistant behaves like a reliable system!

I'd like to give a big thank you to the Home Assistant and ESPHome teams for all the stability improvements and enhancements to the platforms.

[pairBTDevices]: https://www.youtube.com/watch?v=UEmSsscijKE

[rpiBootGuide]: https://warmestrobot.com/blog/2024/06/27/raspberry-pi-network-boot-guide-2/
[rpiSSDHAInstall]: https://www.martinrowan.co.uk/2024/02/installing-home-assistant-on-raspberry-pi-5-nvme-storage/

[haFileBrowser]: https://community.home-assistant.io/t/home-assistant-addon-filebrowser/282108
[haTerminal]: https://github.com/hassio-addons/addon-ssh
[haUnknownStates]: https://community.home-assistant.io/t/how-to-handle-unknown-or-unavailable-states-in-template-entities-or-automations/411632/15

[haLongTermStats]: https://www.home-assistant.io/docs/configuration/long-term-statistics/
[haos18]: https://github.com/home-assistant/operating-system/releases/tag/18.0
[esp32Bootloader]: https://www.dbrand666.com/upgrading-esp32-bootloader-wirelessly-using-esphome/
