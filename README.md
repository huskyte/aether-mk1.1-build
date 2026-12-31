# Aether MK1.1 – Desktop Prototyping Printer

The Ston3D I had planned on never arrived, and I still need a small printer on my office desk. The goal is to send it a prototype and get back to work without having to set up the printer for every job. If the Aether works out, I'd also like to take it to the Repair Café to print small replacement parts for people on the spot.

## The build

I'm building on the [Antithesis Aether MK1.1](https://github.com/antithesisengineering/Antithesis-Aether-MK1.1). Its CoreXY mechanism moves the bed in X and Y, while the toolhead moves in Z. My build combines the aluminium gantry and internal 24 V power supply with parts from a Voron V0.2 and a Manta M4P with a CM4. I'm starting with a Fluxheat V6 ALPS-1.1 and an Orbiter v2.5.

## Repair Café operation

The planned setup is a password-protected Wi-Fi access point hosted by the Aether at boot. At the Repair Café, the operator joins the printer's Wi-Fi from a laptop, opens Mainsail at a fixed local IP address, and uploads G-code. PrusaSlicer can use the same address through Moonraker's OctoPrint compatibility. Printing runs from the CM4's local storage and continues if the laptop disconnects. The setup works without venue Wi-Fi or internet. Ethernet remains the normal office connection.

Before enabling the hotspot, verify that the installed CM4 has Wi-Fi. A CM4 without Wi-Fi requires a Linux-compatible USB adapter that supports access point mode. Test reception with the electronics enclosure closed. If the enclosure attenuates the signal, allow for an external antenna feedthrough in the fitted port panel.

The hotspot is planned. Commissioning will verify automatic startup after a reboot, access to Mainsail and upload from PrusaSlicer with Ethernet disconnected, and continued printing after the laptop disconnects.

## Build status

All four motors and all five fans worked on the bench. The Misumi extrusions and Orbiter v2.5 are here, and I’ve started printing parts for the build. Mechanical assembly and the first test print on the Aether are still ahead. Ease of use at the office and portability for the Repair Café are goals to test on the finished machine.

- [Bill of materials](BOM.md)
- [Build diary](docs/BAUTAGEBUCH.md)
- [Configuration and commissioning](docs/INBETRIEBNAHME.md)
- [CAD and printable parts](cad/README.md)
- [Licence](LICENSE)
