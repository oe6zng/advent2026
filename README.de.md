# Vom ersten Piep zum Satelliten

**Adventkalender 2026 aus dem r³** · [English version](README.md)

24 Türchen, 24 Projekte zum Selberbauen für Funkamateure und Maker. Hinter jedem Türchen steckt ein fertiger Prompt: kopieren, in die KI deiner Wahl einfügen, bauen. Jeder Tag verwendet etwas vom Vortag weiter. Am 1. Dezember piepst ein Browser, am 24. Dezember geht deine Stimme über einen geostationären Satelliten.

**Zum Kalender:** <https://oe6zng.github.io/advent2026/> · [englische Fassung](https://oe6zng.github.io/advent2026/index.en.html)

## So geht es

1. Kalender öffnen und das Türchen des Tages anklicken. Die Türchen gehen nach Datum auf; ein Schalter unten sperrt alle auf.
2. Lesen, worauf das Projekt aufbaut und was du brauchst.
3. **Prompt kopieren** drücken und den Text in ein KI-Modell einfügen.
4. Bauen, testen und mit dem, was noch nicht geht, zurück zur KI.

Jeder Prompt endet mit einem Block **„Fertig ist es, wenn:"** mit drei Punkten, die du am Basteltisch prüfen kannst, und bittet die KI, die Prüfung jedes Punkts zu erklären. So wird aus dem Wunsch eine kleine Spezifikation.

## Drei Etappen

| Tage | Etappe | Was du brauchst |
|---|---|---|
| 1–9 | Nur ein Browser | Smartphone oder PC, sonst nichts |
| 10–19 | Der Pico im WLAN | Raspberry Pi Pico 2 W, bedient im Browser |
| 20–24 | Hinauf in die Gigahertz | ESP32-C5, Raspberry Pi, Adalm Pluto, SX1280 |

## Die 24 Türchen

| Tag | Projekt | Schwierigkeit |
|---:|---|:---:|
| 1 | CW-Trainer mit Touch-Paddle | ●○○ |
| 2 | Morse-Tic-Tac-Toe | ●○○ |
| 3 | Morsemodem | ●●○ |
| 4 | RTTY-Fernschreiber | ●○○ |
| 5 | Feld-Hell | ●○○ |
| 6 | 5-Band-Equalizer | ●○○ |
| 7 | Akustiklabor | ●●○ |
| 8 | RLC-Meter am Smartphone | ●●○ |
| 9 | Smith-Diagramm live | ●●○ |
| 10 | Vier Relais im WLAN | ●○○ |
| 11 | Klima-Fernbedienung | ●●○ |
| 12 | DCF77-Uhr mit NTP-Server | ●●○ |
| 13 | SID-Player | ●●○ |
| 14 | Mittelwellen-Testsender | ●●○ |
| 15 | LCR-Meter mit 24 Bit | ●●● |
| 16 | Frequenzzähler bis 2,7 GHz | ●●○ |
| 17 | Antennenanalysator | ●●● |
| 18 | CW-Transceiver für 40 m | ●●● |
| 19 | Weidezaun-Blanker | ●●○ |
| 20 | Signalbalken | ●●○ |
| 21 | Antennen-Nachführung | ●●○ |
| 22 | GPS-Frequenznormal | ●●● |
| 23 | Pluto-Transceiver im Browser | ●●● |
| 24 | Satellitentelefon für QO-100 | ●●● |

## Schwierigkeit

| | Bedeutung |
|:---:|---|
| ●○○ | Läuft mit fast jeder KI |
| ●●○ | Braucht ein gutes Modell und ein paar Runden Nacharbeit |
| ●●● | Entwicklungsprojekt: Die KI liefert ein Konzept; fertig wird es nur mit eigener Erfahrung und Messgerät |

## Was du erwarten kannst

Die Prompts beschreiben Projekte, die 2026 im r³ entstanden sind. Manche Originale laufen, andere sind noch nie über den Schreibtisch hinausgekommen. Die Prompts wurden aus den Eckdaten dieser Projekte geschrieben und sind nicht mit jedem Modell durchgespielt. Die Schwierigkeitsangaben und die Toleranzen in den „Fertig ist es, wenn"-Blöcken sind Schätzungen, keine Messwerte.

Faustregeln:

- Die Browser-Tage klappen mit den meisten Modellen, bezahlt oder gratis. Tag 7 und 8 sind heikler, weil Latenz und Phasenlage der Soundkarte stimmen müssen.
- Bei den Pico-Tagen ist ein Sketch, der kompiliert, noch kein Gerät, das funktioniert. Eine KI, die selbst kompilieren und testen kann, kommt deutlich weiter als ein reiner Chat.
- Die Tage 22 bis 24 sind mit jedem Modell Entwicklungsprojekte.

Wenn ein Prompt bei dir funktioniert hat oder nicht: Ein Issue mit dem verwendeten Modell und dem Ergebnis ist willkommen.

## Sicherheit

- **Niemals an Bauteilen unter Spannung messen.** Kondensatoren vorher entladen (Tag 8 und 15).
- Mit dem Relaismodul **nur Kleinspannung schalten**, solange du nicht für Netzspannung ausgebildet bist (Tag 10).
- **Senden nur mit Amateurfunkbewilligung** (Tag 18 und 24). Zuerst an der Kunstantenne testen. Über QO-100 nie stärker als die Bake.
- Der Mittelwellen-Testsender (Tag 14) gehört direkt neben das Radio mit wenigen Zentimetern Draht, nie an eine Antenne.
- Der Weidezaun-Blanker (Tag 19) kommt nur in den Empfangszweig.
- Prüfe jede Schaltung, die dir eine KI liefert, bevor du Spannung anlegst.

## Dateien

| Datei | Inhalt |
|---|---|
| `index.html` | Der Kalender auf Deutsch |
| `index.en.html` | Der Kalender auf Englisch |
| `README.md` / `README.de.md` | Diese Beschreibung, englisch und deutsch |

Beide Kalenderseiten sind einzelne HTML-Dateien ohne Build-Schritt. Sie laden nur ihre Schriften von Google Fonts. Welche Türchen du geöffnet hast, wird in deinem Browser gespeichert und sonst nirgends.

## Selbst hosten

Repository forken und GitHub Pages dafür einschalten, oder `index.html` von einem beliebigen Webserver öffnen. Es gibt keinen serverseitigen Code.

## Prompt statt Quellcode

Dieser Kalender verteilt Projektideen als Prompts statt als fertigen Code. Der Vorteil: Ein Prompt ist kurz, in jeder Sprache lesbar, und am Ende steht deine eigene Variante für deine eigene Hardware. Der Nachteil: Das Ergebnis hängt vom Modell ab und ist nicht reproduzierbar. Deshalb trägt jeder Prompt seine Abnahmekriterien, und deshalb verweist Tag 8 auf ein laufendes Original.

## Verwandte Kalender

Dieser Kalender steht auf zwei Traditionen und verbindet sie.

**Elektronik-Kalender, die Tag für Tag aufbauen** (Vorbild für den Faden):

- Die Elektronik-Adventskalender von Franzis/Conrad, viele Jahre lang von Burkhard Kainka geschrieben: ein Bauteil und ein Versuch pro Türchen, am Ende eine vorzeigbare Schaltung. Das [Begleitheft von 2008](https://elektronik-labor.de/Kainka/ELO/3199%20Booklet.pdf) ist online.
- Radiobausätze von Franzis als Adventkalender: ein [Mittelwellenradio](https://radiomuseum.org/r/franzis_radiobausatz_adventskale.html) und ein [UKW-Radio](https://radiomuseum.org/r/franzis_adventskalender_ukw_radio_in_24_schritten_zum_2.html) in 24 Schritten ohne Löten.

**Prompt-Kalender** (Vorbild für die Form):

- [ki-spot.de](https://ki-spot.de/adventskalender/): ein getesteter KI-Prompt pro Türchen.
- Der [Ketchum-KI-Adventskalender 2023](https://www.ketchum.com/germany/wp-content/uploads/sites/5/2023/12/Der-Ketchum-KI-Adventskalender-2023.pdf): 24 geprüfte Prompts für den Büroalltag.
- [Advent of Prompt](https://community.vercel.com/t/advent-of-prompt/2691) von Vercel: 25 Tage mit Themen für Prompts.

**KI- und Programmier-Kalender** (das Umfeld):

- [Advent of Code](https://adventofcode.com/), der bekannteste Programmier-Adventkalender.
- Der [KI-Adventskalender von DFKI und RPTU](https://ki-adventskalender.de) für Schülerinnen und Schüler.

Was wir nirgends gefunden haben: Funk- und Hardwareprojekte, die als Prompts verteilt werden und aufeinander aufbauen. Wer einen kennt, schreibt bitte ein Issue.

## Mitwirkende

Ein Projekt aus dem r³. Kalender und Prompts sind mit KI-Unterstützung (Claude) entstanden.
