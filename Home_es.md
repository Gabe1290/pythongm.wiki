# PyGameMaker IDE

> **Seleccione su idioma:**
>
> [English](Home) | [Français](Home_fr) | [Deutsch](Home_de) | [Italiano](Home_it) | [Español](Home_es) | [Português](Home_pt) | [Українська](Home_uk) | [Русский](Home_ru) | [中文](Home_zh) | [日本語](Home_ja)

---

**Un entorno de desarrollo de juegos visual inspirado en GameMaker 7.0**

PyGameMaker es un IDE de código abierto que hace accesible la creación de juegos 2D a través de programación visual basada en bloques (Google Blockly) y un sistema de eventos-acciones. Crea juegos sin conocimientos profundos de programación y luego expórtalos a Windows, Linux, HTML5 o plataformas móviles.

---

## Características principales

| Característica | Descripción |
|----------------|-------------|
| **Programación visual** | Codificación arrastrar y soltar con Google Blockly 12.x |
| **Sistema evento-acción** | Lógica basada en eventos compatible con GameMaker 7.0 |
| **Exportación multiplataforma** | Windows EXE, HTML5, Linux, Kivy (móvil/escritorio) |
| **Gestión de recursos** | Sprites, sonidos, fondos, fuentes y salas |
| **Interfaz multilingüe** | Inglés, francés, alemán, italiano, español, portugués, ruso, chino, ucraniano, japonés |
| **Extensible** | Sistema de plugins para eventos y acciones personalizados |

---

## Primeros pasos

### Requisitos del sistema

- **Python** 3.10 o superior
- **Sistema operativo:** Windows, Linux o macOS

### Instalación

1. Clonar el repositorio:
   ```bash
   git clone https://github.com/Gabe1290/pythongm.git
   cd pythongm
   ```

2. Crear un entorno virtual (recomendado):
   ```bash
   python -m venv venv
   source venv/bin/activate  # Linux/macOS
   # o
   venv\Scripts\activate     # Windows
   ```

3. Instalar dependencias:
   ```bash
   pip install -r requirements.txt
   ```

4. Ejecutar PyGameMaker:
   ```bash
   python main.py
   ```

---

## Conceptos básicos

### Objetos
Entidades del juego con sprites, propiedades y comportamientos. Cada objeto puede tener múltiples eventos con acciones asociadas.

### Eventos
Disparadores que ejecutan acciones cuando ocurren condiciones específicas:
- **Create (Crear)** - Cuando se crea una instancia
- **Step (Paso)** - Cada frame (típicamente 60 FPS)
- **Draw (Dibujar)** - Fase de renderizado personalizado
- **Destroy (Destruir)** - Cuando se destruye una instancia
- **Keyboard (Teclado)** - Tecla presionada, liberada o mantenida
- **Mouse (Ratón)** - Clics, movimiento, entrada/salida
- **Collision (Colisión)** - Cuando las instancias se tocan
- **Alarm (Alarma)** - Temporizadores de cuenta regresiva (12 disponibles)

### Acciones
Operaciones realizadas cuando se activan los eventos. Más de 80 acciones integradas para:
- Movimiento y física
- Dibujo y sprites
- Puntuación, vidas y salud
- Sonido y música
- Gestión de instancias y salas

### Salas (Rooms)
Niveles del juego donde colocas instancias de objetos, estableces fondos y defines el área de juego.

---

## Contenido del Wiki

### Documentación en español
- [[Empezar-es|Primeros pasos]] - Primeros pasos con PyGameMaker
- [[Primer-Juego-es|Crea tu primer juego]] - Tutorial paso a paso
- [[Editor-Objetos-es|Editor de objetos]] - Trabajar con objetos del juego
- [[Editor-Salas-es|Editor de salas]] - Diseñar niveles
- [[Eventos-y-Acciones-es|Eventos y acciones]] - Referencia de lógica del juego
- [[Programacion-Visual-es|Programación visual]] - Usar bloques Blockly
- [[Exportar-Juegos-es|Exportar juegos]] - Compilar para diferentes plataformas
- [[FAQ-es|FAQ]] - Preguntas frecuentes

---

## Licencia

PyGameMaker está licenciado bajo la **GNU General Public License v3 (GPLv3)**.

Copyright (c) 2024-2025 Gabriel Thullen

---

## Enlaces

- [Repositorio GitHub](https://github.com/Gabe1290/pythongm)
- [Issue Tracker](https://github.com/Gabe1290/pythongm/issues)
- [Releases](https://github.com/Gabe1290/pythongm/releases)
