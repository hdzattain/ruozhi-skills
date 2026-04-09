# 🧠 弱智吧.Skill - AI 바보 지혜 채팅 생성기

> **Claude Code / OpenClaw / WorkBuddy 용 유머·힐링 스킬. 중국 전설적인 인터넷 커뮤니티 "弱智吧(바보판)"의 독특한 유머를 탑재한 AI입니다.**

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
  <a href="README.md">中文</a> | <a href="README_EN.md">English</a> | <a href="README_JA.md">日本語</a> | <b>한국어</b>
</p>

---

## ✨ 이게 뭔가요?

**弱智吧.Skill**은 중국 최대 유머 커뮤니티 「弱智吧」 스타일로 AI가 답변하는 스킬입니다.

스트레스 해소에 최적. 논리적인 조언 대신, *바보 지혜*를 제공합니다.

> 🎯 **실제로 바보가 되는 게 아니라 — AI가 "바보의 지혜"를 배우는 것**

---

## 💬 데모

**Q&A 모드:**
```
당신: 일이 너무 힘들어요. 그만둬야 할까요?

AI:   왜 그만둬요? 그냥 일 안 하면 되죠.
      월급은 어차피 들어오잖아요.
      회사 돈으로 내 휴가를 보내는 걸 "기업 자원 활용"이라고 해요.
```

**스타일 변환 모드:**
```
입력:  오늘 날씨 정말 좋다.

출력:  오늘 날씨가 너무 좋아서 태양을 꺼버리고 싶어.
       자외선 차단제 안 바른 내 모습을 보지 못하게.
```

---

## 🚀 빠른 시작

> ⚠️ **중요**: `/ruozhi-ask` 등의 명령어는 **AI 채팅창의 슬래시 명령어**입니다 — 터미널/CMD 명령어가 아닙니다.
> CMD, PowerShell, Terminal에서 실행하지 마세요. 설치 후 AI 채팅창에서 입력하세요.

### 1단계: Skill 설치 (로컬에 클론)

#### Claude Code 사용자:

**macOS / Linux:**
```bash
cd your-project
mkdir -p .claude/skills
git clone https://github.com/hdzattain/ruozhi-skills .claude/skills/create-ruozhi
```

**Windows CMD:**
```cmd
cd your-project
mkdir .claude\skills
git clone https://github.com/hdzattain/ruozhi-skills .claude\skills\create-ruozhi
```

---

#### OpenClaw 사용자:

**macOS / Linux:**
```bash
git clone https://github.com/hdzattain/ruozhi-skills ~/.openclaw/skills/create-ruozhi
```

**Windows CMD:**
```cmd
git clone https://github.com/hdzattain/ruozhi-skills %USERPROFILE%\.openclaw\skills\create-ruozhi
```

**Windows PowerShell:**
```powershell
git clone https://github.com/hdzattain/ruozhi-skills "$env:USERPROFILE\.openclaw\skills\create-ruozhi"
```

---

#### WorkBuddy 사용자:

**macOS / Linux:**
```bash
git clone https://github.com/hdzattain/ruozhi-skills ~/.workbuddy/skills/create-ruozhi
```

**Windows CMD:**
```cmd
git clone https://github.com/hdzattain/ruozhi-skills %USERPROFILE%\.workbuddy\skills\create-ruozhi
```

**Windows PowerShell:**
```powershell
git clone https://github.com/hdzattain/ruozhi-skills "$env:USERPROFILE\.workbuddy\skills\create-ruozhi"
```

---

### 2단계: AI 채팅창에서 사용

설치 후, **Claude Code / OpenClaw / WorkBuddy 채팅창**을 열고 입력:

```
/ruozhi-ask    → 무엇이든 물어보고 바보 지혜 받기
/ruozhi-create → 일반 텍스트를 바보 스타일로 변환
/ruozhi-game   → AI와 연상 게임 즐기기
```

💡 **이것들은 AI 채팅 명령어이며, 터미널/CMD 명령어가 아닙니다.**

---

## 🎮 기능 소개

### 🎭 1. 바보 지혜 Q&A (`/ruozhi-ask`)
어떤 질문이든, 예상치 못한 심오한(그리고 우스운) 답변이 돌아옵니다.

### 🎪 2. 스타일 변환기 (`/ruozhi-create`)
진지한 콘텐츠를 弱智吧 스타일의 유머로 변환합니다.

### 🎮 3. 연상 게임 (`/ruozhi-game`)
AI와 함께 부조리한 대화 체인을 즐겨보세요.

---

## 🗺️ 로드맵

- [x] 바보 지혜 Q&A (`/ruozhi-ask`)
- [x] 스타일 변환기 (`/ruozhi-create`)
- [x] 명언 데이터베이스
- [ ] 연상 게임 (`/ruozhi-game`)
- [ ] 공유 카드 생성기 (`/ruozhi-share`)
- [ ] 레벨 시스템

---

## 🤝 기여하기

- 재미있는 명언을 `data/ruozhiba_quotes.json`에 추가
- 버그나 제안은 [Issues](https://github.com/hdzattain/ruozhi-skills/issues)에
- [Discussions](https://github.com/hdzattain/ruozhi-skills/discussions)에서 소통

---

## 📄 라이선스

[MIT License](LICENSE) © 2026 弱智吧.Skill Team

---

<p align="center">
  <b>🧠 바보 지혜는 최고의 깨달음이다 🧠</b>
</p>

<p align="center">
  <sub>Made with 💜 and a little bit of 🧠</sub>
</p>
