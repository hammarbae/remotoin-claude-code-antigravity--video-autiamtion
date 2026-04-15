# 🧠 Ollama Gemma 4 (e2b / e4b) 모델 분석 및 활용

> 분석일: 2026-04-15 | 출처: https://ollama.com/library/gemma4

---

## 1. Gemma 4 모델 패밀리

Google DeepMind가 개발한 오픈 모델 패밀리. Ollama에서 3.1M+ 다운로드.

### 모델 변형

| 모델 | 크기 | 컨텍스트 | 입력 | 특성 | VRAM 필요 |
|------|------|---------|------|------|----------|
| **gemma4:e2b** | 7.2GB | 128K | Text, Image | 엣지 디바이스용 (Effective 2B) | ~8GB |
| **gemma4:e4b** ⭐ | 9.6GB | 128K | Text, Image | 엣지 디바이스용 (Effective 4B) | ~12GB |
| gemma4:26b | 18GB | 256K | Text, Image | MoE (4B 활성 파라미터) | ~24GB |
| gemma4:31b | 20GB | 256K | Text, Image | Dense, 최고 성능 | ~24GB+ |
| gemma4:31b-cloud | - | 256K | Text, Image | Ollama Cloud 전용 | 클라우드 |

### "E"의 의미

- **E2B** = Effective 2 Billion (효과 파라미터 2B)
- **E4B** = Effective 4 Billion (효과 파라미터 4B)
- "Effective"는 MoE 아키텍처에서 실제 활성화되는 파라미터 수를 의미
- 엣지 디바이스(노트북, 모바일) 배포를 위해 최적화됨

---

## 2. Gemma 4의 핵심 강점

### 우리에게 유리한 점

1. **네이티브 Function Calling** — 에이전트 워크플로우에서 도구 호출 가능
2. **추론(Thinking) 모드** — `<|think|>` 토큰으로 깊은 사고 활성화
3. **향상된 코딩 능력** — React/TypeScript 코드 생성 가능
4. **멀티모달 입력** — 이미지를 이해하고 분석 가능 (가변 해상도 지원)
5. **System Prompt 네이티브 지원** — 구조적 대화 가능
6. **128K 컨텍스트 윈도우** — 긴 코드베이스도 한번에 처리

### Ollama Applications (에이전트 프레임워크)

```bash
# Claude Code와 유사한 에이전트를 Gemma 4로 실행
ollama launch claude --model gemma4
ollama launch codex --model gemma4
ollama launch opencode --model gemma4
ollama launch openclaw --model gemma4
```

---

## 3. Gemma 4로 할 수 없는 것

> ⚠️ 중요: Gemma 4는 **텍스트/이미지 → 텍스트만** 출력합니다.

| 기능 | 가능 여부 | 대안 |
|------|----------|------|
| 코드 생성 | ✅ 가능 | - |
| 이미지 이해/분석 | ✅ 가능 | - |
| 이미지 생성 | ❌ 불가 | Gemini API, Stable Diffusion |
| TTS 음성 합성 | ❌ 불가 | Gemini TTS, Coqui, Piper |
| 영상 렌더링 | ❌ 불가 | Remotion, FFmpeg |

→ Gemma 4는 **"오케스트레이터/코드 생성 에이전트"** 역할에 집중해야 합니다.

---

## 4. 설치 및 실행

### Ollama 설치

1. https://ollama.com/download 에서 Windows용 다운로드
2. 설치 후 자동으로 백그라운드 서비스 실행

### 모델 다운로드

```bash
# 추천: e4b (9.6GB)
ollama pull gemma4:e4b

# 가벼운 버전: e2b (7.2GB)
ollama pull gemma4:e2b

# 최고 성능 (VRAM 24GB 이상)
ollama pull gemma4:31b
```

### 직접 대화 테스트

```bash
ollama run gemma4:e4b
```

### API 호출 (프로그래밍)

Ollama는 자동으로 `http://localhost:11434`에 API 서버를 노출합니다:

```bash
# REST API
curl http://localhost:11434/api/chat \
  -d '{
    "model": "gemma4:e4b",
    "messages": [{"role": "user", "content": "Hello!"}]
  }'
```

```python
# Python
from ollama import chat
response = chat(
    model='gemma4:e4b',
    messages=[{'role': 'user', 'content': 'Hello!'}],
)
print(response.message.content)
```

```javascript
// JavaScript
import ollama from 'ollama'
const response = await ollama.chat({
    model: 'gemma4:e4b',
    messages: [{role: 'user', content: 'Hello!'}],
})
console.log(response.message.content)
```

---

## 5. 최적 설정 (Best Practices)

### 샘플링 파라미터 (공식 권장)

```
temperature=1.0
top_p=0.95
top_k=64
```

### Thinking 모드 설정

```
# 시스템 프롬프트에 <|think|> 토큰 포함하면 활성화
system: "<|think|> You are a helpful coding assistant."

# Thinking이 활성화되면 출력 구조:
<|channel>thought
[내부 추론 과정]
<channel|>
[최종 답변]
```

### 멀티모달 입력 순서

이미지/오디오를 텍스트 **앞에** 배치해야 최적 성능:
```
[이미지] + "이 이미지를 분석해줘"  ← 올바른 순서
"이 이미지를 분석해줘" + [이미지]  ← 비최적
```

### 이미지 토큰 예산

지원 토큰 예산: 70, 140, 280, 560, 1120
- **낮은 예산** (70~140): 분류, 캡셔닝, 빠른 추론
- **높은 예산** (560~1120): OCR, 문서 파싱, 작은 텍스트 읽기

---

## 6. 모델별 역할 배정 추천

| 역할 | 추천 모델 | 이유 |
|------|----------|------|
| **Remotion 코드 생성** | `gemma4:e4b` 또는 `gemma4:31b` | 코딩은 큰 모델이 유리 |
| **프롬프트 개선/번역** | `gemma4:e2b` | 경량, 빠른 응답 |
| **스토리/대본 구조화** | `gemma4:e4b` | 128K 컨텍스트 활용 |
| **코드 리뷰/디버깅** | `gemma4:31b` | 추론 깊이 필요 |

### 하이브리드 전략 (비용 최적화)

```
복잡한 작업 (새 애니메이션 작성): Claude Sonnet via OpenRouter
단순한 수정 (색상 변경, 타이밍 조정): Gemma 4 e4b via Ollama 로컬
```

---

## 참고 자료

- Ollama Gemma 4: https://ollama.com/library/gemma4
- Gemma 4 tags: https://ollama.com/library/gemma4/tags
- Ollama Python: https://github.com/ollama/ollama-python
- Ollama JavaScript: https://github.com/ollama/ollama-js
