# OrbiMimic

Official Windows downloads of **OrbiMimic**, a desktop application for designing CubeSat magnetic-field cages and running software-in-the-loop (SIL) simulations of them.

OrbiMimic takes a CubeSat orbit, computes the geomagnetic field the satellite would see along that orbit, and works out the coil currents a cage would need to reproduce that field.

## Download

Download the latest `OrbiMimic-v<version>-Windows-x64.zip` from the **[Releases](https://github.com/shammaej/OrbiMimic/releases)** page.

This repository contains only the released program, not its source code.

## Install and run

1. Extract the whole ZIP file to a folder you can write to (for example Desktop or Documents). Do not run it from inside the ZIP.
2. Open the extracted `OrbiMimic` folder.
3. Double-click `OrbiMimic.exe`.

No installer, administrator rights or Python installation is needed. Keep `OrbiMimic.exe` and the `_internal` folder together. To uninstall, delete the folder.

The program is not code-signed, so Windows SmartScreen may show "Windows protected your PC" on first start. Choose **More info** > **Run anyway** only if you downloaded the ZIP from this repository's Releases page.

## Features

- **Cage design**: square and circular Helmholtz, 3-, 4- and 5-coil Merritt, and custom coils; Biot–Savart field engine; field uniformity over the test volume; power and current estimates.
- **Orbit environment**: Keplerian or J2 orbit propagation; IGRF-14 or WMM-2025 geomagnetic field in NED, ECEF, ECI or LVLH frames.
- **Sun**: Sun vector and eclipse (umbra and penumbra) model.
- **Software-in-the-loop simulation**: field-to-current inversion with current limits.
- **Control Design**: diagonal PI controller with anti-windup, Jury stability check and gain tuning.
- **Projects**: one project file with undo/redo, save, reopen and rerun.
- **Help Center** (F1 or the **?** button) and **global search** (Ctrl+Shift+Space) for tools, parameters and help topics.

## System requirements

- Windows, 64-bit (x64).
- Disk space for the extracted folder (the size is listed in each release).
- A display that can show OpenGL content (used by the 3-D views).

Releases are built and tested on Windows 11 x64. Other Windows versions have not been tested.

## Known limitations

- The hardware tools (calibration, orbit mimicry, real-time hardware-in-the-loop, Sun simulator) have been tested only against simulated instruments and have **not been validated on physical hardware**. They send commands to real instruments when a port is selected.
- The program is not code-signed.

## Licence

MIT License. See [LICENSE](LICENSE).
