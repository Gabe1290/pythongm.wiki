# PyGameMaker IDE

> **言語を選択:**
>
> [English](Home) | [Français](Home_fr) | [Deutsch](Home_de) | [Italiano](Home_it) | [Español](Home_es) | [Português](Home_pt) | [Українська](Home_uk) | [Русский](Home_ru) | [中文](Home_zh) | [日本語](Home_ja)

---

**GameMaker 7.0 にインスパイアされたビジュアルゲーム開発環境**

PyGameMaker は、ビジュアルブロックプログラミング（Google Blockly）とイベント-アクションシステムを通じて、2Dゲーム作成を誰でも簡単に行えるオープンソースIDEです。深いプログラミング知識がなくてもゲームを作成し、Windows、Linux、HTML5、モバイルプラットフォームにエクスポートできます。

---

## 主な機能

| 機能 | 説明 |
|------|------|
| **ビジュアルプログラミング** | Google Blockly 12.x によるドラッグ＆ドロップコーディング |
| **イベント-アクションシステム** | GameMaker 7.0 互換のイベント駆動ロジック |
| **マルチプラットフォームエクスポート** | Windows EXE、HTML5、Linux、Kivy（モバイル/デスクトップ）|
| **アセット管理** | スプライト、サウンド、背景、フォント、ルーム |
| **多言語インターフェース** | 英語、フランス語、ドイツ語、イタリア語、スペイン語、ポルトガル語、ロシア語、中国語、ウクライナ語、日本語 |
| **拡張可能** | カスタムイベントとアクション用のプラグインシステム |

---

## はじめに

### システム要件

- **Python** 3.10 以上
- **オペレーティングシステム:** Windows、Linux、または macOS

### インストール

1. リポジトリをクローン：
   ```bash
   git clone https://github.com/Gabe1290/pythongm.git
   cd pythongm
   ```

2. 仮想環境を作成（推奨）：
   ```bash
   python -m venv venv
   source venv/bin/activate  # Linux/macOS
   # または
   venv\Scripts\activate     # Windows
   ```

3. 依存関係をインストール：
   ```bash
   pip install -r requirements.txt
   ```

4. PyGameMaker を実行：
   ```bash
   python main.py
   ```

---

## 基本概念

### オブジェクト
スプライト、プロパティ、動作を持つゲームエンティティ。各オブジェクトは複数のイベントと関連するアクションを持つことができます。

### イベント
特定の条件が発生したときにアクションを実行するトリガー：
- **Create（作成）** - インスタンスが作成されたとき
- **Step（ステップ）** - 毎フレーム（通常60 FPS）
- **Draw（描画）** - カスタムレンダリングフェーズ
- **Destroy（破棄）** - インスタンスが破棄されたとき
- **Keyboard（キーボード）** - キーの押下、解放、保持
- **Mouse（マウス）** - クリック、移動、進入/退出
- **Collision（衝突）** - インスタンス同士が接触したとき
- **Alarm（アラーム）** - カウントダウンタイマー（12個使用可能）

### アクション
イベントがトリガーされたときに実行される操作。80以上の組み込みアクション：
- 移動と物理
- 描画とスプライト
- スコア、ライフ、ヘルス
- サウンドと音楽
- インスタンスとルーム管理

### ルーム（Rooms）
オブジェクトインスタンスを配置し、背景を設定し、プレイエリアを定義するゲームレベル。

---

## Wiki コンテンツ

### 日本語ドキュメント
- [[はじめに-ja|はじめに]] - PyGameMaker の最初のステップ
- [[最初のゲーム-ja|最初のゲームを作る]] - ステップバイステップチュートリアル
- [[オブジェクトエディタ-ja|オブジェクトエディタ]] - ゲームオブジェクトの操作
- [[ルームエディタ-ja|ルームエディタ]] - レベルの設計
- [[イベントとアクション-ja|イベントとアクション]] - ゲームロジックリファレンス
- [[ビジュアルプログラミング-ja|ビジュアルプログラミング]] - Blockly ブロックの使用
- [[ゲームのエクスポート-ja|ゲームのエクスポート]] - 異なるプラットフォーム向けビルド
- [[FAQ-ja|FAQ]] - よくある質問

---

## ライセンス

PyGameMaker は **GNU General Public License v3 (GPLv3)** の下でライセンスされています。

Copyright (c) 2024-2025 Gabriel Thullen

---

## リンク

- [GitHub リポジトリ](https://github.com/Gabe1290/pythongm)
- [Issue Tracker](https://github.com/Gabe1290/pythongm/issues)
- [リリース](https://github.com/Gabe1290/pythongm/releases)
