# The God Mode for Bubble Card (Deutsch)

*[English version](README.md)*

**Ein Modul, um deine ganze [Bubble Card](https://github.com/Clooos/Bubble-Card) zu gestalten – über 200 Einstellungen, alles im grafischen Editor, ohne CSS, ohne YAML.**

Eine Farbe wählen und eine komplette, stimmige Karte bekommen. Ein eigenes Foto dahinterlegen – per Klick ausgewählt. Einen Sub-Button rot färben, wenn ein Sensorwert zu hoch ist. Die ganze Karte blinken lassen, wenn ein Wassermelder auslöst. Und wenn eine Karte perfekt aussieht, wird sie dein **Home Style Master** – alle anderen Karten ziehen mit.

![Mit The God Mode gestaltete Karten](screenshot_cards.png)

> 💬 **Fragen, Ideen, Rückmeldungen?** Schreib mir im Modul-Store von Bubble Card: [The God Mode for Bubble Card – #2754](https://github.com/Clooos/Bubble-Card/discussions/2754)

---

## Inhalt

- [Warum The God Mode?](#warum-the-god-mode)
- [Highlights](#highlights)
- [Installation](#installation)
- [Schnellstart (5 Minuten)](#schnellstart-5-minuten)
- [Menü-Aufbau](#menü-aufbau)
- [Alle Einstellungen](#alle-einstellungen)
- [Beispiele](#beispiele)
- [Tipps & häufige Fragen](#tipps--häufige-fragen)
- [Aktualisieren](#aktualisieren)
- [Danke](#danke)
- [Lizenz](#lizenz)

---

## Warum The God Mode?

Drei Dinge haben mir bei jedem anderen Modul gefehlt, das ich ausprobiert habe – deshalb sind sie hier von Anfang an eingebaut:

### 1. Ein Menü, das übersichtlich bleibt – auch mit über 200 Optionen
Alles ist in **Bereiche, Unterbereiche und aufklappbare Gruppen** sortiert. Du öffnest nur, was du brauchst: Eine schnelle Farbänderung passiert im ersten Bereich, der Feinschliff wartet eine Ebene tiefer. Siehe [Menü-Aufbau](#menü-aufbau).

![Vorher und nachher](2_before_after.png)

### 2. Jede Option lässt sich wieder abschalten – ohne YAML
Bei den meisten Modulen kann man eine ausprobierte Einstellung zwar ändern, aber nie wirklich entfernen – dafür muss man Zeilen im YAML-Code löschen. Nicht hier: **Jede eigene Farbe, jedes Bild und jeder Effekt hat einen eigenen An/Aus-Schalter.** Ausschalten, und die Option ist komplett weg, die Karte sieht aus wie vorher. Probier alles aus – nichts bleibt hängen.

### 3. Bilder per Klick auswählen
Kartenhintergründe und Bilder für Sub-Buttons wählst du in der **Medienauswahl von Home Assistant** – Ordner durchblättern, Bild antippen, fertig. Du kannst dort sogar **ein Foto direkt vom Handy hochladen**. Kein Pfad-Eintippen (geht aber trotzdem, wenn du willst). Funktioniert mit jedem Medienordner, z. B. *Meine Medien*, ohne Änderung an der `configuration.yaml`.

---

## Highlights

| | |
|---|---|
| 🏠 **Home Style Master** | Eine Karte gestalten, zum *Home Style Master* machen, fertig. Alle anderen Karten übernehmen das Design. Gespeichert in Home Assistant – gleiches Aussehen auf jedem Handy, Tablet und PC. |
| 🎨 **Eine Farbe, ganze Karte** | Der Theme Creator berechnet Hintergrund, Verlauf, Icon-Farben, Sub-Buttons und Schieberegler aus einer einzigen Farbe. |
| 🖼️ **Fotos als Hintergrund** | Per Klick in der Medienauswahl gewählt. Hoher Kontrast hält den Text lesbar. |
| 💎 **Glas-Looks** | Frostiges Glas (3 Stärken), flüssiges Glas und Neumorph – für die ganze Karte oder getrennt für Karte, Icon und Sub-Buttons. |
| 🔘 **12 Sub-Buttons** | Jeder mit eigener Farbe im aktiven Zustand, eigenem Bild statt Icon und 10 Animationen. |
| 🚦 **Live-Farbskalen** | Bis zu 3 Sensoren pro Karte färben einen Sub-Button zwischen zwei Grenzen – z. B. 18 °C blau, 26 °C rot. |
| 🔤 **38 Schriften + jede Google-Schrift** | Aus 38 handverlesenen Schriften wählen oder den Namen einer der über 1.900 Google-Schriften eintippen. Wird automatisch geladen, nur was du benutzt. Eine zweite Schrift für Status & Knöpfe ist möglich. |
| 🎬 **Effekte** | Pulsierender Rahmen, wabernder Hintergrund, RGB-Streifen, Glas-Schimmer, Security Scan, Radar, Herzschlag, Flackern, Drehen – und ein **Alarm**, der rot blinkt, solange eine Entität deiner Wahl an ist. |

---

## Installation

Du brauchst **Bubble Card** und die Integration **Bubble Card Tools** (für den Modul-Editor).

> ℹ️ Du findest das Modul im Modul-Store von Bubble Card ([Beitrag #2754](https://github.com/Clooos/Bubble-Card/discussions/2754)). Es ist zu groß für die Ein-Klick-Installation im Store (GitHub-Beiträge sind auf 65.536 Zeichen begrenzt, das Modul hat etwa 130.000). Es steht im Store, wird aber mit *„Manual install“* eingebaut – das dauert eine Minute:

1. [`god_mode.yaml`](god_mode.yaml) hier auf GitHub öffnen und den ganzen Inhalt kopieren (Knopf *„Copy raw file“* oben rechts in der Datei).
2. In Home Assistant eine beliebige Bubble Card im Karten-Editor öffnen → **Modules** → **Import from YAML**, einfügen, **Import Module** klicken.
3. **Seite neu laden und Browser-Cache leeren.** In der Home-Assistant-App: *Einstellungen → Companion App → Fehlerbehebung → Frontend-Cache zurücksetzen*. Bubble Card merkt sich Module im Browser – ohne diesen Schritt siehst du eventuell noch eine alte Version.
4. **The God Mode for Bubble Card** bei einer Karte einschalten und die Einstellungen öffnen.

*Alternativ:* `god_mode.yaml` nach `/config/bubble_card/modules/` kopieren und die Seite neu laden.

> Die Beschriftungen im Editor sind auf Englisch.

---

## Schnellstart (5 Minuten)

1. Bubble Card öffnen, Modul einschalten.
2. **🎨 Theme Creator** → **✨ MAGIC BUTTON** einschalten, **Basis-Farbe** wählen. Die Karte ist gestaltet.
3. Ein **Licht-&-Schatten-Preset** wählen, z. B. *Frost: Midi* oder *Neumorph*.
4. Optional: **🖼️ Choose card background** und ein Foto antippen.
5. **🛠️ Manual settings → 🔤 Text & labels** → Schrift wählen und bei Fotos **High contrast** einschalten.
6. Zufrieden? **🏠 Home Style** → **💾 Home Style Master** einschalten.
7. Bei jeder neuen Karte nur noch Farbe (und Foto) wählen – der Rest kommt vom Home Style Master.

---

## Menü-Aufbau

![Menü-Aufbau von The God Mode](0_menu_structure.png)

```
The God Mode for Bubble Card
│
├── 🏠 Home Style
│     Use Home Style · 💾 Home Style Master
│
├── 🎨 Theme Creator (Magic)
│     ✨ Magic-Schalter · Basis-Farbe
│     ├── 🎨 Zweite Farbe für den Verlauf (optional)
│     Helligkeit · Farbdynamik · Deckkraft · Verlauf · Licht-&-Schatten-Preset
│     🖼️ Kartenhintergrund (Auswahl / Pfad / aus) · 🚀 Theme hat Vorrang
│
├── 🛠️ Manuelle Anpassung
│     ├── 📐 1. Abstände, Form & Deckkraft
│     ├── 🔤 2. Text & Beschriftung
│     ├── 🌓 3. Licht, Schatten & Verlauf
│     │     └── 🌈 Farbverlauf
│     └── 🎨 4. Farben & Tipp-Effekt
│
├── 🔘 Sub-Buttons (aktiver Zustand, Bilder & Animation)
│     ├── Button 1 … Button 5
│     │     Entität · Farbe bei Aktiv · 🖼️ Bild (Auswahl / Pfad / aus)
│     │     └── 🎬 Button-Animation
│     └── ➕ Weitere Sub-Buttons (6 bis 12)
│           └── Button 6 … Button 12
│
├── 🚦 Dynamische Sensor-Farbskalen
│     Skala 1
│     └── Skala 2
│           └── Skala 3
│
└── 🎬 Spezial-Effekte
      🚦 nur animieren, wenn AN
      ├── 🃏 Karten-Effekte (Hintergrund & Rahmen)
      │     Effekt wählen · Einstellungen für Glow, Morphing, RGB, Schimmer, Scan
      ├── 🎯 Icon-Effekte
      │     Effekt wählen · Einstellungen für Radar, Herzschlag, Flackern, Drehen
      └── 🛎️ Alarm-Einstellungen (Karte und Icon)
```

---

## Alle Einstellungen

### 🏠 Home Style

| Einstellung | Was sie macht |
|---|---|
| **Use Home Style** (Standard: an) | Alles, was diese Karte nicht selbst einstellt, kommt vom Home Style Master. |
| **💾 Home Style Master** | Diese Karte wird die Vorlage für alle Karten: Ihr Design (Theme, manuelle Einstellungen, Effekte) wird in Home Assistant gespeichert, für alle Karten, Benutzer und Geräte. Änderungen an dieser Karte werden automatisch übernommen. |

- Einstellungen einer Karte **gewinnen immer** gegen den Home Style.
- Nicht Teil des Home Style: Bilder, Entitäten, Sub-Buttons, Farbskalen – die sind ohnehin je Karte verschieden.
- Speichern geht nur als **Administrator**. Benutzen dürfen ihn alle.
- **Nur eine Karte kann der Home Style Master sein.** Zum Wechseln den Schalter bei der alten Karte ausschalten – oder bei der neuen Karte aus- und wieder einschalten, dann übernimmt sie.
- Lieber im Code? Oben im Modul gibt es einen Block `HOME_STYLE` für eigene Standardwerte (Reihenfolge: Code-Block → Home Style Master → Karte).

### 🎨 Theme Creator (Magic)

Der schnelle Weg: ein Schalter, eine Farbe, ein komplettes Design.

| Einstellung | Was sie macht |
|---|---|
| **✨ MAGIC BUTTON** | Schaltet das Theme ein. |
| **1. Basis-Farbe** | Aus ihr wird alles berechnet. |
| **2. Farbe** (optional) | Zweite Farbe für einen zweifarbigen Verlauf. Überschreibt die automatische Farbdynamik. |
| **Gesamt-Helligkeit** | −50 (dunkler) bis +50 (heller). |
| **Farbdynamik** | Nur bei einer Farbe: 0 = einfarbig, 100 = voller Hell-Dunkel-Bereich. |
| **Globale Deckkraft** | Transparenz von Hintergrund und Schieberegler. |
| **Verlauf / Position** | Radial (Mitte, oben links, unten rechts) oder linear (0°, 45°, 90°). |
| **Licht & Schatten (Preset)** | Aus (flach), flüssiges Glas, Neumorph, Frost Mini / Midi / Max. |
| **🖼️ Kartenhintergrund auswählen** | Bild in der Medienauswahl antippen (jeder Ordner, Hochladen möglich). Mit *„Don't use the chosen image“* wieder entfernen. |
| **Eigener Kartenhintergrund** | …oder einen Bildpfad eintippen, z. B. `/local/pics/meine_karte.jpg`. |
| **🚀 Theme hat Vorrang** | Ignoriert manuelle Design-Einstellungen (Schrift, Rahmen usw. gelten weiter). |

### 🛠️ Manuelle Anpassung

Feinschliff für alles – mit oder ohne Theme.

**📐 1. Abstände, Form & Deckkraft** – Ecken-Radius, Hintergrund-Unschärfe, Deckkraft Farbe 1 / Farbe 2 / Schieberegler, Abstand über / zwischen / unter den unteren Button-Reihen, Höhe der Sub-Buttons (nur untere Reihen oder alle).

**🔤 2. Text & Beschriftung** – **38 Schriften** in 6 Stilen (Schreibschrift, Technik, Modern, Retro, Klassisch, Besonders) **oder jede Google-Schrift per Name** (z. B. *Redaction 35*), automatisch geladen – nichts zu installieren; optional **zweite Schrift für Status & Knöpfe** (gleicher Aufbau: Schriftgruppe → Schrift), Schalter „Schrift 1 nur für den Titel“, kursiv, fett, **hoher Kontrast** (schwarze Umrandung – lesbar auf Fotos), Leuchteffekt (nicht zusammen mit hohem Kontrast), Größen für Titel, Untertitel und Sub-Buttons, eigene Textfarbe.

**🌓 3. Licht, Schatten & Verlauf** – Stil für alle Elemente oder getrennt für Karte, Icon und Sub-Buttons (frostiges Glas, flüssiges Glas, Soft-Grip, aus), Größe und Helligkeit von Licht/Schatten, eigene Lichtfarbe, Farbverlauf (linear/radial, Drehung, Position, Anteil Farbe 1 und 2, umkehren).

**🎨 4. Farben & Tipp-Effekt** – Leuchten beim Antippen (Farbe, Dauer), eigene Farbe und eigener Hintergrund für das Haupt-Icon, eigener Hintergrund für Sub-Buttons.

Jede eigene Farbe hat ihren eigenen Schalter *„Use custom …?“* – aus heißt: zurück auf automatisch.

### 🔘 Sub-Buttons 1 bis 12

Für jeden der 12 Sub-Buttons:

| Einstellung | Was sie macht |
|---|---|
| **Entität / Attribut** | Ist diese Entität an (oder > 0), gilt der Sub-Button als „aktiv“. |
| **Farbe bei Aktiv** | Eigene Farbe für den aktiven Zustand (mit An/Aus-Schalter). |
| **🖼️ Bild auswählen / Bildpfad** | Ein Bild statt des Icons – in der Medienauswahl antippen oder Pfad eintippen. Z. B. ein Logo, ein Foto des Geräts, ein Raum. |
| **Icon / Beschriftung ausblenden** | Für saubere Bild-Knöpfe. |
| **Animation bei Aktiv** | Glow, RGB-Streifen, Glas-Schimmer, Security Scan, Radar, Herzschlag, Flackern, Drehen, **Alarm (rot blinken)**. |

> ⚠️ Gezählt wird **zuerst die obere Reihe, dann die unteren Reihen**, jeweils von links nach rechts.

### 🚦 Dynamische Sensor-Farbskalen

Bis zu **3 Skalen pro Karte**. Jede färbt einen Sub-Button deiner Wahl (1–12) je nach Sensorwert:

- Sensor-Entität (oder ein Attribut, z. B. `volume_level`)
- untere Grenze + Farbe, obere Grenze + Farbe – dazwischen wird stufenlos gemischt

### 🎬 Spezial-Effekte

| | Effekte |
|---|---|
| 🚦 **Nur animieren, wenn die Haupt-Entität AN ist** | Effekte laufen nur, solange die Entität der Karte an ist. |
| 🃏 **Karten-Effekte** (Hintergrund & Rahmen) | 🌟 Pulsierender Rahmen · 🌊 Morphing (wabernder Hintergrund) · 🌈 RGB-Gamer-Streifen · ✨ Premium-Glas-Schimmer · 🚨 Security Scan (Laserstrahl) · 🛎️ Alarm (rot blinken) |
| 🎯 **Icon-Effekte** | 📡 Radar · ❤️ Herzschlag · ⚠️ Systemfehler / Flackern (Icon + Titel) · ⚙️ Drehen · 🛎️ Alarm (rot blinken) |
| 🛎️ **Alarm-Einstellungen** (Karte und Icon) | **Eigene Auslöse-Entität** (z. B. ein Wasser- oder Rauchmelder) – dann blinkt der Alarm nur, solange diese an ist, unabhängig von der Entität der Karte. Blink-Geschwindigkeit, Deckkraft des Rots. |

Jeder Effekt hat eigene Einstellungen: Geschwindigkeit, Größe, Intensität, Farbe, Richtung und **„Karten synchronisieren“** (alle Karten im Gleichtakt oder jede für sich).

---

## Beispiele

**Raum-Karte mit Foto** – eine Licht-Karte fürs Wohnzimmer mit einem Foto des Raums als Hintergrund (per Klick gewählt), Theme-Farbe passend zum Foto, hoher Kontrast, frostiges Glas.

**Klima-Karte mit Farbskala** – der Sub-Button für die Raumtemperatur wechselt von Blau (18 °C) zu Rot (26 °C), der für die Luftfeuchtigkeit von Orange (30 %) zu Grün (50 %).

**Wasser- oder Rauchwarnung** – Karten-Effekt *Alarm*, Alarm-Entität `binary_sensor.wassermelder` oder `binary_sensor.rauchmelder`: Die Karte blinkt nur rot, solange es ein Problem gibt – sonst sieht sie ganz normal aus.

**Waschmaschine** – Icon-Effekt *Drehen*, solange die Maschine läuft, *Radar* auf einem Sub-Button, wenn sie fertig ist.

**Garagentor** – Karten-Effekt *Security Scan*, solange das Tor offen ist.

**Media-Karte** – Sub-Buttons mit Logos von Radiosendern oder Playlisten als Bild, Glow auf dem, der gerade läuft. Tipp: Das Begleitmodul **Music Picker** (kommt bald) ergänzt deine Media-Karte um ein ganzes Bilder-Menü mit Sendern und Playlisten.

**Ganzes Dashboard in einem Stil** – eine Karte gestalten, zum Home Style Master machen, bei allen anderen nur noch Farbe und Foto wählen.

---

## Tipps & häufige Fragen

**Ich habe etwas geändert, sehe es aber nicht.** Seite neu laden und Browser-Cache leeren (siehe Installation, Schritt 3).

**Das Bild aus „Meine Medien“ erscheint nicht.** Einmal neu laden – Bilder aus Medienordnern werden von Home Assistant im Hintergrund freigegeben und erscheinen einen Moment später.

**Mein Home Style wird nicht gespeichert.** Du brauchst einen Administrator-Benutzer. Und nur eine Karte kann der Home Style Master sein – die Browser-Konsole zeigt, welche es gerade ist.

**Eine Karte ignoriert den Home Style.** Sie stellt diesen Wert selbst ein (Karteneinstellungen gewinnen immer) – oder *„Use Home Style“* ist aus.

**Der Text-Glow erscheint nicht.** Hoher Kontrast ist an – er hat Vorrang vor dem Glow.

**Muss ich die Schriften installieren?** Nein. Das Modul lädt jede benutzte Schrift automatisch von Google Fonts (Internet nötig) – die 38 aus der Liste und jede andere Google-Schrift, die du eintippst. Den Namen genau wie auf fonts.google.com schreiben; einfache Fehler bei Groß-/Kleinschreibung werden korrigiert („redaction 35“ → „Redaction 35“). Wird ein Name nicht gefunden, zeigt die Karte „⚠ Schrift nicht gefunden“. Keine Verbindung zu Google gewünscht? *„Load fonts automatically“* ausschalten.

**Wie werde ich eine Einstellung wieder los?** Mit ihrem An/Aus-Schalter (*„Use custom …?“*, *„Don't use the chosen image“*, Effekt *Off*). Kein YAML nötig.

---

## Aktualisieren

Die neue `god_mode.yaml` erneut importieren (oder die Datei ersetzen) und die Seite neu laden. Deine Karteneinstellungen bleiben erhalten.

---

## Danke

Angefangen hat alles mit dem Modul **Frosted Glass** von **Pscharumbel** – ich habe versucht, es so anzupassen, dass es alles kann, was ich wollte, bin an Grenzen gestoßen und habe alles neu geschrieben. Die Grundlagen für flüssiges Glas stammen aus **Liquid Glass** von **ken-hacs-2025**. Danke euch beiden!

Mit ❤️ gemacht von **The-1-Matti**.

## Lizenz

MIT – siehe [LICENSE](LICENSE).
