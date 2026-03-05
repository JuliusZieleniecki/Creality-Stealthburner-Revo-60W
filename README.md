# Creality Stealthburner Revo 60W — Klipper Config Backup

> **Purpose**: This README contains every command needed for an automated agent (or human) to
> fully restore this printer from a factory-fresh MainsailOS image to the exact running state
> captured on 2026-03-06. No assumptions. Every path, UUID, serial ID, and symlink is explicit.

---

## 1. Hardware Inventory

| Component | Details |
|-----------|---------|
| **Printer** | Creality frame, converted to CoreXY with Stealthburner toolhead |
| **SBC** | Raspberry Pi 4 (aarch64), Debian 11 Bullseye, kernel 6.1.21-v8+ |
| **Main MCU** | BTT SKR — STM32F103xe, USB serial |
| **Main MCU serial** | `/dev/serial/by-id/usb-Klipper_stm32f103xe_32FFDB0530554D3121630943-if00` |
| **Toolhead MCU** | BIGTREETECH EBBCan — RP2040, CAN bus |
| **EBBCan CAN UUID** | `72b5bac649a1` |
| **CAN adapter** | Geschwister Schneider / budgetcan gs_usb (USB ID `1d50:606f`) |
| **CAN bitrate** | 1,000,000 bps |
| **Probe** | BTT Eddy (LDC1612, eddy current), RP2040, USB serial |
| **Eddy serial** | `/dev/serial/by-id/usb-Klipper_rp2040_50443403102A641C-if00` |
| **Hotend** | Revo Obsidian HF nozzle, 0.4mm |
| **Heater** | 60W cartridge, ATC Semitec 104NT-4-R025H42G thermistor |
| **Extruder** | Direct drive, rotation_distance 4.61, TMC2209 @ 0.65A |
| **Part fan** | EBBCan gpio13, max_power 1.0 |
| **Hotend fan** | EBBCan gpio14, activates at 50°C |
| **Bed heater** | PC9, EPCOS 100K B57560G104F, PID tuned |
| **Accelerometer** | ADXL345 on EBBCan SPI (gpio0-3), axes_map: z,-y,x |
| **Webcam** | Logitech C920 HD Pro (USB ID `046d:082d`) at /dev/video0 |
| **Bed size** | X: 0–260mm, Y: 0–274mm, Z: 0–400mm |

## 2. Software Versions (at time of backup)

| Software | Version |
|----------|---------|
| Klipper | v0.12.0-396-gb7233d119 (commit `b7233d1197d9a2158676ad39d02b80f787054e20`) |
| Moonraker | v0.9.3-3-gccfe32f |
| Mainsail | v2.13.0 |
| Python (klippy-env) | 3.9.2 |
| MCU firmware (all 3) | v0.12.0-396-gb7233d119 |

## 3. Key Printer Settings

| Setting | Value |
|---------|-------|
| Kinematics | CoreXY |
| max_velocity | 1000 mm/s |
| max_accel | 12000 mm/s² |
| max_z_velocity | 32 mm/s |
| max_z_accel | 550 mm/s² |
| square_corner_velocity | 10 mm/s |
| Input shaper X | MZV @ 76.2 Hz |
| Input shaper Y | MZV @ 62.0 Hz |
| Z offset (nvm_offset) | -0.165 mm |
| Eddy z_offset | 0.5 mm |
| Eddy reg_drive_current | 15 |
| Eddy calibration_temp | 54.281032°C |

## 4. Adaptive Flow Settings (auto_flow_user.cfg)

| Setting | Value | Notes |
|---------|-------|-------|
| use_high_flow_nozzle | True | Revo HF nozzle |
| flow_smoothing | 0.550 | Smoothing factor |
| sc_heater_wattage | 60 | Enables 60W auto-scaling |

---

## 5. Full Restore Procedure (from fresh MainsailOS)

### Prerequisites
- MainsailOS image flashed to SD card and booted
- SSH access as `pi` with password `raspberry`
- All USB devices physically connected (main board, CAN adapter, Eddy probe, webcam)
- EBBCan connected via CAN bus wiring to the budgetcan adapter

### Step 1: SSH into the Pi
```bash
ssh pi@<PRINTER_IP>
# Password: raspberry
```

### Step 2: Configure CAN bus network interface
```bash
sudo tee /etc/network/interfaces.d/can0 > /dev/null << 'CANEOF'
allow-hotplug can0
iface can0 can static
 bitrate 1000000
 up ifconfig $IFACE txqueuelen 1024
CANEOF

sudo ifup can0

# Verify CAN is up:
ip link show can0
# Expected: state UP, qlen 1024
```

### Step 3: Flash Klipper firmware to all 3 MCUs

All MCUs must run the same Klipper version. The firmware source is `~/klipper/`.

#### 3a. Main MCU (STM32F103xe — BTT SKR)
```bash
cd ~/klipper
make clean
cat > .config << 'MCUEOF'
CONFIG_LOW_LEVEL_OPTIONS=y
CONFIG_MACH_STM32=y
CONFIG_BOARD_DIRECTORY="stm32"
CONFIG_MCU="stm32f103xe"
CONFIG_CLOCK_FREQ=72000000
CONFIG_FLASH_SIZE_0x10000=y
CONFIG_FLASH_BOOT_ADDRESS=0x8007000
CONFIG_FLASH_APPLICATION_ADDRESS=0x8007000
CONFIG_STM32_CLOCK_REF_8M=y
CONFIG_USBSERIAL=y
CONFIG_USB_VENDOR_ID=0x1d50
CONFIG_USB_DEVICE_ID=0x614e
CONFIG_USB_SERIAL_NUMBER="32FFDB0530554D3121630943"
CONFIG_INITIAL_PINS="!PA14"
CONFIG_HAVE_GPIO_SPI=y
CONFIG_HAVE_GPIO_I2C=y
CONFIG_HAVE_GPIO_ADC=y
CONFIG_SERIAL_BAUD=250000
MCUEOF

make -j4
# Flash: either via SD card boot or DFU mode depending on your board's bootloader
# For SD card: copy out/klipper.bin to SD as firmware.bin, insert, power cycle
# After flash, verify:
ls /dev/serial/by-id/usb-Klipper_stm32f103xe_32FFDB0530554D3121630943-if00
```

> **Note**: The exact .config above is approximate. Use `make menuconfig` and select:
> Micro-controller Architecture: STM32, Processor model: STM32F103, Bootloader offset: 28KiB,
> Communication interface: USB (on PA11/PA12). The serial number is hardware-specific and will
> remain the same for the same physical board.

#### 3b. EBBCan MCU (RP2040, CAN bus)
```bash
cd ~/klipper
make clean
make menuconfig
# Select: RP2040, Communication: CAN bus (on gpio4/gpio5), CAN bus speed: 1000000
make -j4

# Flash: put EBBCan into USB boot mode (hold BOOT button, press RESET, release BOOT)
# Then:
sudo mount /dev/sda1 /mnt  # or wherever the RP2040 USB mass storage appears
sudo cp out/klipper.uf2 /mnt/
sudo umount /mnt

# After flash and reboot, verify CAN device:
~/klippy-env/bin/python ~/klipper/scripts/canbus_query.py can0
# Expected: Found canbus_uuid=72b5bac649a1
```

#### 3c. BTT Eddy MCU (RP2040, USB)
```bash
cd ~/klipper
make clean
make menuconfig
# Select: RP2040, Communication: USB
make -j4

# Flash: put Eddy into USB boot mode (hold BOOT, plug USB)
sudo mount /dev/sda1 /mnt
sudo cp out/klipper.uf2 /mnt/
sudo umount /mnt

# After flash, verify:
ls /dev/serial/by-id/usb-Klipper_rp2040_50443403102A641C-if00
```

### Step 4: Clone all plugin repositories

```bash
cd ~

# Klipper Adaptive Flow
git clone https://github.com/barnard704344/Klipper-Adaptive-Flow.git

# Klippain Shake&Tune
git clone https://github.com/Frix-x/klippain-shaketune.git

# KAMP (Klipper Adaptive Meshing & Purging)
git clone https://github.com/kyleisah/Klipper-Adaptive-Meshing-Purging.git

# Mainsail config (may already exist on MainsailOS)
[ -d ~/mainsail-config ] || git clone https://github.com/mainsail-crew/mainsail-config.git

# Moonraker timelapse (may already exist on MainsailOS)
[ -d ~/moonraker-timelapse ] || git clone https://github.com/mainsail-crew/moonraker-timelapse.git
```

### Step 5: Install plugin dependencies and symlinks

#### 5a. Klipper Adaptive Flow — copy klippy extras
These are **copied files** (not symlinks). The md5sums must match between source and destination.
```bash
cp ~/Klipper-Adaptive-Flow/gcode_interceptor.py ~/klipper/klippy/extras/gcode_interceptor.py
cp ~/Klipper-Adaptive-Flow/extruder_monitor.py  ~/klipper/klippy/extras/extruder_monitor.py
cp ~/Klipper-Adaptive-Flow/analyze_print.py     ~/klipper/klippy/extras/analyze_print.py

# Verify copies match:
md5sum ~/klipper/klippy/extras/gcode_interceptor.py ~/Klipper-Adaptive-Flow/gcode_interceptor.py
md5sum ~/klipper/klippy/extras/extruder_monitor.py  ~/Klipper-Adaptive-Flow/extruder_monitor.py
md5sum ~/klipper/klippy/extras/analyze_print.py     ~/Klipper-Adaptive-Flow/analyze_print.py
```

#### 5b. Shake&Tune — install pip deps and create symlink
```bash
~/klippy-env/bin/pip install -r ~/klippain-shaketune/requirements.txt

# Requirements (for reference):
# GitPython==3.1.41
# matplotlib==3.9.4
# numpy==2.0.2 (for Python <3.10)
# zstandard==0.23.0

# Symlink shaketune module into klippy extras:
ln -sf ~/klippain-shaketune/shaketune ~/klipper/klippy/extras/shaketune

# Verify symlink:
ls -la ~/klipper/klippy/extras/shaketune
# Expected: shaketune -> /home/pi/klippain-shaketune/shaketune
```

#### 5c. KAMP — no extra install needed (config-only plugin)

### Step 6: Restore config files

#### 6a. Clone this backup repo to the Pi
```bash
cd /tmp
git clone https://github.com/JuliusZieleniecki/Creality-Stealthburner-Revo-60W.git backup_repo
```

#### 6b. Remove default configs and copy backed-up files
```bash
cd ~/printer_data/config

# Remove files that will be replaced (keep any MainsailOS defaults not in backup)
rm -f printer.cfg moonraker.conf crowsnest.conf sonar.conf KlipperScreen.conf

# Copy all .cfg and .conf files from backup (excluding README, .gitignore, .git)
cp /tmp/backup_repo/*.cfg .
cp /tmp/backup_repo/*.conf .
```

#### 6c. Create all required symlinks
These files in `~/printer_data/config/` MUST be symlinks, not regular files. If they were
copied as regular files in step 6b, remove them first and recreate as symlinks:
```bash
cd ~/printer_data/config

# Remove the regular file copies (they came from the backup as regular files)
rm -f auto_flow_defaults.cfg material_profiles_defaults.cfg mainsail.cfg timelapse.cfg
rm -rf KAMP

# Recreate as symlinks:
ln -sf /home/pi/Klipper-Adaptive-Flow/auto_flow_defaults.cfg auto_flow_defaults.cfg
ln -sf /home/pi/Klipper-Adaptive-Flow/material_profiles_defaults.cfg material_profiles_defaults.cfg
ln -sf /home/pi/Klipper-Adaptive-Meshing-Purging/Configuration KAMP
ln -sf /home/pi/mainsail-config/mainsail.cfg mainsail.cfg
ln -sf /home/pi/moonraker-timelapse/klipper_macro/timelapse.cfg timelapse.cfg

# Verify all 5 symlinks:
ls -la auto_flow_defaults.cfg material_profiles_defaults.cfg KAMP mainsail.cfg timelapse.cfg
```

**Expected symlink targets:**
| Symlink | Target |
|---------|--------|
| `auto_flow_defaults.cfg` | `/home/pi/Klipper-Adaptive-Flow/auto_flow_defaults.cfg` |
| `material_profiles_defaults.cfg` | `/home/pi/Klipper-Adaptive-Flow/material_profiles_defaults.cfg` |
| `KAMP` | `/home/pi/Klipper-Adaptive-Meshing-Purging/Configuration` |
| `mainsail.cfg` | `/home/pi/mainsail-config/mainsail.cfg` |
| `timelapse.cfg` | `/home/pi/moonraker-timelapse/klipper_macro/timelapse.cfg` |

#### 6d. Create ShakeTune results directory
```bash
mkdir -p ~/printer_data/config/ShakeTune_results/{axes_map,belts,input_shaper,static_freq}
```

### Step 7: Verify the final file layout

The `~/printer_data/config/` directory must contain these files (type indicated):

| File | Type | Notes |
|------|------|-------|
| `printer.cfg` | regular file | Main config with all includes |
| `ebb.cfg` | regular file | EBBCan MCU, extruder, fan, probe, ADXL |
| `rpi.cfg` | regular file | G28 override, Z offset, bed mesh rapid scan |
| `macros.cfg` | regular file | FAN_LOCK/UNLOCK, CALIBRATE_EDDY |
| `auto_flow_defaults.cfg` | **symlink** → Klipper-Adaptive-Flow | DO NOT EDIT |
| `auto_flow_user.cfg` | regular file | User overrides: HF nozzle, 60W, smoothing |
| `material_profiles_defaults.cfg` | **symlink** → Klipper-Adaptive-Flow | DO NOT EDIT |
| `material_profiles_user.cfg` | regular file | User material overrides |
| `sfs_auto_flow_vars.cfg` | regular file | Runtime variables (nvm_offset, dynz bins) |
| `moonraker.conf` | regular file | Server config + update_manager entries |
| `mainsail.cfg` | **symlink** → mainsail-config | Mainsail UI macros |
| `timelapse.cfg` | **symlink** → moonraker-timelapse | Timelapse macros |
| `KAMP/` | **symlink** → KAMP/Configuration | KAMP config directory |
| `crowsnest.conf` | regular file | Webcam streaming |
| `KlipperScreen.conf` | regular file | Display settings |
| `sonar.conf` | regular file | WiFi keepalive (disabled) |
| `ShakeTune_results/` | directory | Shake&Tune output graphs |

### Step 8: Verify printer.cfg include order

The top of `printer.cfg` MUST have includes in this exact order:
```
[include mainsail.cfg]
[include ebb.cfg]
[include rpi.cfg]
[include KAMP/KAMP_Settings.cfg]
[shaketune]

[include auto_flow_defaults.cfg]
[include auto_flow_user.cfg]
[include material_profiles_defaults.cfg]
[include material_profiles_user.cfg]
[gcode_interceptor]
[extruder_monitor]
[include macros.cfg]
```

**Why order matters:**
- `rpi.cfg` must come BEFORE `KAMP/KAMP_Settings.cfg` so the BED_MESH_CALIBRATE rename chain works:
  KAMP wraps → `_BED_MESH_CALIBRATE` (which is rpi.cfg's wrapper) → `BTT_BED_MESH_CALIBRATE` (built-in + METHOD=rapid_scan)
- `auto_flow_defaults.cfg` must come BEFORE `auto_flow_user.cfg`
- `[gcode_interceptor]` and `[extruder_monitor]` are bare sections (no `include`) — they activate klippy extras
- `[shaketune]` is a bare section that activates the Shake&Tune klippy extra

### Step 9: Restart services

```bash
sudo systemctl restart klipper
sleep 8
sudo systemctl restart moonraker
sleep 5
```

### Step 10: Verify printer is ready

```bash
# Check Klipper state via Moonraker API:
curl -s http://localhost:7125/printer/info | python3 -mjson.tool | grep -E 'state|message'
# Expected:
#   "state": "ready",
#   "state_message": "Printer is ready",

# Check for zero errors in log:
LOGSTART=$(grep -n 'Starting Klippy' /home/pi/printer_data/logs/klippy.log | tail -1 | cut -d: -f1)
tail -n +$LOGSTART /home/pi/printer_data/logs/klippy.log | grep -i 'error\|traceback\|unknown command' | grep -vi 'on_error\|TYPE=error\|max_error\|gcode_macro\|variable_'
# Expected: no output (0 errors)

# Verify GCodeInterceptor loaded:
tail -n +$LOGSTART /home/pi/printer_data/logs/klippy.log | grep 'GCodeInterceptor'
# Expected: "GCodeInterceptor: Ready and intercepting G-code"
```

### Step 11: Functional verification

```bash
# Home all axes:
curl -s -X POST 'http://localhost:7125/printer/gcode/script?script=G28'
sleep 20

# Verify homed:
curl -s 'http://localhost:7125/printer/objects/query?toolhead' | python3 -mjson.tool | grep homed_axes
# Expected: "homed_axes": "xyz"

# Test ADXL345 accelerometer:
curl -s -X POST 'http://localhost:7125/printer/gcode/script?script=ACCELEROMETER_QUERY'
sleep 3
curl -s 'http://localhost:7125/server/gcode_store?count=5' | python3 -c '
import json, sys
d = json.load(sys.stdin)
for m in d["result"]["gcode_store"]:
    if "adxl345" in m["message"].lower() or "accel" in m["message"].lower():
        print(m["message"])
'
# Expected: accelerometer values (not "Unknown command" or "communication error")

# Test CAN bus connectivity:
ip -s link show can0 | grep -E 'RX|TX'
# Expected: packets with 0 or very low errors
```

### Step 12: Open Mainsail web UI

Open `http://<PRINTER_IP>` in a browser. Verify:
- Dashboard shows all temperature sensors (extruder, bed, EBB_NTC, raspberry_pi, btt_eddy_mcu)
- Toolhead control works
- No error banners

---

## 6. Systemd Service Configuration (reference)

These should already exist on MainsailOS. Included for verification:

**Klipper service** (`/etc/systemd/system/klipper.service`):
```ini
[Unit]
Description=Klipper 3D Printer Firmware SV1
After=network-online.target
Before=moonraker.service

[Install]
WantedBy=multi-user.target

[Service]
Type=simple
User=pi
RemainAfterExit=yes
WorkingDirectory=/home/pi/klipper
EnvironmentFile=/home/pi/printer_data/systemd/klipper.env
ExecStart=/home/pi/klippy-env/bin/python $KLIPPER_ARGS
Restart=always
RestartSec=10
```

**Klipper env file** (`~/printer_data/systemd/klipper.env`):
```
KLIPPER_ARGS="/home/pi/klipper/klippy/klippy.py /home/pi/printer_data/config/printer.cfg -l /home/pi/printer_data/logs/klippy.log -I /home/pi/printer_data/comms/klippy.serial -a /home/pi/printer_data/comms/klippy.sock"
```

**Enabled services** (all should be `enabled`):
```
crowsnest.service
klipper-mcu.service
klipper.service
KlipperScreen.service
moonraker.service
sonar.service
```

---

## 7. Moonraker Update Manager Entries

The `moonraker.conf` file contains update_manager sections for all plugins. After restore,
Moonraker's Update Manager (in Mainsail → Machine tab) should show:

| Entry | Type | Path | Origin |
|-------|------|------|--------|
| mainsail | web | ~/mainsail | mainsail-crew/mainsail |
| mainsail-config | git_repo | ~/mainsail-config | mainsail-crew/mainsail-config |
| crowsnest | git_repo | ~/crowsnest | mainsail-crew/crowsnest |
| sonar | git_repo | ~/sonar | mainsail-crew/sonar |
| Klippain-ShakeTune | git_repo | ~/klippain_shaketune | Frix-x/klippain-shaketune |
| Klipper-Adaptive-Meshing-Purging | git_repo | ~/Klipper-Adaptive-Meshing-Purging | kyleisah/KAMP |

> **Note**: The Shake&Tune update_manager uses `path: ~/klippain_shaketune` (underscore) while
> the actual clone is at `~/klippain-shaketune` (hyphen). This is intentional — Moonraker
> manages updates through its own path tracking. If updates fail, verify the path matches.

---

## 8. Macro Chain Documentation

### BED_MESH_CALIBRATE chain
```
User calls BED_MESH_CALIBRATE
  → KAMP's [gcode_macro BED_MESH_CALIBRATE] (in KAMP/Adaptive_Meshing.cfg)
    → rename_existing: _BED_MESH_CALIBRATE
    → calculates adaptive mesh_min/max from exclude_object polygons
    → calls _BED_MESH_CALIBRATE (which is rpi.cfg's wrapper)
      → rpi.cfg's [gcode_macro BED_MESH_CALIBRATE]
        → rename_existing: BTT_BED_MESH_CALIBRATE
        → adds METHOD=rapid_scan
        → calls BTT_BED_MESH_CALIBRATE (Klipper built-in)
```

### G28 (Homing) chain
```
User calls G28
  → rpi.cfg's [gcode_macro G28]
    → rename_existing: G28.1
    → calls G28.1 (Klipper built-in homing)
    → if Z was homed: runs PROBE then SET_Z_FROM_PROBE
    → SET_Z_FROM_PROBE calculates Z offset from probe result + nvm_offset
```

### M106/M107 (Fan control) chain
```
User/slicer calls M106
  → auto_flow's [gcode_macro M106] (from auto_flow_defaults.cfg)
    → rename_existing: M106.1
    → applies smart cooling logic
    → calls M106.1 (Klipper built-in fan control)
```
FAN_LOCK in macros.cfg calls M106.1 directly to bypass auto_flow for hardware fan override.

### PRINT_START sequence
```
1. FAN_UNLOCK — ensure slicer has fan control
2. M106 S0 — fan off during heat-up
3. SET_HEATER_TEMPERATURE for bed and extruder
4. TEMPERATURE_WAIT for both
5. G28 — home all (triggers probe + Z offset)
6. BED_MESH_CALIBRATE — adaptive mesh (KAMP → rapid_scan)
7. AT_START MATERIAL=<material> — enable adaptive flow
8. Purge line (G0 X25 Y15, extrude 22mm over 195mm)
```

---

## 9. Calibration Data (do NOT recalibrate unless hardware changes)

### Eddy Probe Calibration
The `printer.cfg` SAVE_CONFIG section contains the full probe_eddy_current calibration table
(97 data points from z=0.05 to z=4.05). This was calibrated at 54.28°C probe temperature.
If the probe or bed hardware changes, recalibrate with `PROBE_EDDY_CURRENT_CALIBRATE CHIP=btt_eddy`.

### PID Tuning
- **Extruder**: Kp=27.121, Ki=2.547, Kd=72.207
- **Bed**: Kp=66.810, Ki=1.185, Kd=941.973

### Runtime Variables (sfs_auto_flow_vars.cfg)
- `nvm_offset = -0.165` — Z offset learned from probing. **This is critical for first-layer accuracy.**
- `material_flow_k = 0.65` — Adaptive flow coefficient for PETG
- 49 `dynz_bin_*` entries — height-based Z adjustment learning data
- `base_print_temp = 225.0` — Base temp for PETG

---

## 10. Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| `Unknown command "M106.1"` | auto_flow not loaded, [gcode_interceptor] missing | Verify printer.cfg has `[gcode_interceptor]` and `[extruder_monitor]` sections |
| `Existing command 'M106' not found in gcode_macro rename` | [fan] section missing (was [fan_generic fan]) | ebb.cfg must have `[fan]` not `[fan_generic fan]` |
| `Option 'filename' in section 'save_variables' already exists` | Duplicate [save_variables] in multiple files | Only auto_flow_defaults.cfg should have [save_variables] |
| CAN `Timer too close` shutdown | CAN bus transient glitch | Run FIRMWARE_RESTART to recover |
| KAMP error `KAMP/./KAMP/Adaptive_Meshing.cfg not found` | KAMP_Settings.cfg includes have wrong paths | Includes inside KAMP_Settings.cfg must use `[include ./Adaptive_Meshing.cfg]` (relative to KAMP dir) |
| `BED_MESH_CALIBRATE` conflict | Both rpi.cfg and KAMP define it | rpi.cfg must be included BEFORE KAMP in printer.cfg |
| Shake&Tune `BELTS_SHAPER_CALIBRATION` unknown | Command renamed in v6.0.0 | Use `COMPARE_BELTS_RESPONSES` instead |

---

## 11. Shake&Tune v6.0.0 Command Reference

| Command | Purpose |
|---------|---------|
| `AXES_SHAPER_CALIBRATION` | Input shaper frequency test (X and Y axes) |
| `COMPARE_BELTS_RESPONSES` | Belt tension comparison (CoreXY A/B belts) |
| `AXES_MAP_CALIBRATION` | Verify accelerometer axes_map orientation |
| `CREATE_VIBRATIONS_PROFILE` | Full vibration profile across speed range |
| `EXCITATE_AXIS_AT_FREQ` | Excite single axis at specific frequency |

Results are saved as PNG graphs in `~/printer_data/config/ShakeTune_results/`.
