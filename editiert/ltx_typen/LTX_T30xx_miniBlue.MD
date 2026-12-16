# LTX miniBlue – Typ 3000, 3001 und 3010

[← Zur LTX-Dokumentationsübersicht](../ltx_docu_dateiliste.md)

> [!NOTE]
> Dieses Dokument beschreibt die Hardware und die gerätespezifischen Besonderheiten der miniBlue-Logger. Allgemeine Kommandos und Parameter stehen in der [Kommando-Referenz](../ltx_kommandos/LTX_Kommandos.md) und der [Parameter-Referenz](../ltx_parameter/ltx_parameter_referenz.md). Konfiguriert werden die Logger mit der [BlueShell](https://geo-precision.com/media/software/BlueShell/BlueShell28fc.html).

Die **miniBlue**-Logger sind sehr kompakte, batteriebetriebene Datenlogger ohne Funkmodem. Sie zeichnen Messwerte lokal auf; Konfiguration, Diagnose und Datenabruf erfolgen vor Ort per Bluetooth Low Energy (BLE) mit der BlueShell. Die Varianten unterscheiden sich in der Sensorschnittstelle, im Gehäuse und in der Energieversorgung.

## Varianten im Überblick

| Typ | Bezeichnung | Sensorik | Messkanäle | Versorgung |
|---|---|---|---|---|
| 3000 | miniBlue I2C/UART | fest angeschlossener I²C- oder UART-Sensor | bis zu 10 | 1 × 1,5-V-AA-Zelle |
| 3001 | miniBlue 2W | 2W-Sensorketten (2-Wire) | bis zu 48 | 1 × 1,5-V-AA-Zelle |
| 3010 | miniBlue Flat | eingebauter Sensor SHT45 für Temperatur und relative Feuchte | bis zu 10 | 1 × Knopfzelle CR2450N |

Jeder Typ benötigt seine eigene Firmware, siehe [Firmware](#firmware).

## Gemeinsame Merkmale

- kompaktes, batteriebetriebenes Gerät ohne Funkmodem
- lokaler Messwertspeicher, 8 MB, Ring- oder Linearspeicherbetrieb
- BLE für Konfiguration, Diagnose und lokalen Datenzugriff
- Bedienung mit der Web-App (PWA) [BlueShell](https://geo-precision.com/media/software/BlueShell/BlueShell28fc.html)
- präzise Echtzeituhr für den Messtakt
- Housekeeping-Werte: Batteriespannung, Batteriestand, interne Temperatur und verbrauchtes Energiebudget

## Technische Daten

| Eigenschaft | Typ 3000 | Typ 3001 | Typ 3010 |
|---|---|---|---|
| Bezeichnung | miniBlue I2C/UART | miniBlue 2W | miniBlue Flat |
| Sensorschnittstelle | I²C oder UART | 2-Wire (2W) | eingebauter Sensor SHT45, Temperatur und relative Feuchte, siehe [Sensor](#sensor-typ-3010) |
| Anzahl Messkanäle | bis zu 10 | bis zu 48 | bis zu 10 |
| Messintervall (Werkseinstellung) | 600 s | 600 s | 3600 s |
| Messintervall (Bereich) | 10 bis 86.400 s | 10 bis 86.400 s¹ | 10 bis 86.400 s |
| Funkmodem | keines | keines | keines |
| Lokale Kommunikation | BLE | BLE | BLE |
| Lokaler Speicher | 8 MB | 8 MB | 8 MB |
| Batterie | 1 × 1,5 V AA, Lithium dringend empfohlen | 1 × 1,5 V AA, Lithium dringend empfohlen | 1 × Lithium-Knopfzelle CR2450N, 3 V, Rechenbasis 500 mAh |
| Sensoranschluss | Sensor fest verbunden | 3-polige M8-Buchse | keiner, Sensor eingebaut |
| Gehäuse | Rundgehäuse, POM, weiß, IP69 | Rundgehäuse, POM, weiß, IP69 | ABS, IP20 (nicht spritzwassergeschützt) |
| Abmessungen | Ø 20 mm × 130 mm | Ø 20 mm × 130 mm (ohne Stecker) | 42 mm × 62 mm × 16 mm |
| Betriebstemperatur | −40 bis +80 °C; mit Batterie −40 bis +60 °C | −40 bis +80 °C; mit Batterie −40 bis +60 °C | −40 bis +80 °C |

¹ Beim Typ 3001 muss das Messintervall länger sein als die Messdauer aller angeschlossenen Sensoren, siehe [Energie und Laufzeit](#energie-und-laufzeit).

> [!IMPORTANT]
> Typ 3000 und 3001: Die Elektronik ist für −40 bis +80 °C ausgelegt. Der nutzbare Bereich wird durch die AA-Batterie auf maximal +60 °C begrenzt. Wegen des weiten Temperaturbereichs wird eine **Lithium-AA-Zelle** dringend empfohlen; Alkali-Zellen verlieren bei Kälte deutlich an Kapazität.

## miniBlue 2W (Typ 3001)

Der Typ 3001 ist der miniBlue für **2W-Sensorik**. Die 2W-Sensorkette wird direkt am Logger angeschlossen; ein zusätzliches SDI-12-Interface ist nicht erforderlich.

### Anschluss

Die 2W-Sensorkette wird an der **3-poligen M8-Buchse** angeschlossen. Zulässige Leitungslängen, Topologie und Sensoranzahl je Kette sind in der [2W-Spezifikation (Datenblatt Typ 410, PDF)](https://joembedded.de/x3/ltx_firmware/Open-SDI12-Blue-Sensors/0410_W2_Wire/osx_2wire.pdf) festgelegt.

### Kurz-Inbetriebnahme

Die Messkanäle werden nicht von Hand angelegt, sondern aus den am Bus gefundenen Sensoren erzeugt. Dazu genügen zwei Kommandos, eingegeben in der BlueShell:

| Kommando | Funktion |
|---|---|
| `ts` | 2W-Bus durchsuchen. Die gefundenen Sensoren werden in der Reihenfolge ihrer gespeicherten Position aufgelistet und zur Kontrolle einmal gemessen. |
| `tw` | Aus dem letzten `ts` die Messkanäle anlegen und dauerhaft speichern. |

Ablauf:

1. Sensorkette an der M8-Buchse anschließen.
2. Logger per BLE mit der BlueShell verbinden.
3. `ts` eingeben und prüfen, ob Anzahl, Reihenfolge und Messwerte der Sensoren stimmen.
4. `tw` eingeben. Die Messkanäle werden angelegt und gespeichert.
5. Mit `e` eine Testmessung auslösen und die Kanalwerte kontrollieren.
6. Messintervall bei Bedarf anpassen, z. B. `xip600` und `xWrite` (siehe [Kommando-Referenz](../ltx_kommandos/LTX_Kommandos.md)).

```text
ts
tw
e
```

> [!IMPORTANT]
> `tw` ersetzt **alle** bisherigen Messkanäle. Ein zusätzlicher oder getauschter Sensor wird erst gemessen, nachdem `ts` und `tw` erneut ausgeführt wurden.

Alle weiteren 2W-Kommandos stehen in der [Kommando-Referenz, Abschnitt „2W-Kommandos“](../ltx_kommandos/LTX_Kommandos.md#2w-kommandos-nur-typ-3001).

### Energie und Laufzeit

Strom und Dauer eines kompletten Messzyklus (Aufwachen, Bus einschalten, Messung auslösen und auslesen, Bus abschalten, Werte speichern, Einschlafen), gemessen am Typ 3001:

| Messung | mittlerer Strom | Dauer | Energie je Messung |
|---|---:|---:|---:|
| 1 Sensor | 7,33 mA | 1,1 s | ca. 8,1 mAs |
| 8 Sensoren | 12,14 mA | 2,0 s | ca. 24,3 mAs |

Der Ruhestrom zwischen zwei Messungen beträgt **ca. 80 µA** (BLE nicht verbunden). Die Messdauer hängt von Sensortyp und Sensoranzahl ab.

Beispielrechnung, Batteriekapazität vorsichtig mit 2000 mAh angesetzt:

| Konfiguration | Messintervall | mittlerer Strom | rechnerische Laufzeit |
|---|---:|---:|---:|
| 1 Sensor | 1 h | ca. 82 µA | ca. 2,8 Jahre |
| 8 Sensoren | 1 h | ca. 87 µA | ca. 2,6 Jahre |

> [!NOTE]
> Die Werte sind Richtwerte. BLE-Verbindungen, Selbstentladung, Batteriechemie und Temperatur verringern die tatsächliche Laufzeit.

## miniBlue I2C/UART (Typ 3000)

Typ 3000 ist der miniBlue mit fest angeschlossenem digitalem Sensor (I²C oder UART). Der Sensor wird werkseitig passend zur Anwendung montiert und eingerichtet. Typische Anwendungen sind Präzisions-Temperaturmessung sowie Druck- und Pegelmessung.

## miniBlue Flat (Typ 3010)

Typ 3010 ist die flache miniBlue-Variante im ABS-Gehäuse mit eingebautem Sensor für Temperatur und relative Luftfeuchte. Die Versorgung erfolgt über eine Knopfzelle CR2450N. Das Gehäuse ist nicht spritzwassergeschützt; Typ 3010 ist für Innenräume und geschützte Umgebungen vorgesehen, z. B. Lager-, Transport- oder Raumklimaüberwachung.

### Sensor (Typ 3010)

Eingebaut ist der digitale Feuchte- und Temperatursensor **Sensirion SHT45-AD1F-R2** mit integrierter PTFE-Membran. Zusätzlich schützt eine **Sensirion-Filterkappe SF2** (PTFE-Membran, Porengröße 1,5 µm) den Sensor vor Staub und Partikeln.

| Messgröße | Messbereich | Genauigkeit typisch | Genauigkeit maximal | Auflösung |
|---|---|---|---|---|
| Relative Feuchte | 0 bis 100 %RH | ±1,0 %RH (20 bis 80 %RH, 25 °C) | ±2,0 %RH (0 bis 90 %RH, 25 °C) | 0,01 %RH |
| Temperatur | −40 bis +80 °C (Gerät) | ±0,1 °C (ca. 0 bis +60 °C) | ±0,3 °C | 0,01 °C |

Weitere Kenndaten laut Hersteller:

- Ansprechzeit (τ63) des Sensorelements: Feuchte 4 s, Temperatur 2 s
- Hysterese Feuchte: ±0,8 %RH bei 25 °C
- Langzeitdrift typisch: < 0,2 %RH pro Jahr und < 0,03 °C pro Jahr

> [!NOTE]
> Die Genauigkeitsangaben stammen aus dem Herstellerdatenblatt und gelten für das Sensorelement. Gehäuse und Filterkappe verlängern die Ansprechzeit im Gerät. Die beste Genauigkeit erreicht der Sensor bei 5 bis 60 °C und 20 bis 80 %RH. Längerer Betrieb über 80 %RH kann das Feuchtesignal vorübergehend verschieben (z. B. +3 %RH nach 60 h); zurück im Normalbereich erholt sich der Sensor selbst.

## Firmware

| Typ | Firmware | Archivordner |
|---|---|---|
| 3000 | [`firmware_typ3000_miniBlue_i2c_uart_1v4.sec`](https://joembedded.de/x3/ltx_firmware/LTX-Loggers/Minilogger_CPU32/Typ3000_miniBlue_i2c_uart/firmware_typ3000_miniBlue_i2c_uart_1v4.sec) | [Typ 3000](https://joembedded.de/x3/ltx_firmware/index.php?dir=LTX-Loggers/Minilogger_CPU32/Typ3000_miniBlue_i2c_uart) |
| 3001 | [`firmware_typ3001_miniBlue_2W_1v0.sec`](https://joembedded.de/x3/ltx_firmware/LTX-Loggers/Minilogger_CPU32/Typ3001_miniBlue_2W/firmware_typ3001_miniBlue_2W_1v0.sec) | [Typ 3001](https://joembedded.de/x3/ltx_firmware/index.php?dir=LTX-Loggers/Minilogger_CPU32/Typ3001_miniBlue_2W) |
| 3010 | [`firmware_typ3010_miniBlueflat_Coincell_1v0.sec`](https://joembedded.de/x3/ltx_firmware/LTX-Loggers/Minilogger_CPU32/Typ3010_miniBlue_flat_Coincell/firmware_typ3010_miniBlueflat_Coincell_1v0.sec) | [Typ 3010](https://joembedded.de/x3/ltx_firmware/index.php?dir=LTX-Loggers/Minilogger_CPU32/Typ3010_miniBlue_flat_Coincell) |

Vor einem Update müssen Gerätetyp und Dateiname geprüft werden; die drei Typen sind nicht untereinander austauschbar. Die `.sec`-Datei wird mit der Funktion „Firmware-Update“ der BlueShell übertragen und installiert. Eine typenübergreifende Liste steht in der [Firmware-Übersicht](firmware_uebersicht.md).

## Weiterführende Dokumentation

- [Logger-Hardwareübersicht](logger_Zusammenfassung.md)
- [Firmware-Übersicht](firmware_uebersicht.md)
- [LTX-Kommando-Referenz](../ltx_kommandos/LTX_Kommandos.md)
- [Parameter-Referenz](../ltx_parameter/ltx_parameter_referenz.md)
- [BlueShell](https://geo-precision.com/media/software/BlueShell/BlueShell28fc.html)
- [2W-Spezifikation (Datenblatt Typ 410, PDF)](https://joembedded.de/x3/ltx_firmware/Open-SDI12-Blue-Sensors/0410_W2_Wire/osx_2wire.pdf)

---

*Kurz-Datenblatt · Stand: Dezember 2026 · Technische Änderungen vorbehalten*

**Firmware- und Datenblatt-Archiv:** [https://joembedded.de/x3/ltx_firmware/index.php](https://joembedded.de/x3/ltx_firmware/index.php)
