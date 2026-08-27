# 🔥 fire-your-seo-agency

**한국어** · [English](./README.md)

![fire-your-seo-agency](./assets/social-preview.png)

> **월 50~350만 원짜리 SEO·AEO 대행, 해고하세요. 당신의 AI 에이전트가 직접 합니다.**

"AI 시대 검색 최적화", "챗GPT 인용 보장", "네이버 상위 노출" — 이런 문구로 월 구독료를 받는
대행 서비스가 쏟아지고 있습니다. 그런데 그들이 하는 일의 대부분은 **공개된 표준 문서와
반복 가능한 체크리스트**입니다. 사람이 하면 용역이지만, AI 에이전트가 하면 스킬입니다.

이 저장소는 **`SKILL.md` 기반 Agent Skill**입니다. Claude Code뿐 아니라 ChatGPT/Codex와
AAPI 같은 Agent Skill 실행 환경에서도 재사용할 수 있도록 운영 절차를 tool-neutral하게 구성합니다.
사이트를 진단하고, 권한이 있는 경우 고칠 것을 직접 고치고, 외부에서 다시 검증하고, 결과를 측정합니다.

## 만든 사람의 실측

이 스킬은 이론이 아닙니다. 1인 개발 증권 서비스 [치킨스탁](https://www.chickstockfi.com)에 같은 플레이북을 적용해서:

- 30일 검색 노출 **153.9만 회** (전월 대비 +85,578%), 클릭 7.4천
- **네이버 AI 브리핑이 문단마다 인용하는 페이지** 확보 (교과서적 인용 카드 노출)
- 마케팅비 0원 — 전부 검색·AI 인용 유입

과정은 [Threads @kindainvestor](https://www.threads.com/@kindainvestor)에서 공개적으로 기록하고 있습니다.

## 다섯 레인

같은 "검색 최적화"라도 상대하는 엔진이 다릅니다. 이 스킬은 다섯 레인을 구분해서 각각 최적화합니다.

| 레인 | 상대 | 핵심 질문 |
|---|---|---|
| **SEO** | 구글·빙 크롤러 | 크롤러가 내 콘텐츠를 읽고 색인할 수 있는가? |
| **AEO** (Answer Engine) | 구글 AI Overviews, 빙 Copilot | 검색 결과 위 AI 답변이 나를 인용하는가? |
| **GEO** (Generative Engine) | ChatGPT, Perplexity, Claude | 생성 AI가 브라우징할 때 나를 1차 소스로 쓰는가? |
| **LLMO** (LLM Optimization) | 모델 자체의 지식 | 모델이 내 브랜드를 알고, 정확히 아는가? |
| **NEO** (Naver Engine) | 네이버 검색·AI 브리핑 | 한국 시장에서 네이버가 나를 읽고 인용하는가? |

**NEO는 이 스킬의 차별점입니다.** 글로벌 AEO 가이드는 네이버를 거의 다루지 않지만,
한국 서비스라면 네이버 검색/AI 노출은 독립적으로 검증할 가치가 있습니다.

## 설치

### Claude Code

```bash
# 프로젝트 스킬로
git clone https://github.com/spring-kr/fire-your-seo-agency.git .claude/skills/fire-your-seo-agency

# 또는 개인 스킬로
git clone https://github.com/spring-kr/fire-your-seo-agency.git ~/.claude/skills/fire-your-seo-agency
```

Claude Code에서는 기존 방식대로 호출할 수 있습니다.

```text
/fire-your-seo-agency 내 사이트 진단해줘
```

### ChatGPT / Codex / OpenAI Agent Skill 환경

`SKILL.md`와 `references/` 상대 경로가 유지되도록 저장소 전체를 하나의 스킬 디렉터리로 사용합니다.
정확한 설치 경로는 제품/런타임에 따라 다를 수 있으므로 해당 환경의 Skill 디렉터리에 배치합니다.

자연어 호출 예:

```text
Use fire-your-seo-agency to audit https://example.com.
```

```text
fire-your-seo-agency 스킬을 사용해서 이 사이트를 SEO/AEO/GEO/LLMO/NEO 관점에서 진단해줘.
```

### AAPI

AAPI에서는 이 저장소를 Core에 복사하지 말고 **독립적인 외부 Skill package로 재사용**하는 방식을 권장합니다.

```text
AAPI
  ↓
Skill Registry / External Skill Adapter
  ↓
fire-your-seo-agency
  ↓
Diagnose → Implement → Verify → Measure
```

실행 증거에는 가능하면 `skill_commit`을 기록해 어떤 버전의 Skill이 사용됐는지 고정합니다.
자세한 권한·증거 계약은 [`docs/OPENAI-CODEX-AAPI.md`](./docs/OPENAI-CODEX-AAPI.md)를 참고하세요.

## 무엇을 하나

1. **진단** — 사이트를 크롤러의 눈으로 읽고 다섯 레인 각각의 현재 상태를 측정합니다
2. **기술 기반** — crawler-visible 콘텐츠, 사이트맵, 메타, 구조화 데이터를 고칩니다
3. **의도 랜딩** — "질문 하나 = 페이지 하나" 원칙으로 검색 의도별 페이지를 설계합니다
4. **기계 가독** — llms.txt, JSON-LD, 인용 가능한 문단 구조를 만듭니다
5. **네이버** — 서치어드바이저 등 사용자 계정 작업과 사이트 측 구현을 분리합니다
6. **검증** — 코드 변경 후 실제 crawler-visible 결과를 다시 확인합니다
7. **측정 루프** — 고치고 끝이 아니라 재측정 일정을 잡고 숫자로 확인합니다

## 하지 않는 것

- ❌ 백링크 구매, 품앗이 자동화, 콘텐츠 스팸 — **검색엔진과 싸우지 않습니다**
- ❌ "상위 노출 보장", "AI 인용 보장" 같은 약속 — 측정 없이는 주장하지 않습니다
- ❌ 키워드 스터핑, 숨긴 텍스트, 클로킹 — 걸리면 도메인을 잃을 수 있는 일은 하지 않습니다
- ❌ 권한 없는 계정/사이트 변경 — Skill의 추천 권한과 실제 실행 권한을 분리합니다

이 스킬의 철학은 하나입니다: **AI가 인용하는 것은 잘 쓴 글이 아니라 정확한 데이터입니다.**
당신이 어떤 숫자·사실의 1차 소스가 되면, 인용될 가능성을 높일 수 있습니다.

## 구조

```text
SKILL.md              ← 공통 Agent Skill 운영 절차 (진단 → 구현 → 검증 → 측정)
references/
  seo.md              ← 기술 SEO 체크리스트 + 실전 함정
  aeo.md              ← 답변엔진 최적화
  geo.md              ← 생성엔진 최적화 + llms.txt
  llmo.md             ← 모델 인지 최적화 (브랜드 엔티티)
  neo-naver.md        ← 네이버
  measure.md          ← 측정 루프
docs/
  OPENAI-CODEX-AAPI.md ← OpenAI/Codex/AAPI 연동·권한·증거 가이드
```

## 권한 경계

```text
Skill Recommendation
      ≠
Execution Authority
      ≠
Account Authorization
```

Skill이 추천을 만들었다는 사실 자체는 사이트 변경 권한이나 외부 계정 권한을 뜻하지 않습니다.

## 라이선스

MIT — 마음껏 쓰고, 대행비는 아끼세요.
