# 🧠 弱智吧.Skill - AIバカ知恵チャットジェネレーター

> **Claude Code / OpenClaw / WorkBuddy 向けの爆笑・癒しスキル。中国の伝説的ネット掲示板「弱智吧（バカ板）」の独特なユーモアを搭載したAIです。**

<p align="center">
  <a href="https://github.com/hdzattain/ruozhi-skills/stargazers">
    <img alt="GitHub stars" src="https://img.shields.io/github/stars/hdzattain/ruozhi-skills?style=social">
  </a>
  <a href="https://github.com/hdzattain/ruozhi-skills/issues">
    <img alt="GitHub issues" src="https://img.shields.io/github/issues/hdzattain/ruozhi-skills">
  </a>
  <a href="LICENSE">
    <img alt="License" src="https://img.shields.io/badge/license-MIT-blue.svg">
  </a>
</p>

<p align="center">
  <a href="README.md">中文</a> | <a href="README_EN.md">English</a> | <b>日本語</b> | <a href="README_KO.md">한국어</a>
</p>

---

## ✨ これは何？

**弱智吧.Skill** は、中国最大のユーモア掲示板「弱智吧」のスタイルでAIが回答するスキルです。

ストレス解消に最適。論理的なアドバイスではなく、*バカ知恵*をお届けします。

> 🎯 **本当にバカになるわけではない — AIが「バカの知恵」を学ぶ**

---

## 💬 デモ

**Q&Aモード：**
```
あなた: 仕事が辛い。辞めるべき？

AI:    なぜ辞める？働かなければいいだけ。
       給料はどうせ入る。会社のお金で自分の休暇を取ることを
       「コーポレートリソースの活用」という。
```

**スタイル変換モード：**
```
入力:  今日はいい天気だ。

出力:  今日はいい天気すぎる。太陽を消してしまいたい。
       日焼け止めを塗っていない私を見られたくないから。
```

---

## 🚀 クイックスタート

> ⚠️ **重要**：`/ruozhi-ask` などのコマンドは **AIチャット欄のスラッシュコマンド** です — ターミナル/CMDコマンドではありません。
> CMD・PowerShell・Terminalでは実行しないでください。インストール後、AIチャット欄で入力してください。

### ステップ1：Skillをインストール（ローカルにクローン）

#### Claude Code ユーザー向け：

**macOS / Linux：**
```bash
cd your-project
mkdir -p .claude/skills
git clone https://github.com/hdzattain/ruozhi-skills .claude/skills/create-ruozhi
```

**Windows CMD：**
```cmd
cd your-project
mkdir .claude\skills
git clone https://github.com/hdzattain/ruozhi-skills .claude\skills\create-ruozhi
```

---

#### OpenClaw ユーザー向け：

**macOS / Linux：**
```bash
git clone https://github.com/hdzattain/ruozhi-skills ~/.openclaw/skills/create-ruozhi
```

**Windows CMD：**
```cmd
git clone https://github.com/hdzattain/ruozhi-skills %USERPROFILE%\.openclaw\skills\create-ruozhi
```

**Windows PowerShell：**
```powershell
git clone https://github.com/hdzattain/ruozhi-skills "$env:USERPROFILE\.openclaw\skills\create-ruozhi"
```

---

#### WorkBuddy ユーザー向け：

**macOS / Linux：**
```bash
git clone https://github.com/hdzattain/ruozhi-skills ~/.workbuddy/skills/create-ruozhi
```

**Windows CMD：**
```cmd
git clone https://github.com/hdzattain/ruozhi-skills %USERPROFILE%\.workbuddy\skills\create-ruozhi
```

**Windows PowerShell：**
```powershell
git clone https://github.com/hdzattain/ruozhi-skills "$env:USERPROFILE\.workbuddy\skills\create-ruozhi"
```

---

### ステップ2：AIチャット欄で使用

インストール後、**Claude Code / OpenClaw / WorkBuddy のチャット欄**を開いて入力：

```
/ruozhi-ask    → 何でも聞いて、バカ知恵をもらう
/ruozhi-create → 普通のテキストをバカスタイルに変換
/ruozhi-game   → AIと連想ゲームで遊ぶ
```

💡 **これらはAIチャットコマンドであり、ターミナル/CMDコマンドではありません。**

---

## 🎮 機能紹介

### 🎭 1. バカ知恵Q&A (`/ruozhi-ask`)
どんな質問も、予想外に深い（そして馬鹿げた）答えが返ってくる。

### 🎪 2. スタイル変換器 (`/ruozhi-create`)
真面目なコンテンツを弱智吧スタイルのユーモアに変換。

### 🎮 3. 連想ゲーム (`/ruozhi-game`)
AIと一緒に不条理な対話チェーンを楽しむ。

---

## 🗺️ ロードマップ

- [x] バカ知恵Q&A (`/ruozhi-ask`)
- [x] スタイル変換器 (`/ruozhi-create`)
- [x] 語録データベース
- [ ] 連想ゲーム (`/ruozhi-game`)
- [ ] シェアカード生成 (`/ruozhi-share`)
- [ ] レベルシステム

---

## 🤝 コントリビュート

- おもしろい語録を `data/ruozhiba_quotes.json` に追加
- バグや提案は [Issues](https://github.com/hdzattain/ruozhi-skills/issues) へ
- [Discussions](https://github.com/hdzattain/ruozhi-skills/discussions) で交流

---

## 📄 ライセンス

[MIT License](LICENSE) © 2026 弱智吧.Skill Team

---

<p align="center">
  <b>🧠 バカ知恵は最高の悟りである 🧠</b>
</p>

<p align="center">
  <sub>Made with 💜 and a little bit of 🧠</sub>
</p>
