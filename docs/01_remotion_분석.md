# 🔍 Remotion 프레임워크 완전 분석

> 분석일: 2026-04-15 | 작성: Antigravity AI Agent

---

## 1. Remotion이란?

**Remotion = React로 영상을 코드로 만드는 오픈소스 프레임워크**

- GitHub ⭐ 42,000+
- 월 140만+ npm 다운로드
- Remotion AG (스위스) 운영
- 오픈소스이나 상업 라이선스 별도

### 한 줄 정의

> 타임라인과 키프레임 대신 **React 컴포넌트와 JavaScript 코드**로 영상의 모든 프레임을 정의하고, CLI로 MP4를 렌더링하는 프레임워크

---

## 2. 핵심 개념

### 비디오 = 코드

일반 영상 편집기에서 타임라인에 클립을 배치하는 것과 달리, Remotion에서는:

```tsx
import { useCurrentFrame, interpolate } from 'remotion';

export const MyAnimation = () => {
  const frame = useCurrentFrame();
  const opacity = interpolate(frame, [0, 30], [0, 1]);
  
  return (
    <div style={{ opacity, fontSize: 80, textAlign: 'center' }}>
      Hello World
    </div>
  );
};
```

- 매 프레임마다 React 컴포넌트가 렌더링됨
- `useCurrentFrame()` 훅으로 현재 프레임 번호를 가져옴
- JavaScript 수학 함수로 애니메이션 계산
- CSS, SVG, Canvas, Three.js 모두 사용 가능

### After Effects와의 비교

| After Effects에서 하는 일 | Remotion에서 하는 일 |
|--------------------------|---------------------|
| 키프레임으로 애니메이션 | `useCurrentFrame()` + 수학 함수 |
| 컴포지션 만들기 | React 컴포넌트 = 하나의 컴포지션 |
| 프리컴프 중첩 | 컴포넌트 중첩 (`<Sequence>`) |
| 표현식 (Expression) | JavaScript 코드 (훨씬 강력) |
| 에센셜 그래픽스 템플릿 | Props(JSON) 기반 파라미터화 |
| 렌더 큐 | CLI 명령 (`npx remotion render`) |
| RAM 프리뷰 | Remotion Studio (브라우저 기반) |

### 파라미터화 (Parameterized Video)

동일한 템플릿에 JSON 데이터를 바꿔 넣으면 수백 개 변형 영상을 자동 생산할 수 있음:

```json
{
  "title": "2026년 4월 매출 리포트",
  "data": [120, 340, 280, 450],
  "theme": "dark",
  "duration": 10
}
```

---

## 3. 기술 아키텍처

```
┌─────────────────────────────────────────────┐
│  Remotion 프레임워크                          │
│                                             │
│  ┌──────────┐  ┌──────────┐  ┌───────────┐  │
│  │ React    │  │ TailwindCSS│  │ Three.js  │  │
│  │ 컴포넌트  │  │ 스타일링    │  │ 3D 지원   │  │
│  └──────────┘  └──────────┘  └───────────┘  │
│                                             │
│  ┌──────────┐  ┌──────────┐  ┌───────────┐  │
│  │ Studio   │  │ Player   │  │ Lambda    │  │
│  │ (프리뷰)  │  │ (웹 임베드)│  │ (서버리스) │  │
│  └──────────┘  └──────────┘  └───────────┘  │
└─────────────────────────────────────────────┘
```

### 주요 컴포넌트

| 컴포넌트 | 역할 |
|----------|------|
| **Remotion Studio** | 브라우저 기반 실시간 프리뷰 (`npm run dev`) |
| **Remotion Player** | 웹 앱에 영상을 임베드 (React 컴포넌트) |
| **Remotion Lambda** | AWS Lambda에서 서버리스 렌더링 |
| **Remotion CLI** | 로컬에서 MP4/WebM 렌더링 |
| **Remotion Editor Starter** | 드래그앤드롭 에디터 UI 빌더 (유료) |

### 렌더링 방식

- **로컬 CLI**: `npx remotion render MyComp out.mp4`
- **서버사이드**: Node.js 서버에서 API 호출로 렌더
- **AWS Lambda**: 서버리스, 대량 배치 렌더에 적합
- **Cloud Run**: GCP 환경
- **클라이언트 사이드**: 브라우저에서 직접 렌더 (WebCodecs)

### 출력 포맷

MP4, WebM, GIF, PNG 시퀀스, WAV (오디오 추출)

---

## 4. 할 수 있는 것들

Remotion은 **유튜브 영상 자동 생성에 한정되지 않는** 범용 영상 도구입니다:

- ✅ 모션그래픽 / 타이틀 시퀀스
- ✅ 인포그래픽 / 데이터 시각화 영상
- ✅ 프로덕트 데모 영상
- ✅ SNS용 숏폼 / 리일스
- ✅ 실사 영상 위의 오버레이 (자막, 그래픽)
- ✅ Three.js 연동 3D 시각화
- ✅ 배치 렌더링 (수백 개 변형 영상 자동 생산)
- ✅ 대화형 비디오 (Remotion Player로 웹 임베드)
- ✅ 투명 배경 영상 (알파 채널 출력)
- ✅ 자막 / 캡션 자동 생성

---

## 5. AI 통합 생태계

Remotion은 AI 에이전트와의 통합을 공식 지원합니다:

| 통합 방식 | 설명 | 상태 |
|-----------|------|------|
| **Claude Code** | CLI 에이전트가 직접 코드 작성 | 공식 지원, 가장 강력 |
| **Bolt.new** | 웹 기반 AI 에디터에서 프로젝트 생성 | 공식 지원 |
| **MCP Server** | IDE(Cursor, VSCode)의 AI Chat에 Remotion 지식 주입 | 공식 지원 |
| **System Prompt** | 모든 LLM에 주입 가능한 전용 시스템 프롬프트 | 공식 제공 |
| **Agent Skills** | Claude Code, Codex 등에 설치하는 스킬 파일 | 공식 제공 |
| **Code Generation API** | LLM 호출로 Remotion 코드를 서버사이드 생성 | 공식 지원 |
| **JIT Compilation** | 생성된 코드를 런타임에 즉시 컴파일 | 공식 지원 |

### Agent Skills란?

Remotion이 제공하는 스킬 파일로, AI 에이전트에게 Remotion API의 베스트 프랙티스를 주입합니다:

```bash
npx skills add remotion-dev/skills
```

이 스킬을 설치하면 AI가 Remotion의 애니메이션 API (`spring()`, `interpolate()`, `Sequence` 등)를 정확하게 사용하는 코드를 생성합니다.

### AI-Ready 문서

Remotion 문서는 AI 에이전트에 최적화되어 있습니다:
- 모든 문서 URL에 `.md` 확장자를 붙이면 마크다운 반환 (예: `remotion.dev/docs/player.md`)
- `Accept: text/markdown` 헤더로 요청하면 마크다운 제공
- 복사 버튼으로 원시 마크다운 복사 가능

---

## 6. 라이선스 및 가격

| 구분 | 내용 |
|------|------|
| **오픈소스** | 비상업적 용도 무료 |
| **상업 라이선스** | 유료 (remotion.pro 참조) |
| **Remotion Lambda** | AWS 비용 별도 |
| **Editor Starter** | 유료 상품 |

---

## 참고 자료

- 공식 사이트: https://www.remotion.dev/
- GitHub: https://github.com/remotion-dev/remotion
- 문서: https://www.remotion.dev/docs/
- AI 통합: https://www.remotion.dev/docs/ai/
- 프롬프트 쇼케이스: https://remotion.dev/prompts
- 템플릿: https://www.remotion.dev/templates
