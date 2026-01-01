# PyGameMaker IDE

> **Seleziona la tua lingua:**
>
> [English](Home) | [Français](Home_fr) | [Deutsch](Home_de) | [Italiano](Home_it) | [Español](Home_es) | [Português](Home_pt) | [Українська](Home_uk) | [Русский](Home_ru) | [中文](Home_zh) | [日本語](Home_ja)

---

**Un ambiente di sviluppo giochi visuale ispirato a GameMaker 7.0**

PyGameMaker è un IDE open-source che rende accessibile la creazione di giochi 2D attraverso la programmazione visuale a blocchi (Google Blockly) e un sistema evento-azione. Crea giochi senza conoscenze approfondite di programmazione, poi esportali per Windows, Linux, HTML5 o piattaforme mobili.

---

## Funzionalità principali

| Funzionalità | Descrizione |
|--------------|-------------|
| **Programmazione visuale** | Codifica drag-and-drop con Google Blockly 12.x |
| **Sistema evento-azione** | Logica basata su eventi compatibile con GameMaker 7.0 |
| **Esportazione multipiattaforma** | Windows EXE, HTML5, Linux, Kivy (mobile/desktop) |
| **Gestione risorse** | Sprite, suoni, sfondi, font e stanze |
| **Interfaccia multilingue** | Inglese, francese, tedesco, italiano, spagnolo, portoghese, russo, cinese, ucraino, giapponese |
| **Estensibile** | Sistema di plugin per eventi e azioni personalizzati |

---

## Per iniziare

### Requisiti di sistema

- **Python** 3.10 o superiore
- **Sistema operativo:** Windows, Linux o macOS

### Installazione

1. Clona il repository:
   ```bash
   git clone https://github.com/Gabe1290/pythongm.git
   cd pythongm
   ```

2. Crea un ambiente virtuale (consigliato):
   ```bash
   python -m venv venv
   source venv/bin/activate  # Linux/macOS
   # oppure
   venv\Scripts\activate     # Windows
   ```

3. Installa le dipendenze:
   ```bash
   pip install -r requirements.txt
   ```

4. Avvia PyGameMaker:
   ```bash
   python main.py
   ```

---

## Concetti fondamentali

### Oggetti
Entità di gioco con sprite, proprietà e comportamenti. Ogni oggetto può avere più eventi con azioni associate.

### Eventi
Trigger che eseguono azioni quando si verificano condizioni specifiche:
- **Create (Creazione)** - Quando viene creata un'istanza
- **Step (Passo)** - Ogni frame (tipicamente 60 FPS)
- **Draw (Disegno)** - Fase di rendering personalizzato
- **Destroy (Distruzione)** - Quando un'istanza viene distrutta
- **Keyboard (Tastiera)** - Tasto premuto, rilasciato o tenuto
- **Mouse** - Clic, movimento, entrata/uscita
- **Collision (Collisione)** - Quando le istanze si toccano
- **Alarm (Allarme)** - Timer a conto alla rovescia (12 disponibili)

### Azioni
Operazioni eseguite quando gli eventi si attivano. Oltre 80 azioni integrate per:
- Movimento e fisica
- Disegno e sprite
- Punteggio, vite e salute
- Suoni e musica
- Gestione di istanze e stanze

### Stanze (Rooms)
Livelli di gioco dove posizioni istanze di oggetti, imposti sfondi e definisci l'area di gioco.

---

## Programmazione visuale con Blockly

PyGameMaker integra Google Blockly per la programmazione visuale. I blocchi sono organizzati in categorie:

- **Eventi** - Create, Step, Draw, Keyboard, Mouse
- **Movimento** - Velocità, direzione, posizione, gravità
- **Temporizzazione** - Allarmi e ritardi
- **Disegno** - Forme, testo, sprite
- **Punteggio/Vite/Salute** - Tracciamento dello stato del gioco
- **Istanza** - Creare e distruggere oggetti
- **Stanza** - Navigazione e gestione
- **Valori** - Variabili ed espressioni
- **Suono** - Riproduzione audio
- **Output** - Debug e visualizzazione

---

## Opzioni di esportazione

### Windows EXE
Eseguibili Windows autonomi usando PyInstaller. Nessun Python richiesto sulla macchina di destinazione.

### HTML5
Giochi web in file singolo che funzionano in qualsiasi browser moderno. Compressi con gzip per caricamento veloce.

### Linux
Eseguibili Linux nativi per ambienti Python 3.10+.

### Kivy
App multipiattaforma per mobile (iOS/Android) e desktop tramite Buildozer.

---

## Struttura del progetto

```
nome_progetto/
├── project.json      # Configurazione del progetto
├── backgrounds/      # Immagini di sfondo e metadati
├── data/             # File dati personalizzati
├── fonts/            # Definizioni dei font
├── objects/          # Definizioni degli oggetti (JSON)
├── rooms/            # Layout delle stanze (JSON)
├── scripts/          # Script personalizzati
├── sounds/           # File audio e metadati
├── sprites/          # Immagini sprite e metadati
└── thumbnails/       # Miniature generate
```

---

## Contenuto del Wiki

### Documentazione in italiano
- [[Iniziare-it|Per iniziare]] - Primi passi con PyGameMaker
- [[Primo-Gioco-it|Crea il tuo primo gioco]] - Tutorial passo-passo
- [[Editor-Oggetti-it|Editor oggetti]] - Lavorare con gli oggetti di gioco
- [[Editor-Stanze-it|Editor stanze]] - Progettare livelli
- [[Eventi-e-Azioni-it|Eventi e azioni]] - Riferimento della logica di gioco
- [[Programmazione-Visuale-it|Programmazione visuale]] - Usare i blocchi Blockly
- [[Esportare-Giochi-it|Esportare giochi]] - Compilare per diverse piattaforme
- [[FAQ-it|FAQ]] - Domande frequenti

---

## Contribuire

I contributi sono benvenuti! Consulta le nostre linee guida per:
- Segnalazioni di bug e richieste di funzionalità
- Contributi al codice
- Traduzioni
- Miglioramenti alla documentazione

---

## Licenza

PyGameMaker è rilasciato sotto la **GNU General Public License v3 (GPLv3)**.

Copyright (c) 2024-2025 Gabriel Thullen

---

## Link

- [Repository GitHub](https://github.com/Gabe1290/pythongm)
- [Issue Tracker](https://github.com/Gabe1290/pythongm/issues)
- [Releases](https://github.com/Gabe1290/pythongm/releases)
