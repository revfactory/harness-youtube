# YouTube Production Harness

YouTube 영상 콘텐츠의 기획→대본→썸네일→SEO를 에이전트 팀이 협업하여 생성하는 하네스.

## 구조

```
.claude/
├── agents/
│   ├── content-strategist.md  — 콘텐츠 전략 (주제분석, 경쟁벤치마킹, 컨셉설계)
│   ├── scriptwriter.md        — 대본 작성 (훅, 세그먼트, CTA, 시각큐)
│   ├── thumbnail-designer.md  — 썸네일 설계 + Gemini 이미지 생성 (풀 파이프라인용)
│   ├── thumb-researcher.md    — 썸네일 경쟁 분석, 트렌드 도출 (독립 썸네일용)
│   ├── thumb-designer.md      — 썸네일 컨셉 설계 + gpt-image-2 이미지 생성 (독립 썸네일용)
│   ├── thumb-reviewer.md      — 썸네일 품질 검증, CTR 평가 (독립 썸네일용)
│   ├── seo-optimizer.md       — SEO 패키지 (제목/설명/태그/챕터/자막)
│   └── production-reviewer.md — 교차 검증 (전략↔대본↔썸네일↔SEO 정합성)
├── skills/
│   ├── youtube-production/
│   │   └── skill.md           — 풀 프로덕션 오케스트레이터
│   └── thumbnail-production/
│       └── skill.md           — 썸네일 전문 제작 오케스트레이터
└── CLAUDE.md                  — 이 파일
```

## 스킬

### 1. youtube-production (풀 파이프라인)
`/youtube-production` 또는 "유튜브 영상 기획해줘" — 기획→대본→썸네일→SEO 전체 제작

### 2. thumbnail-production (썸네일 전문)
`/thumbnail-production` 또는 "썸네일 만들어줘" — 리서치→디자인→생성→리뷰 독립 실행

## 산출물

### 풀 프로덕션 (`_workspace/`)
- `00_input.md` — 사용자 입력 정리
- `01_strategist_brief.md` — 전략 브리프
- `02_scriptwriter_script.md` — 영상 대본
- `03_thumbnail_concept.md` — 썸네일 컨셉
- `04_seo_package.md` — SEO 패키지
- `05_review_report.md` — 리뷰 보고서
- `subtitle.srt` — 자막 파일

### 썸네일 전문 (`_workspace/`)
- `00_thumb_input.md` — 사용자 입력 정리 (SRT 등 소스 자료 핵심 추출 포함)
- `01_thumb_research.md` — 경쟁 분석 보고서
- `02_thumb_design.md` — 컨셉 디자인 시트 (gpt-image-2 프롬프트 + 생성 명령 포함)
- `03_thumb_review.md` — 품질 리뷰 보고서
- `thumbnails/` — 생성된 이미지 파일 (PNG)

## 이미지 생성 엔진

| 스킬 | 기본 엔진 | 대안 |
|------|----------|------|
| `youtube-production` | Gemini (`gemini-3-pro-imagegen`) | — |
| `thumbnail-production` | **OpenAI gpt-image-2** (`gpt-image2`) | Gemini |

`thumbnail-production`은 사용자가 "Gemini" / "Nano Banana" 명시 시 Gemini로 분기. 미명시 또는 "gpt-image", "openai" 명시 시 gpt-image-2 사용.

## 변경 이력

| 날짜 | 변경 내용 | 대상 | 사유 |
|------|----------|------|------|
| 2026-03-22 | 초기 구성 | 전체 | - |
| 2026-03-23 | thumb-* 에이전트와 thumbnail-production 분리 | agents/, skills/ | 썸네일 단독 워크플로우 분리 |
| 2026-05-04 | 썸네일 이미지 엔진을 gpt-image-2로 전환 | thumb-designer.md, thumb-reviewer.md, skills/thumbnail-production/skill.md | 사용자 요청: 텍스트 렌더링/사실적 사진 품질을 위해 OpenAI gpt-image-2 채택 |
