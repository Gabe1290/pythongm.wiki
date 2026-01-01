# PyGameMaker IDE

> **选择您的语言:**
>
> [English](Home) | [Français](Home-fr) | [Deutsch](Home-de) | [Italiano](Home-it) | [Español](Home-es) | [Português](Home-pt) | [Українська](Home-uk) | [Русский](Home-ru) | [中文](Home-zh) | [日本語](Home-ja)

---

**受 GameMaker 7.0 启发的可视化游戏开发环境**

PyGameMaker 是一个开源 IDE，通过可视化积木式编程（Google Blockly）和事件-动作系统，使 2D 游戏创作变得简单易懂。无需深厚的编程知识即可创建游戏，然后将其导出到 Windows、Linux、HTML5 或移动平台。

---

## 主要功能

| 功能 | 描述 |
|------|------|
| **可视化编程** | 使用 Google Blockly 12.x 进行拖放式编码 |
| **事件-动作系统** | 兼容 GameMaker 7.0 的事件驱动逻辑 |
| **多平台导出** | Windows EXE、HTML5、Linux、Kivy（移动/桌面）|
| **资源管理** | 精灵、声音、背景、字体和房间 |
| **多语言界面** | 英语、法语、德语、意大利语、西班牙语、葡萄牙语、俄语、中文、乌克兰语、日语 |
| **可扩展** | 用于自定义事件和动作的插件系统 |

---

## 入门指南

### 系统要求

- **Python** 3.10 或更高版本
- **操作系统:** Windows、Linux 或 macOS

### 安装

1. 克隆仓库：
   ```bash
   git clone https://github.com/Gabe1290/pythongm.git
   cd pythongm
   ```

2. 创建虚拟环境（推荐）：
   ```bash
   python -m venv venv
   source venv/bin/activate  # Linux/macOS
   # 或
   venv\Scripts\activate     # Windows
   ```

3. 安装依赖：
   ```bash
   pip install -r requirements.txt
   ```

4. 运行 PyGameMaker：
   ```bash
   python main.py
   ```

---

## 核心概念

### 对象
具有精灵、属性和行为的游戏实体。每个对象可以有多个事件及其关联的动作。

### 事件
在特定条件发生时执行动作的触发器：
- **Create（创建）** - 当实例被创建时
- **Step（步进）** - 每一帧（通常 60 FPS）
- **Draw（绘制）** - 自定义渲染阶段
- **Destroy（销毁）** - 当实例被销毁时
- **Keyboard（键盘）** - 按键按下、释放或保持
- **Mouse（鼠标）** - 点击、移动、进入/离开
- **Collision（碰撞）** - 当实例接触时
- **Alarm（闹钟）** - 倒计时器（12个可用）

### 动作
事件触发时执行的操作。80多个内置动作用于：
- 移动和物理
- 绘制和精灵
- 分数、生命和健康
- 声音和音乐
- 实例和房间管理

### 房间（Rooms）
放置对象实例、设置背景和定义游戏区域的游戏关卡。

---

## Wiki 内容

### 中文文档
- [[入门指南-zh|入门指南]] - PyGameMaker 入门
- [[第一个游戏-zh|创建您的第一个游戏]] - 分步教程
- [[对象编辑器-zh|对象编辑器]] - 使用游戏对象
- [[房间编辑器-zh|房间编辑器]] - 设计关卡
- [[事件和动作-zh|事件和动作]] - 游戏逻辑参考
- [[可视化编程-zh|可视化编程]] - 使用 Blockly 积木
- [[导出游戏-zh|导出游戏]] - 为不同平台构建
- [[FAQ-zh|FAQ]] - 常见问题

---

## 许可证

PyGameMaker 在 **GNU 通用公共许可证 v3 (GPLv3)** 下发布。

Copyright (c) 2024-2025 Gabriel Thullen

---

## 链接

- [GitHub 仓库](https://github.com/Gabe1290/pythongm)
- [问题追踪](https://github.com/Gabe1290/pythongm/issues)
- [发布版本](https://github.com/Gabe1290/pythongm/releases)
