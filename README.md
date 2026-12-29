![Remonitor: Alarmmonitor fürs Gerätehaus mit Raspberry Pi und AMweb (AMweb in der Ruheansicht)](bilder/banner.png)

# Alarmmonitor mit dem Raspberry Pi

Remonitor zeigt AMweb von Alamos im Vollbild auf einem Fernseher, zum Beispiel im Gerätehaus der Feuerwehr. Sie füllen ein Formular aus und tippen am Raspberry Pi einen Befehl ein. Kostenlos und ohne Konto.

### [Monitor jetzt einrichten](https://remonitor.florian-spengler.de/schnellstart)

[Ausführliche Anleitung](https://remonitor.florian-spengler.de/anleitung) · [Häufige Fragen](https://remonitor.florian-spengler.de/anleitung#fragen) · [Problem melden](../../issues)

## Was Remonitor übernimmt

| Aufgabe | Was passiert |
|---|---|
| **Anmeldung** | Meldet sich nach jedem Neustart selbst bei AMweb an, ohne Tastatur |
| **Bildschirm** | Schaltet den Fernseher nach Zeitplan über HDMI-CEC ein und aus |
| **Weckruf** | Schaltet ihn bei Alarm wieder ein, ausgelöst aus dem FE2-Alarmablauf |
| **Selbsthilfe** | Lädt eine hängende Seite neu, startet notfalls Browser oder Gerät neu |
| **Wartung** | Installiert jede Woche Systemupdates |
| **Meldungen** | Schickt Störungen auf Wunsch per E-Mail |

## In drei Schritten zum Alarmmonitor

1. **Karte schreiben.** Raspberry Pi OS Lite (64-bit) mit dem [Raspberry Pi Imager](https://www.raspberrypi.com/software/) auf die Speicherkarte bringen.
2. **Formular ausfüllen.** Im [Schnellstart](https://remonitor.florian-spengler.de/schnellstart) die AMweb-Daten eintragen. Sie bekommen einen Befehl mit einem Code, der einmal gilt.
3. **Befehl eintippen.** Nach dem Neustart erscheint AMweb auf dem Bildschirm.

<details>
<summary><b>Was Sie dafür brauchen</b></summary>

- Raspberry Pi 4 (ab 2 GB) oder Raspberry Pi 5 mit offiziellem Netzteil
- Speicherkarte ab 16 GB
- Fernseher oder Monitor mit HDMI, am besten mit HDMI-CEC
- USB-Tastatur und einen Rechner mit Kartenleser für die Einrichtung
- AMweb-Lizenz und die Zugangsdaten aus FE2

</details>

> [!IMPORTANT]
> Remonitor zeigt Alarme nur an. Es ist kein Alarmierungsweg und ersetzt keine Meldeempfänger, Sirenen oder Vorgaben der Leitstelle.

## Fragen und Fehler

Schreiben Sie ein [Issue](../../issues) oder eine E-Mail an kontakt@florian-spengler.de. Es gibt keine Supportzusage.

> [!CAUTION]
> Issues sind öffentlich. Bitte keine Passwörter, AMweb-IDs, Weckruf-Adressen oder Einsatzdaten posten, auch nicht auf Bildschirmfotos.

Der Quellcode der Plattform ist nicht öffentlich. Dieses Repository dient als Projektseite.

---

<sub>Remonitor ist ein unabhängiges Projekt von <a href="https://florian-spengler.de/">IT Florian Spengler</a> und kein Produkt der Alamos GmbH. AMweb, FE2 und Alamos sind Marken der Alamos GmbH. <a href="https://florian-spengler.de/impressum/">Impressum</a></sub>
