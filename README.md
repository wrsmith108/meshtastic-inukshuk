# Meshtastic Device: Inukshuk

This repository contains the configuration for a Meshtastic DIY ESP32 device.

## Device Information

- **Device Name**: Inukshuk (Inuk)
- **Node ID**: !6c72f490
- **Hardware**: ESP32-D0WDQ6-V3 (revision v3.1)
- **Model**: DIY_V1
- **MAC Address**: a0:dd:6c:72:f4:90
- **Flash Size**: 4MB
- **Firmware Version**: v2.6.11.60ec05e

## Hardware Specifications

- **Platform**: ESP32 (espressif32)
- **Chip**: ESP32-D0WDQ6-V3
- **Features**: WiFi, BT, Dual Core, 240MHz
- **Crystal**: 40MHz
- **Serial Port**: /dev/cu.wchusbserial58870143191 (CH340 USB-to-Serial)

## Network Configuration

### WiFi
- **WiFi Enabled**: Yes
- **Address Mode**: DHCP
- **Status**: Configured (credentials stored on device)

**Note**: WiFi credentials (SSID and password) are stored locally on the device and should NOT be committed to version control.

## Broadcast Settings

All broadcast intervals are configured to prevent network spam:

- **Node Info Broadcast**: 10800 seconds (3 hours)
- **Position Broadcast**: 900 seconds (15 minutes)
- **Device Telemetry**: Disabled (0 seconds)
- **Environment Telemetry**: Disabled (0 seconds)

## LoRa Configuration

- **Modem Preset**: LONG_FAST
- **Region**: UNSET
- **Hop Limit**: 3
- **TX Power**: 30
- **TX Enabled**: Yes

## Device Role

- **Role**: CLIENT
- **Bluetooth**: Enabled (RANDOM_PIN mode)
- **Serial**: Disabled

## CLI Usage

### Connect to Device
```bash
# Via Serial
meshtastic --port /dev/cu.wchusbserial58870143191 --info

# Via Network (when services are running)
meshtastic --host 10.0.0.137 --info
```

### Common Commands
```bash
# Get device info
meshtastic --port /dev/cu.wchusbserial58870143191 --info

# Get specific settings
meshtastic --port /dev/cu.wchusbserial58870143191 --get position
meshtastic --port /dev/cu.wchusbserial58870143191 --get network
meshtastic --port /dev/cu.wchusbserial58870143191 --get device

# Set device name
meshtastic --port /dev/cu.wchusbserial58870143191 --set-owner "Inukshuk" --set-owner-short "Inuk"

# Configure network
meshtastic --port /dev/cu.wchusbserial58870143191 --set network.wifi_enabled true
meshtastic --port /dev/cu.wchusbserial58870143191 --set network.wifi_ssid "YOUR_SSID"
meshtastic --port /dev/cu.wchusbserial58870143191 --set network.wifi_psk "YOUR_PASSWORD"

# Reboot device
meshtastic --port /dev/cu.wchusbserial58870143191 --reboot
```

## Firmware Flashing

The device was flashed with Meshtastic firmware v2.6.11.60ec05e using the following process:

### Files Used
- Main firmware: `firmware-meshtastic-diy-v1-2.6.11.60ec05e.bin`
- OTA partition: `bleota.bin`
- Filesystem: `littlefs-meshtastic-diy-v1-2.6.11.60ec05e.bin`

### Flash Command
```bash
python3 ~/.platformio/packages/tool-esptoolpy/esptool.py \
  --port /dev/cu.wchusbserial58870143191 \
  erase_flash

python3 ~/.platformio/packages/tool-esptoolpy/esptool.py \
  --port /dev/cu.wchusbserial58870143191 \
  write_flash \
  0x00 firmware-meshtastic-diy-v1-2.6.11.60ec05e.bin \
  0x260000 bleota.bin \
  0x300000 littlefs-meshtastic-diy-v1-2.6.11.60ec05e.bin
```

## PlatformIO Development

This project uses PlatformIO for development. The configuration is in `platformio.ini`.

### Build and Upload
```bash
# Build the project
pio run

# Upload to device
pio run --target upload

# Monitor serial output
pio device monitor
```

## Troubleshooting

### Serial Connection Issues
If the device doesn't respond via CLI:
1. Check that no other application is using the serial port
2. Verify the port name: `ls -la /dev/cu.*`
3. Try resetting the device
4. Reflash the firmware if needed

### WiFi Connection Issues
If the device doesn't connect to WiFi:
1. Verify SSID and password are correct
2. Check that WiFi is enabled: `meshtastic --get network.wifi_enabled`
3. Ensure the network is 2.4GHz (ESP32 doesn't support 5GHz)
4. Reboot the device after changing WiFi settings

### Network Services Not Responding
The DIY_V1 firmware may not include web services by default. For network access:
- Use the serial CLI or Bluetooth connection
- Consider flashing a firmware variant with web interface support
- Use the Meshtastic mobile app via Bluetooth

## Channel Configuration

**Primary Channel**: Default (0)
- PSK: Default
- Channel Number: 0
- Position Precision: 13

**Channel URL**: https://meshtastic.org/e/#CgcSAQE6AggNEgoIAUADSAFQHmgB

## History

- **January 13, 2025**: Initial device setup and configuration
  - Flashed Meshtastic firmware v2.6.11.60ec05e
  - Configured device name as "Inukshuk"
  - Set up WiFi network connection
  - Configured broadcast intervals to prevent network spam
  - Verified CLI functionality

## References

- [Meshtastic Documentation](https://meshtastic.org/docs/)
- [Meshtastic CLI Guide](https://meshtastic.org/docs/software/python/cli/)
- [ESP32 Technical Reference](https://www.espressif.com/en/products/socs/esp32)
- [PlatformIO Documentation](https://docs.platformio.org/)
