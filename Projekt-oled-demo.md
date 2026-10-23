# oled-demo

Funktionstest für Boards mit kleinem OLED:
[ESP32-C3 mit 0,42″-OLED](ESP32-C3-mit-0-42-OLED) (72×40),
[Heltec WiFi Kit 8](Heltec-WiFi-Kit-8) (128×32) und ein externes
0,96″-SSD1306 (128×64, I2C) am [DOIT DevKit V1](DOIT-ESP32-DevKit-V1-30-Pins)
oder [NodeMCU](NodeMCU-V2-ESP8266-ESP-12E-F).

```bash
cd projects/oled-demo
pio run -e esp32c3_oled      -t upload -t monitor
pio run -e heltec_wifi_kit_8 -t upload -t monitor
pio run -e doit_devkit_v1    -t upload -t monitor   # externes OLED an SDA 21 / SCL 22
pio run -e nodemcuv2         -t upload -t monitor   # externes OLED an D2 / D1
```

| Anzeige (je 3 s)    | Inhalt                                    | Was wird geprüft?                         |
|---------------------|-------------------------------------------|-------------------------------------------|
| beim Start (2 s)    | Rahmen + Diagonalen über die ganze Fläche | Treiber und Größe richtig, kein Versatz   |
| Seite 1             | Board, Chip, Flash-Größe, MAC             | richtiges Board/Env, Flash erkannt        |
| Seite 2             | Anzahl WLANs, stärkstes Netz mit dBm      | WLAN-Funk und Antenne                     |
| Seite 3             | Laufzeit, freier Heap, LED-Pin            | läuft stabil, keine Neustarts             |

Die Onboard-LED leuchtet während des WLAN-Scans (alle 30 s). Alle Ausgaben erscheinen
zusätzlich im seriellen Monitor. Beim 128×32-Display fehlt jeweils die 4. Zeile.

Display-Pins und -Größe kommen aus `boards/boards.ini` (`OLED_SDA_PIN`, `OLED_SCL_PIN`,
`OLED_RST_PIN`, `OLED_WIDTH`, `OLED_HEIGHT`). Bleibt das Display dunkel, dort die
Pins prüfen (beim Heltec je nach Revision verschieden).


---
<sub>Automatisch erzeugt aus [`projects/oled-demo/README.md`](https://github.com/tripledewey-ctrl/esp/blob/main/projects/oled-demo/README.md). Änderungen bitte im Repo vornehmen.</sub>
