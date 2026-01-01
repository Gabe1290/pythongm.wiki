# PyGameMaker IDE

> **Choisissez votre langue:**
>
> [English](Home) | [Français](Home-fr) | [Deutsch](Home-de) | [Italiano](Home-it) | [Español](Home-es) | [Português](Home-pt) | [Українська](Home-uk) | [Русский](Home-ru) | [中文](Home-zh) | [日本語](Home-ja)

---

**Un environnement de développement de jeux vidéo inspiré de GameMaker 7.0**

PyGameMaker est un IDE open-source qui rend la création de jeux 2D accessible grâce à la programmation visuelle par blocs (Google Blockly) et un système événement-action. Créez des jeux sans connaissances approfondies en programmation, puis exportez-les vers Windows, Linux, HTML5 ou les plateformes mobiles.

---

## Fonctionnalités

| Fonctionnalité | Description |
|----------------|-------------|
| **Programmation visuelle** | Codage par glisser-déposer avec Google Blockly 12.x |
| **Système événement-action** | Logique événementielle compatible GameMaker 7.0 |
| **Export multi-plateforme** | Windows EXE, HTML5, Linux, Kivy (mobile/bureau) |
| **Gestion des ressources** | Sprites, sons, arrière-plans, polices et salles |
| **Interface multilingue** | Anglais, français, allemand, italien, espagnol, portugais, russe, chinois, ukrainien, japonais |
| **Extensible** | Système de plugins pour événements et actions personnalisés |

---

## Démarrage

### Configuration requise

- **Python** 3.10 ou supérieur
- **Système d'exploitation:** Windows, Linux ou macOS

### Installation

1. Clonez le dépôt:
   ```bash
   git clone https://github.com/Gabe1290/pythongm.git
   cd pythongm
   ```

2. Créez un environnement virtuel (recommandé):
   ```bash
   python -m venv venv
   source venv/bin/activate  # Linux/macOS
   # ou
   venv\Scripts\activate     # Windows
   ```

3. Installez les dépendances:
   ```bash
   pip install -r requirements.txt
   ```

4. Lancez PyGameMaker:
   ```bash
   python main.py
   ```

---

## Concepts de base

### Objets
Entités de jeu avec sprites, propriétés et comportements. Chaque objet peut avoir plusieurs événements avec des actions associées.

### Événements
Déclencheurs qui exécutent des actions lorsque des conditions spécifiques se produisent:
- **Create (Création)** - Quand une instance est créée
- **Step (Pas)** - À chaque image (généralement 60 FPS)
- **Draw (Dessin)** - Phase de rendu personnalisé
- **Destroy (Destruction)** - Quand une instance est détruite
- **Keyboard (Clavier)** - Touche pressée, relâchée ou maintenue
- **Mouse (Souris)** - Clics, mouvement, entrée/sortie
- **Collision** - Quand des instances se touchent
- **Alarm (Alarme)** - Minuteries (12 disponibles)

### Actions
Opérations effectuées lorsque les événements se déclenchent. Plus de 80 actions intégrées pour:
- Mouvement et physique
- Dessin et sprites
- Score, vies et santé
- Son et musique
- Gestion des instances et des salles

### Salles (Rooms)
Niveaux de jeu où vous placez des instances d'objets, définissez les arrière-plans et délimitez la zone de jeu.

---

## Programmation visuelle avec Blockly

PyGameMaker intègre Google Blockly pour la programmation visuelle. Les blocs sont organisés en catégories:

- **Événements** - Create, Step, Draw, Keyboard, Mouse
- **Mouvement** - Vitesse, direction, position, gravité
- **Timing** - Alarmes et délais
- **Dessin** - Formes, texte, sprites
- **Score/Vies/Santé** - Suivi de l'état du jeu
- **Instance** - Créer et détruire des objets
- **Salle** - Navigation et gestion
- **Valeurs** - Variables et expressions
- **Son** - Lecture audio
- **Sortie** - Débogage et affichage

---

## Options d'exportation

### Windows EXE
Exécutables Windows autonomes utilisant PyInstaller. Aucun Python requis sur la machine cible.

### HTML5
Jeux web en fichier unique qui fonctionnent dans n'importe quel navigateur moderne. Compressés avec gzip pour un chargement rapide.

### Linux
Exécutables Linux natifs pour les environnements Python 3.10+.

### Kivy
Applications multiplateformes pour mobile (iOS/Android) et bureau via Buildozer.

---

## Structure d'un projet

```
nom_du_projet/
├── project.json      # Configuration du projet
├── backgrounds/      # Images d'arrière-plan et métadonnées
├── data/             # Fichiers de données personnalisés
├── fonts/            # Définitions de polices
├── objects/          # Définitions d'objets (JSON)
├── rooms/            # Disposition des salles (JSON)
├── scripts/          # Scripts personnalisés
├── sounds/           # Fichiers audio et métadonnées
├── sprites/          # Images de sprites et métadonnées
└── thumbnails/       # Miniatures générées
```

---

## Contenu du Wiki

### Documentation en français
- [[Demarrage-fr|Démarrage]] - Premiers pas avec PyGameMaker
- [[Premier-Jeu-fr|Créer votre premier jeu]] - Tutoriel pas à pas
- [[Editeur-Objets-fr|Éditeur d'objets]] - Travailler avec les objets
- [[Editeur-Salles-fr|Éditeur de salles]] - Concevoir des niveaux
- [[Evenements-Actions-fr|Événements et actions]] - Référence de la logique de jeu
- [[Programmation-Visuelle-fr|Programmation visuelle]] - Utiliser les blocs Blockly
- [[Exportation-fr|Exporter vos jeux]] - Compiler pour différentes plateformes
- [[FAQ-fr|FAQ]] - Questions fréquemment posées

---

## Contribuer

Les contributions sont les bienvenues ! Consultez nos directives pour:
- Signaler des bugs et demander des fonctionnalités
- Contribuer au code
- Traductions
- Améliorer la documentation

---

## Licence

PyGameMaker est sous licence **GNU General Public License v3 (GPLv3)**.

Copyright (c) 2024-2025 Gabriel Thullen

---

## Liens

- [Dépôt GitHub](https://github.com/Gabe1290/pythongm)
- [Suivi des problèmes](https://github.com/Gabe1290/pythongm/issues)
- [Versions](https://github.com/Gabe1290/pythongm/releases)
