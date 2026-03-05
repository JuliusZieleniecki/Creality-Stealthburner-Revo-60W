# Creality Stealthburner Revo 60W - Klipper Config Backup

## Hardware
- **Printer**: Creality (CoreXY conversion with Stealthburner toolhead)
- **Main MCU**: BTT SKR (STM32F103, serial via USB)
- **Toolhead MCU**: BIGTREETECH EBBCan (RP2040, CAN bus @ 1Mbit, UUID: `72b5bac649a1`)
- **Probe**: BTT Eddy (USB serial, eddy current)
- **Hotend**: Revo Obsidian HF nozzle, **60W heater cartridge**
- **Accelerometer**: ADXL345 on EBBCan SPI
- **CAN adapter**: budgetcan gs_usb USB-CAN adapter

## Firmware
All MCUs running Klipper `v0.12.0-396-gb7233d119`:
- `mcu` — STM32F103xe (main board)
- `EBBCan` — RP2040 (CAN bus)
- `eddy` — RP2040 (USB)

## Key Settings
- **Kinematics**: CoreXY
- **max_velocity**: 1000 mm/s
- **max_accel**: 12000 mm/s²
- **Input Shaper**: X MZV @ 76.2 Hz, Y MZV @ 62.0 Hz
- **Fan max_power**: 1.0 (uncapped)
- **Flow smoothing**: 0.450
- **Heater wattage**: 60W (auto-scaling enabled)

## Plugins Installed
| Plugin | Git URL | Install Location |
|--------|---------|-----------------|
| Klipper Adaptive Flow | https://github.com/barnard704344/Klipper-Adaptive-Flow.git | `~/Klipper-Adaptive-Flow/` |
| Klippain Shake&Tune v6 | https://github.com/Frix-x/klippain-shaketune.git | `~/klippain-shaketune/` |
| KAMP | https://github.com/kyleisah/Klipper-Adaptive-Meshing-Purging.git | `~/Klipper-Adaptive-Meshing-Purging/` |
| Mainsail Config | https://github.com/mainsail-crew/mainsail-config.git | `~/mainsail-config/` |
| Moonraker Timelapse | https://github.com/mainsail-crew/moonraker-timelapse.git | `~/moonraker-timelapse/` |

---

## Full Restore Guide (from fresh MainsailOS)

### 1. Flash MainsailOS to SD card and boot
```
# SSH in as pi:raspberry
ssh pi@<printer-ip>
```

### 2. Set up CAN bus interface
```bash
sudo tee /etc/network/interfaces.d/can0 << 'EOF'
allow-hotplug can0
iface can0 can static
 bitrate 1000000
 up ifconfig $IFACE txqueuelen 1024
EOF
sudo ifup can0
```

### 3. Flash MCU firmware
Build and flash Klipper firmware for each MCU:
```bash
cd ~/klipper

# Main MCU (STM32F103 via USB serial)
make menuconfig  # STM32F103, 28KiB bootloader, USB serial
make -j4
# Flash via SD card or DFU depending on your board

# EBBCan (RP2040, CAN bus)
make menuconfig  # RP2040, CAN bus on gpio4/gpio5, 1000000 baud
make -j4
# Flash via USB boot (hold BOOT, plug USB, copy .uf2)

# BTT Eddy (RP2040, USB)
make menuconfig  # RP2040, USB communication
make -j4
# Flash via USB boot
```

### 4. Install plugins

#### Klipper Adaptive Flow
```bash
cd ~
git clone https://github.com/barnard704344/Klipper-Adaptive-Flow.git
cd Klipper-Adaptive-Flow
# Copy klippy extras (not symlinked — actual files copied during install)
cp analyze_print.py ~/klipper/klippy/extras/
cp extruder_monitor.py ~/klipper/klippy/extras/
cp gcode_interceptor.py ~/klipper/klippy/extras/
```

#### Shake&Tune v6
```bash
cd ~
git clone https://github.com/Frix-x/klippain-shaketune.git
cd klippain-shaketune
~/klippy-env/bin/pip install -r requirements.txt
# Symlink into klippy extras
ln -s ~/klippain-shaketune/shaketune ~/klipper/klippy/extras/shaketune
```

#### KAMP
```bash
cd ~
git clone https://github.com/kyleisah/Klipper-Adaptive-Meshing-Purging.git
```

#### Mainsail Config & Timelapse (usually pre-installed on MainsailOS)
```bash
cd ~
git clone https://github.com/mainsail-crew/mainsail-config.git
git clone https://github.com/mainsail-crew/moonraker-timelapse.git
```

### 5. Restore config files
```bash
cd ~/printer_data/config

# Copy all .cfg and .conf files from this repo into ~/printer_data/config/

# Re-create required symlinks:
ln -sf ~/Klipper-Adaptive-Flow/auto_flow_defaults.cfg auto_flow_defaults.cfg
ln -sf ~/Klipper-Adaptive-Flow/material_profiles_defaults.cfg material_profiles_defaults.cfg
ln -sf ~/Klipper-Adaptive-Meshing-Purging/Configuration KAMP
ln -sf ~/mainsail-config/mainsail.cfg mainsail.cfg
ln -sf ~/moonraker-timelapse/klipper_macro/timelapse.cfg timelapse.cfg
```

### 6. Restart services
```bash
sudo systemctl restart klipper moonraker
```

### 7. Verify
- Open Mainsail at `http://<printer-ip>`
- Confirm printer state is "Ready" with 0 errors
- Home all axes (`G28`) and verify probe, CAN, ADXL work

---

## Config File Map
| File | Purpose |
|------|---------|
| `printer.cfg` | Main config: includes, steppers, heaters, macros, input shaper |
| `ebb.cfg` | EBBCan toolhead: fan, extruder, ADXL345, resonance tester |
| `rpi.cfg` | G28 override, Z offset management, bed mesh rapid scan |
| `macros.cfg` | FAN_LOCK/UNLOCK, CALIBRATE_EDDY, SET_Z_OFFSET |
| `auto_flow_defaults.cfg` | Adaptive Flow defaults (symlink — do not edit) |
| `auto_flow_user.cfg` | Adaptive Flow user overrides (high flow nozzle, 60W, smoothing) |
| `material_profiles_defaults.cfg` | Material profile defaults (symlink — do not edit) |
| `material_profiles_user.cfg` | Material profile user overrides |
| `sfs_auto_flow_vars.cfg` | Runtime state: nvm_offset, flow_k, dynz bins |
| `moonraker.conf` | Moonraker config with update manager entries for all plugins |
| `KAMP/KAMP_Settings.cfg` | KAMP settings: Adaptive Meshing, Line Purge, Smart Park |
| `crowsnest.conf` | Webcam streaming config |
| `KlipperScreen.conf` | KlipperScreen display config |
| `sonar.conf` | Sonar keep-alive config |

## Important Notes
- **Do NOT edit** `auto_flow_defaults.cfg` or `material_profiles_defaults.cfg` — they are symlinks updated by the plugin
- `sfs_auto_flow_vars.cfg` contains calibrated runtime values (nvm_offset=-0.165). Back this up separately if you recalibrate.
- The `[exclude_object]` section in printer.cfg is required for KAMP adaptive meshing
- BED_MESH_CALIBRATE chain: KAMP (adaptive bounds) → rpi.cfg (METHOD=rapid_scan) → built-in
