# Setup and Commissioning

## Board reference

[**BIGTREETECH Manta M4P V2.1 connector diagram and pinout**](manta-m4p/README.md)

## Configuration files

- [printer-bench.cfg](../config/printer-bench.cfg) covers the M4P bench setup with four manual steppers, three PWM outputs and two temperature inputs.
- [aether-machine.cfg](../config/aether-machine.cfg) is the draft for the assembled CoreXY printer. [aether-mainsail.cfg](../config/aether-mainsail.cfg) supplies the Mainsail macros.
- [moonraker.conf.example](../config/moonraker.conf.example) shows the update manager settings. Its loopback binding assumes a local reverse proxy for the web interface.

Substitute your actual MCU path from `/dev/serial/by-id/`. Use the selected bench or machine file as a standalone `printer.cfg`. Keep the macro file alongside the machine profile.

## Commissioning order

1. Check supply voltage, fan polarity and connector assignments. Test each motor and fan individually and record the motor directions.
2. Measure Z travel per revolution. Check travel limits, DIAG signals and probe position. The machine profile keeps homing disabled until these checks are complete.
3. Verify the installed sensor curves and heater assignments before heating. Calibrate the heaters and probe on the assembled printer.
4. After homing, check bed mesh, extrusion and cooling. Tune Input Shaper and TMC Autotune on the working machine.

## Sources

The machine profile is derived from the [Aether reference configuration](https://github.com/antithesisengineering/Antithesis-Aether-MK1.1/blob/main/CONFIGS/printer.cfg), blob `68a5fc8156b41d12890caf3776d5f6b07453cca6`. The Mainsail macros are from [mainsail-config](https://github.com/mainsail-crew/mainsail-config/tree/ff3869a621db17ce3ef660adbbd3fa321995ac42), file `client.cfg`. Both sources use GPL-3.0.

- [BTT Manta M4P](https://github.com/bigtreetech/Manta-M4P)
- [Kalico](https://docs.kalico.gg/) and [Moonraker](https://moonraker.readthedocs.io/)
- [TMC Autotune](https://github.com/andrewmcgr/klipper_tmc_autotune)
