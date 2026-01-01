# Objekt-Editor

> [English](Home) | [Français](Home_fr) | [Deutsch](Home_de) | [Italiano](Home_it) | [Español](Home_es) | [Português](Home_pt) | [Slovenščina](Home_sl) | [Українська](Home_uk) | [Русский](Home_ru)

---

[Zuruck zur Startseite](Home_de)

Der Objekt-Editor ist das zentrale Werkzeug zur Definition des Verhaltens von Spielelementen.

## Uberblick

Objekte sind die Bausteine Ihres Spiels. Sie definieren:
- Aussehen (Sprite)
- Verhalten (Events und Aktionen)
- Physik-Eigenschaften
- Interaktionen

## Editor-Oberflache

### Hauptbereiche
1. **Objektliste**: Alle Objekte im Projekt
2. **Eigenschaften-Panel**: Grundeinstellungen
3. **Event-Liste**: Definierte Events
4. **Aktions-Editor**: Aktionen fur Events

## Objekt-Eigenschaften

### Allgemein
- **Name**: Eindeutiger Bezeichner (z.B. obj_spieler)
- **Sprite**: Zugewiesene Grafik
- **Sichtbar**: Ob das Objekt gerendert wird
- **Persistent**: Uberlebt Raumwechsel

### Physik
- **Solid**: Kollidiert mit anderen Objekten
- **Tiefe**: Zeichenreihenfolge
- **Eltern-Objekt**: Vererbung von Eigenschaften

## Mit Events arbeiten

### Event hinzufugen
1. Klicken Sie auf "Event hinzufugen"
2. Wahlen Sie den Event-Typ
3. Fugen Sie Aktionen hinzu

### Event-Typen
- **Create**: Beim Erstellen der Instanz
- **Step**: Jeden Frame
- **Draw**: Zum Zeichnen
- **Tastatur**: Tasteneingaben
- **Maus**: Mausinteraktionen
- **Kollision**: Bei Beruhrung mit anderen Objekten

## Aktionen verwenden

### Aktionen hinzufugen
1. Wahlen Sie ein Event
2. Ziehen Sie Aktionen aus der Bibliothek
3. Konfigurieren Sie Parameter

### Haufige Aktionen
- Bewegen in Richtung
- Variable setzen
- Instanz erstellen/zerstoren
- Sound abspielen
- Raum wechseln

## Best Practices

1. **Klare Benennung**: Verwenden Sie Prafix wie "obj_"
2. **Modularitat**: Kleine, wiederverwendbare Objekte
3. **Vererbung nutzen**: Eltern-Objekte fur gemeinsames Verhalten
4. **Dokumentation**: Kommentare in komplexen Events

## Siehe auch

- [Events und Aktionen](Events_und_Aktionen_de)
- [Visuelle Programmierung](Visuelle_Programmierung_de)
- [Raum-Editor](Raum_Editor_de)
