# Inkless

Web-App zum Drucken von Bildern und Text auf **Phomemo**-Thermodruckern, direkt im Browser über Bluetooth. Keine Installation nötig.

**Öffnen:** https://labtoso.github.io/phomemo-Web-Print/

## Funktionen

- Bild aus Galerie, Kamera, per Drag & Drop oder Einfügen (Strg+V)
- Bild direkt auf dem Etikett verschieben und zoomen (Ziehen, zwei Finger, Mausrad, Eckgriff), Drehen, Spiegeln, Zuschneiden
- Etikettlänge automatisch oder fest, Ansicht „Original“ oder „Druckansicht“
- Rastermodi: Floyd-Steinberg, Atkinson, Stucki, Bayer, Schwellwert
- Helligkeit, Kontrast, Gamma, Schärfe, Invertieren
- Text mit Schriftarten, Größe, Ausrichtung, Rahmen, Emojis; über, unter oder auf dem Bild
- Live-Vorschau in echter Druckauflösung (384 Punkte = 48 mm, 203 dpi)
- Druckdichte, Kopien, Rand und Vorschub
- Akkuanzeige sowie Meldungen bei fehlendem Papier, offenem Deckel oder überhitztem Druckkopf
- Als App installierbar (PWA), Einstellungen werden gespeichert

## Neu in Version 2

- Unterstützte Modelle mit automatischer Erkennung: T02, M02/M02S/M02X, M02 Pro, M03, M04S/M04AS, M110/M120, M200, M220/M221, M250/M260 (in den Einstellungen änderbar). D30/D35, P12 und die Versandetiketten-Drucker werden noch nicht unterstützt.

- Weiß auf Schwarz: für Bilder, Texte und auf Wunsch das ganze Etikett
- Bilder und Formen frei dehnen und stauchen (Seitengriffe)
- Formen (Rechteck, Kreis, Linie), Kopieren, Nach vorn, Rückgängig und Wiederholen
- Vorlagen: To-do-Liste, Datum, Glückskeks, Namensschild, Umzugskarton, Preisschild
- Druckvorschau zeigt die gewählte Dichte, Vorschub vor und nach dem Druck einstellbar
- Deutsch und Englisch, automatisch nach Browsersprache (in den Einstellungen umschaltbar)
- Text mit Rahmen, Banner-Modus, Testdruck

## Voraussetzungen

Web Bluetooth: Chrome oder Edge auf Android, Windows, macOS, ChromeOS oder Linux.
Safari/iPhone unterstützt kein Web Bluetooth (Ausweg: Browser-App „Bluefy“).

## Protokoll

- BLE-Service `0xFF00`, Schreib-Kanal `0xFF02` (Write without Response), Meldungen `0xFF03`
- Akku abfragen: `1F 11 08`, Antwort `1A 04 <Prozent>`
- Start: `1B 40` (ESC @), `1B 61 01` (zentriert), `1F 11 02 <Dichte>`
- Bilddaten: `1D 76 30 00 30 00 <Zeilen> 00` + 48 Byte pro Zeile, max. 255 Zeilen pro Block
- Ende: Vorschub `1B 4A n`, dann `1B 64 02 1B 64 02 1F 11 08 1F 11 0E 1F 11 07 1F 11 09`
- Übertragung in 128-Byte-Paketen mit 20 ms Pause

Unter „Drucker → Erweitert“ gibt es ein alternatives ESC/POS-Protokoll und langsamere Übertragung, falls der Druck nicht sauber klappt.

Grundlage: [vivier/phomemo-tools](https://github.com/vivier/phomemo-tools) und [transcriptionstream/phomymo](https://github.com/transcriptionstream/phomymo).
