# Remonitor: Alarmmonitor mit dem Raspberry Pi

Remonitor zeigt AMweb von Alamos im Vollbild auf einem Fernseher oder Monitor, zum Beispiel im Gerätehaus der Feuerwehr. Die Einrichtung läuft über ein Formular und einen Befehl am Raspberry Pi. Kostenlos und ohne Konto nutzbar.

**[Monitor einrichten](https://remonitor.florian-spengler.de/schnellstart)** | **[Ausführliche Anleitung](https://remonitor.florian-spengler.de/anleitung)**

<!-- Hier ein Foto oder Bildschirmfoto einfügen, ohne echte Einsatzdaten:
![AMweb auf einem Fernseher mit Remonitor](bilder/remonitor.jpg) -->

## Funktionen

- AMweb im Vollbild, ohne Mauszeiger und Browserleisten
- Meldet sich nach jedem Neustart selbst bei AMweb an
- Schaltet den Bildschirm nach Zeitplan über HDMI-CEC ein und aus
- Weckt den Bildschirm bei Alarm, ausgelöst aus dem FE2-Alarmablauf
- Lädt eine hängende Seite neu und startet bei Bedarf Browser oder Gerät neu
- Installiert wöchentlich Systemupdates und meldet Störungen auf Wunsch per E-Mail

## Voraussetzungen

- Raspberry Pi 4 (ab 2 GB) oder Raspberry Pi 5 mit offiziellem Netzteil
- Speicherkarte ab 16 GB
- Fernseher oder Monitor mit HDMI, am besten mit HDMI-CEC
- AMweb-Lizenz und die Zugangsdaten aus FE2

## Einrichtung

1. Raspberry Pi OS Lite (64-bit) mit dem Raspberry Pi Imager auf die Speicherkarte schreiben.
2. Das [Formular](https://remonitor.florian-spengler.de/schnellstart) ausfüllen. Sie bekommen einen Befehl mit einem Code, der einmal gilt.
3. Den Befehl am Raspberry Pi eintippen. Nach dem Neustart erscheint AMweb.

## Quellcode

Dieses Repository enthält die Beschreibung und nimmt Fragen und Fehlermeldungen auf. Der Quellcode der Plattform ist nicht öffentlich.

## Fragen und Fehler

Bitte unter [Issues](../../issues) melden oder an kontakt@florian-spengler.de schreiben. **Keine Passwörter, AMweb-IDs, Weckruf-Adressen oder Einsatzdaten veröffentlichen**, auch nicht auf Bildschirmfotos. Es gibt keine Supportzusage.

## Wichtig

Remonitor zeigt Alarme nur an. Es ist kein Alarmierungsweg und ersetzt keine Meldeempfänger, Sirenen oder Vorgaben der Leitstelle.

Remonitor ist ein unabhängiges Projekt von [IT Florian Spengler](https://florian-spengler.de/) und kein Produkt der Alamos GmbH. AMweb, FE2 und Alamos sind Marken der Alamos GmbH.
