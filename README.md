# 🎬 Remotion + Claude Code + Antigravity 영상 자동화

> React 기반 프로그래매틱 영상 제작과 AI 코딩 에이전트를 결합한 범용 영상 프로젝트 자동화 시스템

## 📖 목차

- [프로젝트 개요](#프로젝트-개요)
- [핵심 분석 보고서](#핵심-분석-보고서)
- [설치 가이드](#설치-가이드)
- [참고 링크](#참고-링크)

---

## 프로젝트 개요

이 프로젝트는 **Remotion**(React 기반 영상 제작 프레임워크)과 **Claude Code**(AI 코딩 에이전트)를 결합하여 영상 디자이너가 자연어 프롬프트만으로 모션그래픽, 인포그래픽, 타이틀 시퀀스 등 다양한 영상 프로젝트를 자동화하는 시스템에 대한 분석 및 활용 전략을 담고 있습니다.

### 기존 Antigravity 시스템과의 관계

| 도구 | 용도 | 기술 스택 |
|------|------|----------|
| **Antigravity video_automator** | 유튜브 롱폼 오디오 드라마 자동 제작 | Python + Gemini API + Premiere Pro XML |
| **Claude Code + Remotion** | 범용 영상 디자인 자동화 (모션그래픽/편집 등) | React/TypeScript + AI 에이전트 |

> ⚠️ **두 시스템은 독립 병행 운용합니다. Antigravity를 "개조"할 필요가 없습니다.**

---

## 핵심 분석 보고서

상세 보고서는 `docs/` 폴더에 있습니다:

| 문서 | 내용 |
|------|------|
| [`docs/01_remotion_분석.md`](docs/01_remotion_분석.md) | Remotion 프레임워크 완전 분석 |
| [`docs/02_claude_code_연동.md`](docs/02_claude_code_연동.md) | Claude Code + OpenRouter/Ollama 연동 방법 |
| [`docs/03_gemma4_활용.md`](docs/03_gemma4_활용.md) | Ollama Gemma 4 (e2b/e4b) 모델 분석 및 활용 |
| [`docs/04_실행_체크리스트.md`](docs/04_실행_체크리스트.md) | 즉시 실행 가능한 설치/설정 가이드 |

---

## 설치 가이드 (Quick Start)

### 1. Claude Code 설치

```powershell
# Windows PowerShell
irm https://claude.ai/install.ps1 | iex

# 또는 winget
winget install Anthropic.ClaudeCode
```

### 2. Remotion 프로젝트 생성

```bash
npx create-video@latest
# Template: Blank, TailwindCSS: Yes, Agent Skills: Yes
```

### 3. OpenRouter 연동 (무료/저렴한 모델 사용)

```powershell
$env:ANTHROPIC_BASE_URL = "https://openrouter.ai/api/v1"
$env:ANTHROPIC_API_KEY = "sk-or-v1-YOUR-KEY"
$env:ANTHROPIC_MODEL = "google/gemma-4-27b-it:free"
```

### 4. 작업 시작

```bash
# 터미널 1: 실시간 프리뷰
npm run dev

# 터미널 2: AI 에이전트
claude
```

---

## 참고 링크

- **Remotion**: https://www.remotion.dev/
- **Remotion GitHub**: https://github.com/remotion-dev/remotion (⭐ 42k)
- **Remotion AI 문서**: https://www.remotion.dev/docs/ai/
- **Remotion Agent Skills**: https://www.remotion.dev/docs/ai/skills
- **Claude Code 공식 문서**: https://docs.anthropic.com/en/docs/claude-code/overview
- **OpenRouter**: https://openrouter.ai/
- **Ollama Gemma 4**: https://ollama.com/library/gemma4
- **참고 영상 (Remotion 튜토리얼)**: https://www.youtube.com/watch?v=yKu1NHRFV4k
- **참고 영상 (Claude Code + OpenRouter)**: https://www.youtube.com/watch?v=0HtSBV-77vU

---

## 라이선스

이 문서는 개인 연구/분석 목적으로 작성되었습니다.
