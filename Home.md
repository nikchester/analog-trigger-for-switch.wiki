# Analog Trigger for Switch

This fork is [sys-con](https://github.com/o0Zz/sys-con) with **Racing mode**: an analog trigger (RT)
works as an analog throttle in racing games, through the right stick.

## Requirements

- A Nintendo Switch running [Atmosphère](https://github.com/Atmosphere-NX/Atmosphere).
- A USB controller, or a wireless one with its USB receiver. Plug it into the dock, or into the console
  through a USB-C OTG adapter in handheld mode.
- [Ultrahand Overlay](https://github.com/ppkantorski/Ultrahand-Overlay), to toggle Racing mode. Optional:
  you can create and delete the flag file by hand instead.

## Install

1. Download `sys-con-<version>.zip` from the [releases page](https://github.com/nikchester/analog-trigger-for-switch/releases).
2. Extract it to the root of the SD card. Overwrite existing files.
3. Reboot the console.
4. Plug in the controller.

The zip installs:

| Path on the SD card | What it is |
|---|---|
| `/atmosphere/contents/690000000000000D/` | the sysmodule, started at boot |
| `/config/sys-con/config.ini` | controller mappings and global settings |
| `/switch/.packages/sys-con/package.ini` | the Ultrahand package with the Racing mode toggle |
| `/switch/sys-con.nro` | companion app: shows buttons, sticks, motion and rumble |

> **Updating from another sys-con?** Let the zip overwrite `/config/sys-con/config.ini`. An older
> `config.ini` inverts both sticks' Y axis: its stick bindings use the opposite sign. Copy your own
> sections from the old file into the new one if you have any.

## Racing mode

1. Open Ultrahand: **Packages → sys-con → Racing mode**, and switch it on.
2. In the game's control settings, bind **accelerate** to **right stick up**.
3. Press RT: the further you press it, the more throttle the game gets.

While the mode is on, RT no longer sends a ZR press, and the right stick's own up/down is replaced by
the trigger. The stick's left/right, ZL and every other button stay as they are.

The toggle creates or deletes `/config/sys-con/racing.flag`. sys-con checks for the file every half
second, so no reboot is needed, and the mode stays on after a reboot.

Racing mode only changes controllers whose `ZR` is bound to an analog axis in `config.ini`. The shipped
profiles for Xbox, Xbox 360, Xbox One, the Xbox Wireless Adapter, SInput and the `[default]` section
do this. A controller whose ZR is a button (`ZR=8`) keeps it as it is.

## Check that it works

- `/config/sys-con/log.txt` shows `Controller[<vid>-<pid>] plugged !` for your controller.
- It shows `Racing mode on` and `Racing mode off` as you toggle the mode.
- `sys-con.nro`, started from hbmenu through the Album, shows the stick moving as you press RT.

## Bluetooth controllers

sys-con reads USB controllers only. Bluetooth controllers paired through
[MissionControl](https://github.com/ndeadly/MissionControl) bypass it, so Racing mode does not reach them.
A MissionControl build that reads the same `racing.flag` is in progress.

## Uninstall

1. Delete `/atmosphere/contents/690000000000000D/`.
2. Delete `/config/sys-con/`, `/switch/.packages/sys-con/` and `/switch/sys-con.nro`.
3. Reboot the console.
