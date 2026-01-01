# PyGameMaker IDE

> **Wählen Sie Ihre Sprache:**
>
> [English](Home) | [Français](Home-fr) | [Deutsch](Home-de) | [Italiano](Home-it) | [Español](Home-es) | [Português](Home-pt) | [Українська](Home-uk) | [Русский](Home-ru) | [中文](Home-zh) | [日本語](Home-ja)

---

**Eine visuelle Spieleentwicklungsumgebung inspiriert von GameMaker 7.0**

PyGameMaker ist eine Open-Source-IDE, die die Erstellung von 2D-Spielen durch visuelle blockbasierte Programmierung (Google Blockly) und ein Event-Action-System zugänglich macht. Erstellen Sie Spiele ohne tiefgreifende Programmierkenntnisse und exportieren Sie sie dann für Windows, Linux, HTML5 oder mobile Plattformen.

---

## Funktionen auf einen Blick

| Funktion | Beschreibung |
|----------|--------------|
| **Visuelle Programmierung** | Drag-and-Drop-Programmierung mit Google Blockly 12.x |
| **Event-Action-System** | GameMaker 7.0 kompatible ereignisgesteuerte Logik |
| **Multi-Plattform-Export** | Windows EXE, HTML5, Linux, Kivy (Mobil/Desktop) |
| **Asset-Verwaltung** | Sprites, Sounds, Hintergründe, Schriften und Räume |
| **Mehrsprachige Oberfläche** | Englisch, Französisch, Deutsch, Italienisch, Spanisch, Portugiesisch, Russisch, Chinesisch, Ukrainisch, Japanisch |
| **Erweiterbar** | Plugin-System für benutzerdefinierte Events und Aktionen |

---

## Erste Schritte

### Systemanforderungen

- **Python** 3.10 oder höher
- **Betriebssystem:** Windows, Linux oder macOS

### Installation

1. Repository klonen:
   ```bash
   git clone https://github.com/Gabe1290/pythongm.git
   cd pythongm
   ```

2. Virtuelle Umgebung erstellen (empfohlen):
   ```bash
   python -m venv venv
   source venv/bin/activate  # Linux/macOS
   # oder
   venv\Scripts\activate     # Windows
   ```

3. Abhängigkeiten installieren:
   ```bash
   pip install -r requirements.txt
   ```

4. PyGameMaker starten:
   ```bash
   python main.py
   ```

---

## Grundkonzepte

### Objekte
Spielentitäten mit Sprites, Eigenschaften und Verhaltensweisen. Jedes Objekt kann mehrere Events mit zugehörigen Aktionen haben.

### Events (Ereignisse)
Auslöser, die Aktionen ausführen, wenn bestimmte Bedingungen eintreten:
- **Create (Erstellen)** - Wenn eine Instanz erstellt wird
- **Step (Schritt)** - Jeden Frame (typischerweise 60 FPS)
- **Draw (Zeichnen)** - Benutzerdefinierte Renderphase
- **Destroy (Zerstören)** - Wenn eine Instanz zerstört wird
- **Keyboard (Tastatur)** - Taste gedrückt, losgelassen oder gehalten
- **Mouse (Maus)** - Klicks, Bewegung, Betreten/Verlassen
- **Collision (Kollision)** - Wenn Instanzen sich berühren
- **Alarm** - Countdown-Timer (12 verfügbar)

### Aktionen
Operationen, die ausgeführt werden, wenn Events ausgelöst werden. Über 80 integrierte Aktionen für:
- Bewegung und Physik
- Zeichnen und Sprites
- Punktestand, Leben und Gesundheit
- Sound und Musik
- Instanz- und Raumverwaltung

### Räume (Rooms)
Spielebenen, in denen Sie Objektinstanzen platzieren, Hintergründe festlegen und den Spielbereich definieren.

---

## Visuelle Programmierung mit Blockly

PyGameMaker integriert Google Blockly für visuelle Programmierung. Blöcke sind in Kategorien organisiert:

- **Events** - Create, Step, Draw, Keyboard, Mouse
- **Bewegung** - Geschwindigkeit, Richtung, Position, Schwerkraft
- **Timing** - Alarme und Verzögerungen
- **Zeichnen** - Formen, Text, Sprites
- **Punktestand/Leben/Gesundheit** - Spielzustandsverfolgung
- **Instanz** - Objekte erstellen und zerstören
- **Raum** - Navigation und Verwaltung
- **Werte** - Variablen und Ausdrücke
- **Sound** - Audiowiedergabe
- **Ausgabe** - Debugging und Anzeige

---

## Exportoptionen

### Windows EXE
Eigenständige Windows-Ausführungsdateien mit PyInstaller. Kein Python auf dem Zielcomputer erforderlich.

### HTML5
Einzeldatei-Webspiele, die in jedem modernen Browser laufen. Mit gzip komprimiert für schnelles Laden.

### Linux
Native Linux-Ausführungsdateien für Python 3.10+ Umgebungen.

### Kivy
Plattformübergreifende Apps für Mobilgeräte (iOS/Android) und Desktop über Buildozer.

---

## Projektstruktur

```
projektname/
├── project.json      # Projektkonfiguration
├── backgrounds/      # Hintergrundbilder und Metadaten
├── data/             # Benutzerdefinierte Datendateien
├── fonts/            # Schriftdefinitionen
├── objects/          # Objektdefinitionen (JSON)
├── rooms/            # Raumlayouts (JSON)
├── scripts/          # Benutzerdefinierte Skripte
├── sounds/           # Audiodateien und Metadaten
├── sprites/          # Sprite-Bilder und Metadaten
└── thumbnails/       # Generierte Miniaturansichten
```

---

## Wiki-Inhalt

### Deutsche Dokumentation
- [[Erste-Schritte-de|Erste Schritte]] - Erste Schritte mit PyGameMaker
- [[Erstes-Spiel-de|Ihr erstes Spiel erstellen]] - Schritt-für-Schritt-Anleitung
- [[Objekt-Editor-de|Objekt-Editor]] - Mit Spielobjekten arbeiten
- [[Raum-Editor-de|Raum-Editor]] - Level gestalten
- [[Events-und-Aktionen-de|Events und Aktionen]] - Spiellogik-Referenz
- [[Visuelle-Programmierung-de|Visuelle Programmierung]] - Blockly-Blöcke verwenden
- [[Spiele-Exportieren-de|Spiele exportieren]] - Für verschiedene Plattformen bauen
- [[FAQ-de|FAQ]] - Häufig gestellte Fragen

---

## Mitwirken

Beiträge sind willkommen! Siehe unsere Richtlinien für:
- Fehlerberichte und Funktionsanfragen
- Code-Beiträge
- Übersetzungen
- Dokumentationsverbesserungen

---

## Lizenz

PyGameMaker ist unter der **GNU General Public License v3 (GPLv3)** lizenziert.

Copyright (c) 2024-2025 Gabriel Thullen

---

## Links

- [GitHub Repository](https://github.com/Gabe1290/pythongm)
- [Issue Tracker](https://github.com/Gabe1290/pythongm/issues)
- [Releases](https://github.com/Gabe1290/pythongm/releases)
