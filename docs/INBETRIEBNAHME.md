# Einrichtung und Inbetriebnahme

## Konfigurationsdateien

- [printer-bench.cfg](../config/printer-bench.cfg) bildet den M4P-Prüfstand mit vier manuellen Testachsen, drei PWM-Ausgängen und zwei Temperaturkanälen ab.
- [aether-machine.cfg](../config/aether-machine.cfg) ist der Entwurf für den montierten CoreXY-Drucker. [aether-mainsail.cfg](../config/aether-mainsail.cfg) liefert die zugehörigen Mainsail-Makros.
- [moonraker.conf.example](../config/moonraker.conf.example) zeigt den Update Manager. Die Loopback-Bindung setzt einen lokalen Reverse Proxy für die Weboberfläche voraus.

Setze in der gewählten Druckerkonfiguration den tatsächlichen MCU-Pfad aus `/dev/serial/by-id/` ein. Die Prüfstands- und Maschinenkonfiguration werden jeweils als eigenständige `printer.cfg` verwendet. Für das Maschinenprofil muss die Makrodatei im selben Ordner liegen.

## Reihenfolge am aufgebauten Drucker

1. Prüfe Versorgung, Lüfterpolung und Steckplatzbelegung. Teste Lüfter und Motoren am Prüfstand einzeln und dokumentiere die Richtung.
2. Miss den Z-Hub pro Umdrehung. Prüfe die Verfahrgrenzen, die DIAG-Signale und die mechanische Position der Probe. Der Maschinenentwurf sperrt Homing bis zur Freigabe.
3. Übernimm die Kennlinien der tatsächlich verbauten Sensoren und prüfe die Zuordnung zu Bett und Hotend vor dem ersten Heiztest. Kalibriere Heizungen und Probe am Aufbau.
4. Prüfe nach dem Homing Bed Mesh, Extrusionsweg und Kühlung. Input Shaper und TMC Autotune folgen am betriebsbereiten Drucker.

## Quellen

Das Maschinenprofil basiert auf der [Aether-Originalkonfiguration](https://github.com/antithesisengineering/Antithesis-Aether-MK1.1/blob/main/CONFIGS/printer.cfg), Blob `68a5fc8156b41d12890caf3776d5f6b07453cca6`. Die Mainsail-Makros stammen aus [mainsail-config](https://github.com/mainsail-crew/mainsail-config/tree/ff3869a621db17ce3ef660adbbd3fa321995ac42), Datei `client.cfg`. Beide Quellen verwenden GPL-3.0.

- [BTT Manta M4P](https://github.com/bigtreetech/Manta-M4P)
- [Kalico](https://docs.kalico.gg/) und [Moonraker](https://moonraker.readthedocs.io/)
- [TMC Autotune](https://github.com/andrewmcgr/klipper_tmc_autotune)
