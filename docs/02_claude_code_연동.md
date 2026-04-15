# 🤖 Claude Code + OpenRouter / Ollama 연동 가이드

> 분석일: 2026-04-15 | 작성: Antigravity AI Agent

---

## 1. "클로드 코드 기반 영상 자동화"의 실체

### Claude Code란?

**Claude Code**는 Anthropic이 만든 **AI 코딩 에이전트**입니다.

- 코드베이스를 읽고, 파일을 수정하고, 명령어를 실행
- 터미널, IDE(VS Code/Cursor), 데스크톱 앱, 웹에서 사용 가능
- 자연어 지시만으로 코드를 작성/수정/실행

### Claude Code + Remotion 조합의 동작 방식

```
사용자: "파란 그라데이션 배경에 텍스트가 스프링으로 튀어나오는 5초 인트로 만들어줘"
    ↓
Claude Code: Agent Skills 참조 → React 컴포넌트 코드 작성
    ↓
Remotion Studio: 실시간 프리뷰 (브라우저)
    ↓
사용자: "타이밍 조정, 색상 변경"
    ↓
Claude Code: 코드 수정
    ↓
npx remotion render → MP4 출력
```

### 핵심 구성 요소

| # | 요소 | 역할 | 비용 |
|---|------|------|------|
| 1 | **Claude Code** | AI 에이전트 프레임워크 ("경주차 차체") | 유료 구독 or OpenRouter |
| 2 | **LLM 모델** | 코드를 생성하는 두뇌 ("엔진") | Claude API / OpenRouter / Ollama 무료 |
| 3 | **Agent Skills** | Remotion 베스트 프랙티스 주입 | 무료 |
| 4 | **Remotion** | React → MP4 렌더링 | 오픈소스 |
| 5 | **Remotion Studio** | 실시간 프리뷰 | 무료 |

---

## 2. "개조"가 필요 없는 이유

해당 유튜브 영상([오후다섯씨 - Claude Code OpenRouter 무료 연동](https://www.youtube.com/watch?v=0HtSBV-77vU))이 보여주는 핵심:

> **Claude Code라는 에이전트 프레임워크는 그대로 두고, 그 안의 LLM 엔진만 교체하는 구조**

```
Claude Code (프레임워크) ← 항상 동일
    ↕
API 엔드포인트 변경만으로 두뇌 교체 가능:
    ├── Anthropic API (Claude Opus/Sonnet) — 유료
    ├── OpenRouter → 600+ 모델 (무료 포함) 
    └── Ollama 로컬 → Gemma 4 등 (완전 무료)
```

따라서:
- ✅ Claude Code를 그대로 설치
- ✅ Remotion 프로젝트를 그대로 생성
- ✅ Agent Skills를 그대로 설치
- ❌ Antigravity에 맞춰 "개조"할 필요 없음
- ❌ 이미지 생성, TTS 등을 Remotion에 억지로 넣을 필요 없음

### Antigravity와 Claude Code + Remotion의 관계

```
Antigravity (Python 기반, 현재 시스템)
  → 스토리 콘텐츠 자동 생산에 특화
  → Gemini API (이미지/TTS) + Premiere Pro XML
  → 목적: 유튜브 롱폼 오디오 드라마

Claude Code + Remotion (독립 도구)
  → 범용 영상 디자인/편집 자동화
  → React/TypeScript + AI 에이전트
  → 목적: 모션그래픽, 인포그래픽, 편집 영상 등
  → 직접 MP4 렌더링 (NLE 불필요)
```

**각각의 도구를 목적에 맞게 독립 운용하는 것이 최적입니다.**

---

## 3. Claude Code 설치 방법 (Windows)

### 방법 1: PowerShell 설치 (권장)

```powershell
irm https://claude.ai/install.ps1 | iex
```

### 방법 2: winget 설치

```powershell
winget install Anthropic.ClaudeCode
```

### 방법 3: CMD 설치

```cmd
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
```

### 설치 확인

```bash
claude --version
```

---

## 4. OpenRouter 연동 (무료 모델 사용)

### OpenRouter란?

**OpenRouter** = 세상 모든 LLM 600개+를 하나의 API로 통합하는 플랫폼

- 무료 모델 존재 (Gemma, Llama 등)
- OpenAI 호환 API 형식
- 가입: https://openrouter.ai/

### 설정 방법

```powershell
# PowerShell 환경변수 설정 (세션별)
$env:ANTHROPIC_BASE_URL = "https://openrouter.ai/api/v1"
$env:ANTHROPIC_API_KEY = "sk-or-v1-여기에-openrouter-api-키"
$env:ANTHROPIC_MODEL = "google/gemma-4-27b-it:free"
```

영구 설정 (시스템 환경변수):

```powershell
# 관리자 권한 PowerShell
[System.Environment]::SetEnvironmentVariable("ANTHROPIC_BASE_URL", "https://openrouter.ai/api/v1", "User")
[System.Environment]::SetEnvironmentVariable("ANTHROPIC_API_KEY", "sk-or-v1-여기에-openrouter-api-키", "User")
```

### OpenRouter에서 사용 가능한 추천 모델

| 모델 | 가격 | 특징 |
|------|------|------|
| `google/gemma-4-27b-it:free` | 무료 | Gemma 4 27B, 코딩 능력 우수 |
| `meta-llama/llama-4-maverick:free` | 무료 | Llama 4, 범용 성능 강 |
| `google/gemini-2.5-flash` | 저렴 | 빠른 응답, 코드 생성 |
| `anthropic/claude-sonnet-4` | 유료 | 최고 품질 |

---

## 5. Ollama 로컬 연동 (완전 무료, 오프라인)

### Ollama란?

로컬 PC에서 LLM을 실행하는 도구. 인터넷 없이도 동작 가능.

### 설치 및 모델 다운로드

```bash
# Ollama 설치 (https://ollama.com/download)
# Gemma 4 모델 다운로드
ollama pull gemma4:e4b  # 9.6GB, 권장
```

### Claude Code에 Ollama 연결

```powershell
$env:ANTHROPIC_BASE_URL = "http://localhost:11434/v1"
$env:ANTHROPIC_API_KEY = "ollama"
$env:ANTHROPIC_MODEL = "gemma4:e4b"
```

### Claude Code의 모델 설정 방법 (공식)

Claude Code는 여러 방법으로 모델을 변경할 수 있습니다:

```bash
# 1. 실행 시 지정
claude --model opus

# 2. 세션 중 변경
/model sonnet

# 3. 환경변수
export ANTHROPIC_MODEL=sonnet

# 4. 커스텀 모델 옵션
export ANTHROPIC_CUSTOM_MODEL_OPTION="my-gateway/model-name"
export ANTHROPIC_CUSTOM_MODEL_OPTION_NAME="My Custom Model"
```

### 모델 별칭 (Aliases)

| 별칭 | 실제 모델 |
|------|----------|
| `default` | 구독 티어에 따라 자동 선택 |
| `best` / `opus` | Claude Opus 4.6 |
| `sonnet` | Claude Sonnet 4.6 |
| `haiku` | Claude Haiku |
| `opusplan` | Plan=Opus, Execute=Sonnet (하이브리드) |

---

## 6. Remotion 프로젝트에 Agent Skills 설치

```bash
# Remotion 프로젝트 디렉토리에서
npx skills add remotion-dev/skills
```

이 스킬이 설치되면 Claude Code(또는 다른 AI 에이전트)가:
- Remotion의 `spring()`, `interpolate()` API를 정확하게 사용
- 올바른 컴포지션 구조 (Composition, Sequence) 작성
- 오디오/비디오 동기화 베스트 프랙티스 적용

스킬 파일은 GitHub에서도 확인 가능:
https://github.com/remotion-dev/remotion/tree/main/packages/skills

---

## 참고 자료

- Claude Code 공식 문서: https://docs.anthropic.com/en/docs/claude-code/overview
- Claude Code 모델 설정: https://docs.anthropic.com/en/docs/claude-code/model-config
- OpenRouter: https://openrouter.ai/
- 참고 영상: https://www.youtube.com/watch?v=0HtSBV-77vU
