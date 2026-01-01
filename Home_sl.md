# PyGameMaker IDE

> **Izberite jezik:**
>
> [English](Home) | [Français](Home_fr) | [Deutsch](Home_de) | [Italiano](Home_it) | [Español](Home_es) | [Português](Home_pt) | [Slovenščina](Home_sl) | [Українська](Home_uk) | [Русский](Home_ru)

---

**Vizualno razvojno okolje za igre, navdihnjeno z GameMaker 7.0**

PyGameMaker je odprtokodno razvojno okolje (IDE), ki omogoča ustvarjanje 2D iger z vizualnim programiranjem na osnovi blokov (Google Blockly) in sistemom dogodkov ter akcij. Ustvarite igre brez poglobljenega znanja programiranja, nato pa jih izvozite za Windows, Linux, HTML5 ali mobilne platforme.

---

## Glavne funkcije

| Funkcija | Opis |
|----------|------|
| **Vizualno programiranje** | Programiranje z vlečenjem in spuščanjem z Google Blockly 12.x |
| **Sistem dogodkov in akcij** | Logika, združljiva z GameMaker 7.0, temelječa na dogodkih |
| **Večplatformni izvoz** | Windows EXE, HTML5, Linux, Kivy (mobilno/namizno) |
| **Upravljanje virov** | Sprite-i, zvoki, ozadja, pisave in sobe |
| **Večjezični vmesnik** | Angleščina, francoščina, nemščina, italijanščina, španščina, portugalščina, slovenščina, ukrajinščina, ruščina |
| **Razširljivost** | Vtični sistem za prilagojene dogodke in akcije |

---

## Začetek

### Sistemske zahteve

- **Python** 3.10 ali novejši
- **Operacijski sistem:** Windows, Linux ali macOS

### Namestitev

1. Klonirajte repozitorij:
   ```bash
   git clone https://github.com/Gabe1290/pythongm.git
   cd pythongm
   ```

2. Ustvarite virtualno okolje (priporočeno):
   ```bash
   python -m venv venv
   source venv/bin/activate  # Linux/macOS
   # ali
   venv\Scripts\activate     # Windows
   ```

3. Namestite odvisnosti:
   ```bash
   pip install -r requirements.txt
   ```

4. Zaženite PyGameMaker:
   ```bash
   python main.py
   ```

---

## Osnovni koncepti

### Objekti
Igralne entitete s sprite-i, lastnostmi in vedenjem. Vsak objekt ima lahko več dogodkov s pripadajočimi akcijami.

### Dogodki
Sprožilci, ki izvajajo akcije ob določenih pogojih:
- **Create (Ustvari)** - Ko se ustvari instanca
- **Step (Korak)** - Vsak okvir (običajno 60 FPS)
- **Draw (Izriši)** - Prilagojena faza izrisovanja
- **Destroy (Uniči)** - Ko se instanca uniči
- **Keyboard (Tipkovnica)** - Tipka pritisnjena, spuščena ali držana
- **Mouse (Miška)** - Kliki, premikanje, vstop/izstop
- **Collision (Trk)** - Ko se instance dotaknejo
- **Alarm** - Odštevalni časovniki (12 na voljo)

### Akcije
Operacije, ki se izvedejo ob sprožitvi dogodkov. Več kot 80 vgrajenih akcij za:
- Gibanje in fiziko
- Izrisovanje in sprite-e
- Točke, življenja in zdravje
- Zvok in glasbo
- Upravljanje instanc in sob

### Sobe (Rooms)
Igralni nivoji, kjer postavite instance objektov, nastavite ozadja in določite igralno območje.

---

## Vizualno programiranje z Blockly

PyGameMaker vključuje Google Blockly za vizualno programiranje. Bloki so organizirani v kategorije:

- **Dogodki** - Create, Step, Draw, Keyboard, Mouse
- **Gibanje** - Hitrost, smer, položaj, gravitacija
- **Časovniki** - Alarmi in zamiki
- **Izrisovanje** - Oblike, besedilo, sprite-i
- **Točke/Življenja/Zdravje** - Sledenje stanju igre
- **Instanca** - Ustvarjanje in uničenje objektov
- **Soba** - Navigacija in upravljanje
- **Vrednosti** - Spremenljivke in izrazi
- **Zvok** - Predvajanje zvoka
- **Izhod** - Razhroščevanje in prikaz

---

## Možnosti izvoza

### Windows EXE
Samostojne Windows izvršljive datoteke z PyInstaller. Python ni potreben na ciljnem računalniku.

### HTML5
Spletne igre v eni datoteki, ki delujejo v vsakem sodobnem brskalniku. Stisnjene z gzip za hitro nalaganje.

### Linux
Izvorne Linux izvršljive datoteke za okolja Python 3.10+.

### Kivy
Medplatformske aplikacije za mobilne naprave (iOS/Android) in namizje prek Buildozer.

---

## Struktura projekta

```
ime_projekta/
├── project.json      # Konfiguracija projekta
├── backgrounds/      # Slike ozadij in metapodatki
├── data/             # Prilagojene podatkovne datoteke
├── fonts/            # Definicije pisav
├── objects/          # Definicije objektov (JSON)
├── rooms/            # Postavitve sob (JSON)
├── scripts/          # Prilagojene skripte
├── sounds/           # Zvočne datoteke in metapodatki
├── sprites/          # Slike sprite-ov in metapodatki
└── thumbnails/       # Generirane sličice
```

---

## Vsebina Wiki

### Slovenska dokumentacija
- [[Zacetek_sl|Začetek]] - Prvi koraki s PyGameMaker
- [[Prva_Igra_sl|Ustvarite svojo prvo igro]] - Vodič po korakih
- [[Urejevalnik_Objektov_sl|Urejevalnik objektov]] - Delo z igralnimi objekti
- [[Urejevalnik_Sob_sl|Urejevalnik sob]] - Oblikovanje nivojev
- [[Dogodki_in_Akcije_sl|Dogodki in akcije]] - Referenca igralne logike
- [[Vizualno_Programiranje_sl|Vizualno programiranje]] - Uporaba blokov Blockly
- [[Izvoz_Iger_sl|Izvoz iger]] - Prevajanje za različne platforme
- [[FAQ_sl|FAQ]] - Pogosto zastavljena vprašanja

---

## Prispevanje

Prispevki so dobrodošli! Oglejte si naše smernice za:
- Poročila o napakah in predloge funkcij
- Prispevke kode
- Prevode
- Izboljšave dokumentacije

---

## Licenca

PyGameMaker je licenciran pod **GNU General Public License v3 (GPLv3)**.

Copyright (c) 2024-2025 Gabriel Thullen

---

## Povezave

- [GitHub repozitorij](https://github.com/Gabe1290/pythongm)
- [Sledilnik napak](https://github.com/Gabe1290/pythongm/issues)
- [Izdaje](https://github.com/Gabe1290/pythongm/releases)
