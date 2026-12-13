# SaveOrcaKlipper — Voron 2.4 StealthChanger Backup

Personal backup repository for my **Klipper** firmware configurations and **OrcaSlicer** profiles, tailored for a **Voron 2.4 350mm** running a **2-tool StealthChanger** setup.

---

## Hardware & Electronics

* **Printer:** Voron 2.4 (350 × 350 mm build volume, Formbot kit)
* **Toolchanger System:** StealthChanger (2 tools)
* **Toolheads:** A4T (Armchair Heavy Industries) with TZ V6 hotends
* **Mainboard:** BTT Manta M8P v2 + BTT CB1
* **Toolboards:** BTT EBB36 Gen 1 V1.2 (STM32G0B1) over CAN bus

---

## Software & Klipper Stack

* **Firmware:** Klipper
* **Web Interface:** Mainsail
* **Slicer:** OrcaSlicer

### Installed Klipper Extensions
* **klipper-toolchanger-easy** (`jwellman80/klipper-toolchanger-easy`) — Multi-tool management and docking macros
* **Axiscope** (`nic335/Axiscope`) — Camera-assisted tool offset calibration
* **Klippain-Shaketune** (`Frix-x/klippain-shaketune`) — Input shaper & belt resonance diagnostics
* **klipper_tmc_autotune** (`andrewmcgr/klipper_tmc_autotune`) — TMC stepper driver autotuning

---

## Repository Structure

* **`Klipper/config/`**: Full Klipper configuration (`printer.cfg`, toolchanger definitions, CAN bus MCU IDs, macros, and Mainsail/Moonraker settings).
* **`Orca/`**: Custom OrcaSlicer machine, filament, and process presets for multi-tool printing.

---

## Useful References

* **Voron Design** (`VoronDesign/Voron-2`)
* **DraftShift / StealthChanger** (`DraftShift`)
* **Esoterical's CAN Bus Guide** (`canbus.esoterical.online`)
* **Ellis' Print Tuning Guide** (`https://ellis3dp.com`)

---

## Disclaimer
> These files are calibrated specifically for my hardware setup (MCU serials, tool offsets, and input shaper values). Always review and verify pinouts, CAN UUIDs, and tool offsets before using them on another printer.
