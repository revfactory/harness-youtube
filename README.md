# harness-youtube

> YouTube 영상 콘텐츠의 **기획 → 대본 → 썸네일 → SEO** 를 에이전트 팀이 협업해서 한 번에 생성하는 **Claude Code 하네스**.

8개의 전문 에이전트와 2개의 오케스트레이터 스킬로 구성되어 있으며, 주제 한 줄만 던져도 발행 가능한 수준의 풀 패키지(전략 브리프 · 타임코드 대본 · 썸네일 이미지 · SEO 메타데이터 · SRT 자막)를 산출한다.

---

## 사용 예시

```text
> 유튜브 영상 기획해줘. 주제는 "AI 프롬프트 엔지니어링 초보자 가이드", 10분 분량.
```

```text
> 이 SRT 기반으로 썸네일만 만들어줘.
> /path/to/script.srt
```

```text
> 이 대본으로 SEO 패키지만 뽑아줘. (대본 파일 첨부)
```

---

## 무엇을 만들어주나

### 풀 프로덕션 (`youtube-production`)

| # | 산출물 | 파일 |
|---|--------|------|
| 1 | 입력 정리 | `_workspace/00_input.md` |
| 2 | 콘텐츠 전략 브리프 (경쟁 분석, 키워드 맵, 제목 후보) | `_workspace/01_strategist_brief.md` |
| 3 | 영상 대본 (훅·세그먼트·CTA·시각 큐) | `_workspace/02_scriptwriter_script.md` |
| 4 | 썸네일 컨셉 + 생성된 이미지 | `_workspace/03_thumbnail_concept.md`, `_workspace/thumbnails/` |
| 5 | SEO 패키지 (제목·설명·태그·챕터) | `_workspace/04_seo_package.md` |
| 6 | 자막 | `_workspace/subtitle.srt` |
| 7 | 교차 검증 리뷰 보고서 | `_workspace/05_review_report.md` |

### 썸네일 전문 (`thumbnail-production`)

| # | 산출물 | 파일 |
|---|--------|------|
| 1 | 입력 정리 (SRT 핵심 추출 포함) | `_workspace/00_thumb_input.md` |
| 2 | 경쟁 썸네일 리서치 | `_workspace/01_thumb_research.md` |
| 3 | 컨셉 디자인 시트 (이미지 프롬프트 포함) | `_workspace/02_thumb_design.md` |
| 4 | 생성된 PNG | `_workspace/thumbnails/` |
| 5 | CTR / 가독성 / 정합성 리뷰 | `_workspace/03_thumb_review.md` |

---

## 에이전트 팀

| 에이전트 | 역할 | 사용 스킬 |
|---------|------|---------|
| `content-strategist` | 주제 분석 · 경쟁 벤치마킹 · 컨셉 설계 | 웹 리서치 |
| `scriptwriter` | 훅·세그먼트·전환·클로징 타임코드 대본 | — |
| `thumbnail-designer` | 풀 파이프라인용 썸네일 설계 + Gemini 이미지 생성 | `gemini-3-pro-imagegen` |
| `thumb-researcher` | 썸네일 경쟁 분석, 트렌드 도출 | 웹 리서치 |
| `thumb-designer` | 독립 썸네일 컨셉 설계 + gpt-image-2 이미지 생성 | `gpt-image2` / `gemini-3-pro-imagegen` |
| `thumb-reviewer` | CTR · 모바일 가독성 · 브랜드 정합성 검증 | — |
| `seo-optimizer` | 제목/설명/태그/챕터/SRT 패키지 | — |
| `production-reviewer` | 전략↔대본↔썸네일↔SEO 교차 검증 | — |

---

## 두 개의 진입점

### 1. `youtube-production` — 풀 파이프라인
> "유튜브 영상 기획해줘", "영상 대본 써줘", "영상 SEO 최적화"

5명 전원이 협업한다. 사용자 요청에 따라 자동으로 모드가 좁혀진다:

| 요청 패턴 | 모드 | 투입 에이전트 |
|---------|------|-------------|
| "유튜브 영상 기획해줘" | 풀 파이프라인 | 5명 전원 |
| "대본만 써줘" | 대본 모드 | strategist + writer + reviewer |
| "이 대본으로 SEO 최적화" | SEO 모드 | seo + reviewer |
| "썸네일만" | 썸네일 모드 | designer + reviewer |
| "이 대본 검토해줘" | 리뷰 모드 | reviewer 단독 |

### 2. `thumbnail-production` — 썸네일 전문
> "썸네일 만들어줘", "썸네일 다시", "썸네일 수정"

3명(researcher → designer → reviewer)이 파이프라인으로 협업. 주제만 줘도 되고 SRT 자막을 던져도 된다. SRT가 있으면 핵심 인용구를 텍스트 오버레이 후보로 활용한다.

**이미지 엔진**: 기본 **OpenAI gpt-image-2** (사실적 사진·텍스트 렌더링 정확도). 사용자가 "Gemini" / "Nano Banana" 명시 시 Gemini로 분기.

---

## 워크플로우 (풀 프로덕션 기준)

```
[입력]
   │
   ▼
strategist ──── 전략 브리프
   │
   ├──────────────┬──────────────┐
   ▼              ▼              ▼
writer        designer         seo
   │              │              │
   └──────────────┴──────┬───────┘
                         ▼
                    reviewer
                  (🔴 발견 시 재작업, 최대 2회)
                         │
                         ▼
                   최종 산출물
```

- `strategist` 완료 → writer / designer / seo 가 **병렬 시작**
- `seo` 는 writer 완료 후 시작 (대본 의존)
- `reviewer` 가 4개 산출물의 정합성 매트릭스를 채운다
- 🔴 필수 수정 발견 시 해당 에이전트에 수정 요청 → 최대 2회 재검증

---

## 디렉토리 구조

```
.claude/
├── CLAUDE.md                  — 하네스 변경 이력 + 정책
├── agents/
│   ├── content-strategist.md
│   ├── scriptwriter.md
│   ├── thumbnail-designer.md  (풀 파이프라인용 / Gemini)
│   ├── thumb-researcher.md
│   ├── thumb-designer.md      (독립 / gpt-image-2 기본)
│   ├── thumb-reviewer.md
│   ├── seo-optimizer.md
│   └── production-reviewer.md
└── skills/
    ├── youtube-production/skill.md
    └── thumbnail-production/skill.md
```

---

## 사전 요구사항

| 항목 | 설명 |
|------|------|
| **Claude Code** | [공식 설치 가이드](https://docs.anthropic.com/claude/docs/claude-code) — 이 저장소를 디렉토리로 열고 사용 |
| **`gpt-image2` 스킬** (선택) | 썸네일 기본 엔진. `OPENAI_API_KEY` 필요 + OpenAI Org Verification 권장 |
| **`gemini-3-pro-imagegen` 스킬** (선택) | 풀 파이프라인 썸네일 / 인포그래픽 / 4K 출력 |
| 두 스킬 모두 미설치 시 | 텍스트 컨셉 + 이미지 프롬프트만 산출되며, 사용자가 직접 다른 도구로 생성 가능 |

---

## 사용법

이 저장소를 그대로 클론하여 작업 디렉토리로 사용한다:

```bash
git clone https://github.com/revfactory/harness-youtube.git
cd harness-youtube
claude
```

Claude Code 진입 후:

```text
> 유튜브 영상 기획해줘. 주제는 "...", 길이는 ...분.
```

또는 썸네일만:

```text
> 썸네일 만들어줘. 주제 "...", 톤은 ...
```

산출물은 모두 `_workspace/` 에 떨어진다 (gitignore 처리됨).

---

## 동작 원리 (요약)

- **에이전트(`agents/*.md`)** — 역할 · 도구 · 출력 포맷이 정의된 서브에이전트. `Agent` 툴로 호출되며 각자 독립된 컨텍스트에서 작업한다.
- **스킬(`skills/*/skill.md`)** — 오케스트레이터. 사용자 요청을 받아 모드를 정하고, 팀을 구성하고, 의존 관계대로 에이전트를 호출하고, 교차 검증을 돌리고, 최종 산출물을 정리한다.
- **`_workspace/`** — 에이전트들이 공유하는 파일 시스템 기반 작업 공간. 모든 단계의 산출물이 번호가 매겨진 파일로 누적된다.
- **SendMessage** — 에이전트 간 핵심 정보(앵글·훅 메시지·키워드 맵 등)를 실시간으로 전달.
- **TaskCreate / TaskUpdate** — 의존 관계와 진행 상황을 추적.

---

## 라이선스

MIT
