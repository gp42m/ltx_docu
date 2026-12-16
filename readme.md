![LTX-Logger](./editiert/img/header.jpg)

# LTX-Logger – Dokumentation

Technische Dokumentation für die LTX-Datenlogger-Serie (Typen 1500–3010) mit SDI-12-Unterstützung und optionaler Kommunikation über BLE, LTE, LTE-M, NB-IoT und LoRaWAN.

**Vollständige Dateiübersicht:** [editiert/ltx_docu_dateiliste.md](./editiert/ltx_docu_dateiliste.md)

---

## Wesentliche Dokumente im Überblick

| Dokument | Thema |
|---|---|
| [logger_Zusammenfassung.md](./editiert/ltx_typen/logger_Zusammenfassung.md) | Gerätetypen, Hardware, Funkoptionen |
| [firmware_uebersicht.md](./editiert/ltx_typen/firmware_uebersicht.md) | Firmware-Ablage, Web-Mirror und Typ-1800/1801-Firmware |
| [LTX_T1720_LoRaWAN.MD](./editiert/ltx_typen/LTX_T1720_LoRaWAN.MD) | Datenblatt LTX Typ 1720 mit LoRaWAN |
| [LTX_T30xx_miniBlue.MD](./editiert/ltx_typen/LTX_T30xx_miniBlue.MD) | Datenblatt miniBlue Typ 3000, 3001 (2W) und 3010 |
| [ltx_lorawan_howto.md](./editiert/ltx_lorawan_howto/ltx_lorawan_howto.md) | LoRaWAN-Inbetriebnahme mit TTN oder ChirpStack und LTX Microcloud |
| [sdi12_sensors.md](./editiert/sdi12_sensors.md) | Aktuelle Open-SDI12-Blue-Sensoren, Interfaces, Datenblätter und Sensor-Firmware |
| [blx_commands.md](./editiert/blx_dashboard/blx_commands.md) | BLX Dashboard – SysCommands, BLE-App |
| [LTX_Kommandos.md](./editiert/ltx_kommandos/LTX_Kommandos.md) | Alle Kommandos (BLE, UART, LoRa, Mobilfunk) |
| [diagnose_fehlerbehebung_howto.md](./editiert/diagnose_fehlerbehebung/diagnose_fehlerbehebung_howto.md) | Diagnose und Fehlerbehebung mit Debug-UART und SDI-12-Terminal |
| [ltx_parameter_referenz.md](./editiert/ltx_parameter/ltx_parameter_referenz.md) | Parameterdateien, Konfiguration |
| [ltx_fileformat_edt.md](./editiert/ltx_datenfiles/ltx_fileformat_edt.md) | EDT-Messdatenformat, Payload-Decoding |
| [ltx_lora_at_kommandos.md](./editiert/lora/ltx_lora_at_kommandos.md) | LoRaWAN-AT-Kommandos |
| [lora_payload.md](./editiert/lora/lora_payload.md) | LoRa-Payload, Uplink/Downlink |
| [energie_vergleich.md](./editiert/lora/energie_vergleich.md) | LoRa-Modul-Stromvergleich |
| [jesfs_zusammenfassung.md](./editiert/ltx_filesystem/jesfs_zusammenfassung.md) | JesFS-Dateisystem |
| [mobileErrors.md](./editiert/ltx_mobile/mobileErrors.md) | Mobilfunk-Fehlercodes |
| [mobilfunk_metadaten.md](./editiert/ltx_mobile/mobilfunk_metadaten.md) | Mobilfunk-Metadaten |

---

## Anschliessbare Sensoren

Eine kompakte Beschreibung aller aktuellen Typen mit direkten Datenblatt-Links steht in der
[Open-SDI12-Blue-Sensorübersicht](./editiert/sdi12_sensors.md). Das vollständige Web-Archiv
enthält zusätzlich Firmware und Zusatzdateien:
[Open-SDI12-Blue-Sensors im LTX-Archiv](https://joembedded.de/x3/ltx_firmware/index.php?dir=./Open-SDI12-Blue-Sensors).

Es können zusätzlich alle anderen SDI-12-V1.3-kompatiblen Sensoren angeschlossen werden.

---

## Informationen zu relevanten Webseiten

Im Verzeichnis [`web/`](./web/) liegen kompakte, KI-taugliche Zusammenfassungen relevanter externer Webseiten, darunter die [GEOprecision-Übersicht](./web/wwwgeoprec.md) und die [Thermistor-String-Dokumentation](./web/wwwthermistorstring.md). Diese Dateien dienen als kuratierte Quellen für die Suchindexierung und erleichtern das Auffinden von Hersteller-, Produkt- und Unternehmensinformationen.

---

**Firmware- und Datenblatt-Archiv:** [https://joembedded.de/x3/ltx_firmware/index.php](https://joembedded.de/x3/ltx_firmware/index.php)

*Stand: Juli 2026 – V0.7*

