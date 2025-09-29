# AX900 USB WiFi Adapter Driver Installation (Linux)

## About
This guide provides installation instructions for **AX900 USB WiFi adapters with Bluetooth** commonly sold on Chinese e-commerce sites like **AliExpress**. These adapters typically use the **AIC8800** chipset (aicsemi) with device ID `a69c:8d80`.

## Compatible Adapters
- AX900 USB WiFi adapters
- Chipset: AIC8800 (aicsemi)
- USB ID: `a69c:8d80`
- Features: WiFi 6 (802.11ax) + Bluetooth

## Prerequisites
- Arch Linux or Arch-based distributions (Manjaro, EndeavourOS, CachyOS, etc.)
- AUR helper installed (`yay` or `paru`)
- Base development tools

## Installation Steps

### 1. Identify Your Adapter
First, verify your adapter's chipset by connecting it and running:

```bash
lsusb
```

Look for a line containing `aicsemi` or `AIC Wlan`. Example output:
```
Bus 002 Device 006: ID a69c:8d80 aicsemi AIC Wlan
```

### 2. Search for Available Drivers

```bash
# Search for AIC8800 drivers in AUR
yay -Ss aic8800

# Or search within WiFi drivers
yay -Ss wifi | grep -i aic
```

### 3. Check System Logs (Optional)

```bash
sudo dmesg | grep -i aic
sudo dmesg | grep -i wlan
sudo dmesg | grep -i firmware
```

### 4. Install the Correct Driver

You should see two available packages:
- `aic8800-dkms` (generic driver)
- `aic8800d80-dkms` (specific for device ID 8d80)

**Install the specific driver for best compatibility:**

```bash
# If you have the generic driver installed, remove it first
yay -R aic8800-dkms

# Install the specific driver for 8d80 chipset
yay -S aic8800d80-dkms
```

### 5. Load the Driver Module

```bash
# Load the WiFi driver module
sudo modprobe aic8800_fdrv

# Verify the module is loaded
lsmod | grep aic
```

Expected output:
```
aic8800_fdrv          937984  0
aic_load_fw           147456  1 aic8800_fdrv
cfg80211             1458176  1 aic8800_fdrv
```

### 6. Verify Network Interface

```bash
# Check if WiFi interface is available
ip link show

# Or use iwconfig
iwconfig
```

Your WiFi interface should appear (typically as `wlan0` or similar).

### 7. Enable Auto-load on Boot

To ensure the driver loads automatically at startup:

```bash
echo "aic8800_fdrv" | sudo tee /etc/modules-load.d/aic8800.conf
```

### 8. Activate and Test WiFi

```bash
# Bring up the interface (replace wlan0 with your interface name)
sudo ip link set wlan0 up

# Scan for available networks
sudo iwlist wlan0 scan | grep ESSID
```

## Performance Optimization

### Disable Power Saving Mode
Power saving can significantly reduce WiFi speed:

```bash
# Temporarily disable power saving
sudo iw dev wlan0 set power_save off
```

To make it permanent, create a NetworkManager configuration file:

```bash
sudo nano /etc/NetworkManager/conf.d/wifi-powersave.conf
```

Add the following content:
```
[connection]
wifi.powersave = 2
```

### Improve Signal Strength
- Use a USB extension cable to position the adapter better
- Move closer to your router
- Ensure you're connecting to 5GHz network (not 2.4GHz) for maximum speed
- Ideal signal strength: -30 to -50 dBm

### Check Connection Quality

```bash
# View connection details
iw wlan0 link

# Check station information
iw wlan0 station dump
```

## Troubleshooting

### WiFi Interface Not Appearing

```bash
# Check kernel messages
sudo dmesg | tail -30

# Try reloading the module
sudo modprobe -r aic8800_fdrv
sudo modprobe aic8800_fdrv
```

### Slow Speed Issues
If you're experiencing lower than expected speeds:

1. Verify you're connected to 5GHz network
2. Check signal strength: `iw wlan0 link`
3. Ensure WiFi 6 (802.11ax) is enabled on your router
4. Disable power saving mode (see Performance Optimization section)
5. Use 80MHz or 160MHz channel width on your router

### Module Not Loading at Boot

```bash
# Verify the configuration file exists
cat /etc/modules-load.d/aic8800.conf

# If missing, recreate it
echo "aic8800_fdrv" | sudo tee /etc/modules-load.d/aic8800.conf
```

## Known Limitations
- Driver performance may vary compared to Windows drivers
- WiFi 6 features may be limited depending on driver version
- Bluetooth functionality may require additional configuration

## Additional Resources
- AUR Package: https://aur.archlinux.org/packages/aic8800d80-dkms
- Arch Wiki: https://wiki.archlinux.org/title/Network_configuration/Wireless

## Contributing
If you have improvements or fixes for this guide, please feel free to contribute!

## License
This guide is provided as-is for educational purposes.

---
**Note:** This adapter is commonly sold under various brand names on AliExpress and other Chinese marketplaces. Always verify the chipset using `lsusb` before following this guide.
