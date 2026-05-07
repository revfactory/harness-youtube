---
name: thumbnail-production
description: "YouTube 썸네일을 독립적으로 제작하는 전문 파이프라인. 경쟁 분석→컨셉 설계→이미지 생성(OpenAI gpt-image-2 또는 Gemini)→품질 리뷰를 에이전트 팀이 수행한다. '썸네일 만들어줘', '썸네일 제작', '썸네일 디자인', 'thumbnail design', '영상 썸네일', '커버 이미지 만들어줘', '썸네일 다시 만들어', '썸네일 수정', '썸네일 재실행', '썸네일 보완' 등 썸네일 제작·재실행·수정 요청에 이 스킬을 사용한다. 영상 대본/SRT/스크립트가 있으면 그 내용을 입력으로 활용 가능하고, 주제만으로도 실행 가능하다. 단, youtube-production 풀 파이프라인 내에서 썸네일을 생성하는 경우는 이 스킬이 아닌 youtube-production을 사용한다."
---

# Thumbnail Production — 썸네일 전문 제작 파이프라인

주제/스크립트만으로 고품질 YouTube 썸네일을 제작한다. 리서치→디자인→생성→리뷰를 에이전트 팀이 협업하여 수행한다.

## 실행 모드: 에이전트 팀

3명의 전문가가 파이프라인으로 협업한다.

## 이미지 생성 엔진 선택

이 파이프라인은 두 가지 엔진을 지원한다. 사용자 요청에 따라 디자이너 에이전트가 선택한다:

| 엔진 | 호출 방법 | 강점 |
|------|---------|------|
| **OpenAI gpt-image-2** (기본) | 글로벌 스킬 `gpt-image2` 의 `scripts/generate_image.py` | 사실적 사진, 텍스트 렌더링 정확도, 2K+ 해상도 |
| **Google Gemini** (대안) | 글로벌 스킬 `gemini-3-pro-imagegen` | 4K 인포그래픽, 만화/스토리보드, 투명 배경 |

사용자가 "gpt-image", "openai 이미지", "ChatGPT 이미지" 등을 언급하면 gpt-image-2를 사용한다. "Gemini", "Nano Banana"를 언급하면 Gemini를 사용한다. 미언급 시 기본값은 **gpt-image-2**.

## 에이전트 구성

| 팀원 | 에이전트 정의 | 역할 | 산출물 |
|------|-------------|------|--------|
| researcher | `.claude/agents/thumb-researcher.md` | 경쟁 분석, 트렌드 도출 | `_workspace/01_thumb_research.md` |
| designer | `.claude/agents/thumb-designer.md` | 컨셉 설계 + 이미지 생성 | `_workspace/02_thumb_design.md` + 이미지 |
| reviewer | `.claude/agents/thumb-reviewer.md` | CTR 평가, 정합성 검증 | `_workspace/03_thumb_review.md` |

## 워크플로우

### Phase 0: 컨텍스트 확인

워크플로우 시작 시 기존 산출물 존재 여부를 확인하여 실행 모드를 결정한다:
- `_workspace/` 미존재 → **초기 실행** (Phase 1부터)
- `_workspace/02_thumb_design.md` 존재 + 사용자가 "다시", "수정", "재생성" 요청 → **부분 재실행** (designer만 재호출, researcher 산출물 재사용)
- `_workspace/` 존재 + 사용자가 새 입력(다른 SRT, 다른 주제) 제공 → **새 실행** (기존 `_workspace/`를 `_workspace_prev_<timestamp>/`로 이동)

### Phase 1: 준비 (오케스트레이터 직접 수행)

1. 사용자 입력에서 추출한다:
   - **주제/키워드**: 영상이 다룰 주제
   - **소스 자료** (선택): SRT 자막, 대본, 영상 설명 — 있으면 핵심 메시지·등장 인물·핵심 발언을 추출
   - **영상 제목** (선택): 이미 정해진 제목이 있으면 텍스트-제목 보완 관계에 활용
   - **채널 톤** (선택): 진지한/유머러스/교육적 등
   - **스타일 선호** (선택): 포토리얼/일러스트/그래픽/3D 등
   - **이미지 엔진** (선택): gpt-image-2(기본) | Gemini
   - **참고 이미지** (선택): 사용자가 제공한 레퍼런스
2. SRT가 입력으로 제공된 경우, 분석 결과를 다음 항목으로 정리한다:
   - 영상 1줄 요약, 핵심 메시지 3개, 가장 강한 발언(인용구) 3~5개, 등장 인물·역할, 시각화하기 좋은 장면
3. 프로젝트 루트에 `_workspace/`, `_workspace/thumbnails/` 디렉토리를 생성한다
4. 정리된 입력을 `_workspace/00_thumb_input.md`에 저장한다 (이미지 엔진 선택을 명시)

### Phase 2: 팀 구성 및 실행

팀을 구성하고 작업을 할당한다:

```
TeamCreate(
  team_name: "thumbnail-team",
  members: [
    { name: "researcher", agent_type: "thumb-researcher", ... },
    { name: "designer",   agent_type: "thumb-designer",   ... },
    { name: "reviewer",   agent_type: "thumb-reviewer",   ... }
  ]
)
```
모든 Agent 호출에는 `model: "opus"`를 명시한다.

작업 등록:

```
TaskCreate(tasks: [
  { title: "경쟁 썸네일 리서치", assignee: "researcher" },
  { title: "썸네일 컨셉 설계", assignee: "designer", depends_on: ["경쟁 썸네일 리서치"] },
  { title: "이미지 생성 (gpt-image-2 / Gemini)", assignee: "designer", depends_on: ["썸네일 컨셉 설계"] },
  { title: "썸네일 품질 리뷰", assignee: "reviewer", depends_on: ["이미지 생성"] },
  { title: "수정 반영 (필요시)", assignee: "designer", depends_on: ["썸네일 품질 리뷰"] }
])
```

**팀원 간 소통 흐름:**
- researcher 완료 → designer에게 추천 방향 3가지 + 피해야 할 요소 전달, reviewer에게 경쟁 분석 데이터 공유
- designer 완료 → reviewer에게 컨셉 시트 + 이미지 준비 완료 알림 (생성 명령 전문 포함)
- reviewer 🔴 발견 → designer에게 수정 요청 (최대 2회)
- reviewer 완료 → 리더에게 최종 추천 컨셉 알림

### Phase 3: 통합 및 최종 산출물

리뷰 완료 후 최종 결과를 정리한다:

1. `_workspace/` 내 모든 파일을 확인한다
2. 리뷰 보고서의 🔴 필수 수정이 모두 반영되었는지 확인한다
3. `_workspace/thumbnails/` 내 PNG 파일들의 실제 존재 여부와 파일 크기를 확인한다
4. 사용자에게 결과를 요약 보고한다:
   - 리서치 보고서 — `01_thumb_research.md`
   - 디자인 시트 — `02_thumb_design.md`
   - 생성된 이미지 — `_workspace/thumbnails/` 내 파일들의 절대 경로
   - 리뷰 보고서 — `03_thumb_review.md`
   - **최종 추천 컨셉과 근거**
   - **사용한 이미지 엔진과 추정 비용**

## 데이터 흐름

```
[입력(주제·SRT·제목)] → [researcher] → 리서치 보고서
                              │
                              ├─ SendMessage → [designer]
                              │       │
                              │       └→ gpt-image-2 호출 → 이미지 파일
                              │
                              ├─ SendMessage → [reviewer] ← 컨셉 시트 + 이미지
                              │                    │
                              │               🔴 발견 시
                              │                    │
                              │               SendMessage → [designer] → 수정·재생성
                              │                    │
                              │                    ↓
                              │              리뷰 보고서
                              │                    │
                              └────────────── [리더: 통합] → 최종 산출물
```

## 에러 핸들링

| 에러 유형 | 전략 |
|----------|------|
| 웹 검색 실패 | researcher가 일반 지식 기반으로 작업, 보고서에 "데이터 제한" 명시 |
| `OPENAI_API_KEY` 미설정 | designer가 텍스트 컨셉 + 프롬프트만으로 진행, 사용자에게 키 설정 안내 |
| gpt-image-2 verification required | OpenAI 콘솔에서 Org Verification 필요 안내, 텍스트 컨셉만 진행 |
| 콘텐츠 정책 위반 | 인물 직접 지칭/저작권 요소를 일반 묘사로 변환 후 1회 재시도 |
| 에이전트 실패 | 1회 재시도 → 실패 시 해당 산출물 없이 진행, 리뷰 보고서에 누락 명시 |
| 리뷰에서 🔴 발견 | designer에게 수정 요청 → 재작업 → 재검증 (최대 2회) |
| researcher 실패 | designer가 사용자 입력에서 직접 컨셉을 설계 (리서치 없이 진행) |
| SRT 파일 인코딩 깨짐 | `iconv -f utf-8 -t utf-8//IGNORE` 또는 `python -c "open(...,encoding='utf-8',errors='ignore')"`로 우회 |

## 테스트 시나리오

### 정상 흐름
**프롬프트**: "AI 프롬프트 엔지니어링 입문 영상 썸네일 만들어줘"
**기대 결과**: 리서치 보고서 + 컨셉 3개 + gpt-image-2로 생성된 PNG 3장 + 리뷰 보고서

### SRT 기반
**프롬프트**: "/path/to/script.srt 내용 기반으로 썸네일 만들어줘. 이미지는 gpt-image-2로."
**기대 결과**:
- `00_thumb_input.md`에 SRT 핵심 인용구·메시지 정리
- 영상의 가장 충격적/대표 발언이 텍스트 오버레이 후보로 활용됨
- gpt-image-2로 생성된 PNG 3장이 `_workspace/thumbnails/`에 저장

### 부분 재실행
**프롬프트**: "컨셉 A만 다시 만들어줘. 색상을 더 강렬하게."
**기대 결과**:
- 기존 `_workspace/01_thumb_research.md` 재사용
- designer가 컨셉 A의 색상 팔레트만 수정 후 gpt-image-2로 재생성
- 디자인 시트 하단에 "수정 이력" 섹션 추가

### 에러 흐름
**프롬프트**: "OPENAI_API_KEY 없이 썸네일 만들어줘"
**기대 결과**:
- designer가 키 미설정을 감지하고 텍스트 컨셉 + 프롬프트만 산출
- 사용자에게 `export OPENAI_API_KEY=...` 안내
- 보고서에 "이미지 생성 미완료, 프롬프트 보존" 명시
