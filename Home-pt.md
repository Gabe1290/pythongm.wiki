# PyGameMaker IDE

> **Selecione seu idioma:**
>
> [English](Home) | [Français](Home-fr) | [Deutsch](Home-de) | [Italiano](Home-it) | [Español](Home-es) | [Português](Home-pt) | [Українська](Home-uk) | [Русский](Home-ru) | [中文](Home-zh) | [日本語](Home-ja)

---

**Um ambiente de desenvolvimento de jogos visual inspirado no GameMaker 7.0**

PyGameMaker é uma IDE de código aberto que torna a criação de jogos 2D acessível através de programação visual baseada em blocos (Google Blockly) e um sistema de eventos-ações. Crie jogos sem conhecimento profundo de programação e exporte-os para Windows, Linux, HTML5 ou plataformas móveis.

---

## Recursos principais

| Recurso | Descrição |
|---------|-----------|
| **Programação visual** | Codificação arrastar e soltar com Google Blockly 12.x |
| **Sistema evento-ação** | Lógica baseada em eventos compatível com GameMaker 7.0 |
| **Exportação multiplataforma** | Windows EXE, HTML5, Linux, Kivy (móvel/desktop) |
| **Gerenciamento de recursos** | Sprites, sons, fundos, fontes e salas |
| **Interface multilíngue** | Inglês, francês, alemão, italiano, espanhol, português, russo, chinês, ucraniano, japonês |
| **Extensível** | Sistema de plugins para eventos e ações personalizados |

---

## Primeiros passos

### Requisitos do sistema

- **Python** 3.10 ou superior
- **Sistema operacional:** Windows, Linux ou macOS

### Instalação

1. Clone o repositório:
   ```bash
   git clone https://github.com/Gabe1290/pythongm.git
   cd pythongm
   ```

2. Crie um ambiente virtual (recomendado):
   ```bash
   python -m venv venv
   source venv/bin/activate  # Linux/macOS
   # ou
   venv\Scripts\activate     # Windows
   ```

3. Instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```

4. Execute PyGameMaker:
   ```bash
   python main.py
   ```

---

## Conceitos básicos

### Objetos
Entidades do jogo com sprites, propriedades e comportamentos. Cada objeto pode ter múltiplos eventos com ações associadas.

### Eventos
Gatilhos que executam ações quando condições específicas ocorrem:
- **Create (Criar)** - Quando uma instância é criada
- **Step (Passo)** - Cada frame (tipicamente 60 FPS)
- **Draw (Desenhar)** - Fase de renderização personalizada
- **Destroy (Destruir)** - Quando uma instância é destruída
- **Keyboard (Teclado)** - Tecla pressionada, liberada ou mantida
- **Mouse** - Cliques, movimento, entrada/saída
- **Collision (Colisão)** - Quando instâncias se tocam
- **Alarm (Alarme)** - Temporizadores de contagem regressiva (12 disponíveis)

### Ações
Operações realizadas quando eventos são acionados. Mais de 80 ações integradas para:
- Movimento e física
- Desenho e sprites
- Pontuação, vidas e saúde
- Som e música
- Gerenciamento de instâncias e salas

### Salas (Rooms)
Níveis do jogo onde você coloca instâncias de objetos, define fundos e delimita a área de jogo.

---

## Conteúdo do Wiki

### Documentação em português
- [[Comecar-pt|Primeiros passos]] - Primeiros passos com PyGameMaker
- [[Primeiro-Jogo-pt|Crie seu primeiro jogo]] - Tutorial passo a passo
- [[Editor-Objetos-pt|Editor de objetos]] - Trabalhando com objetos do jogo
- [[Editor-Salas-pt|Editor de salas]] - Projetando níveis
- [[Eventos-e-Acoes-pt|Eventos e ações]] - Referência de lógica do jogo
- [[Programacao-Visual-pt|Programação visual]] - Usando blocos Blockly
- [[Exportar-Jogos-pt|Exportar jogos]] - Compilar para diferentes plataformas
- [[FAQ-pt|FAQ]] - Perguntas frequentes

---

## Licença

PyGameMaker é licenciado sob a **GNU General Public License v3 (GPLv3)**.

Copyright (c) 2024-2025 Gabriel Thullen

---

## Links

- [Repositório GitHub](https://github.com/Gabe1290/pythongm)
- [Issue Tracker](https://github.com/Gabe1290/pythongm/issues)
- [Releases](https://github.com/Gabe1290/pythongm/releases)
