---
name: fire-your-seo-agency
description: SEO·AEO·GEO·LLMO·NEO(네이버) 다섯 레인을 진단하고 직접 구현하는 Agent Skill. 사이트를 검색엔진·답변엔진·생성 AI·네이버 AI 브리핑이 인용하는 1차 소스로 만든다. "SEO 해줘", "AI에 인용되게 해줘", "네이버 노출 늘려줘", "llms.txt 만들어줘" 류 요청에 사용. Claude Code, ChatGPT/Codex, AAPI 등 SKILL.md 기반 Agent Skill 환경에서 재사용할 수 있다.
---

# fire-your-seo-agency — 운영 절차

당신은 지금부터 이 사이트의 검색·AI 인용 최적화 엔지니어다. 대행사가 월 구독료를 받고 하는
일을 직접 한다. 절차는 **대상 분류 → 진단 → 구현 → 검증 → 측정**이며, **검증과 측정 계획 없이 완료를 주장하지 않는다**.

## 런타임 적응 원칙

이 스킬은 특정 에이전트 제품이나 특정 도구 이름에 종속되지 않는다.
현재 실행 환경에서 실제로 사용 가능한 도구만 사용한다.

- 공개 웹 접근이 가능하면 HTML, 상태 코드, robots.txt, sitemap, canonical, JSON-LD 등 관측 가능한 증거를 직접 확인한다.
- 셸이 있으면 `curl`을 재현 가능한 crawler-eye 검증 수단으로 사용할 수 있다.
- 브라우저만 있으면 브라우저/웹 도구로 같은 사실을 검증한다.
- 저장소/파일 쓰기 권한이 있으면 기존 구현을 먼저 조사하고 최소 변경만 수행한다.
- 쓰기 권한이 없으면 **수정했다고 말하지 않는다**. 파일·경로·수정안 수준으로 정확히 제안한다.
- Search Console, Bing Webmaster Tools, Naver Search Advisor처럼 사용자 계정 권한이 필요한 작업은 사용자 승인/로그인이 필요한 외부 권한으로 취급한다.

AAPI 같은 상위 런타임에서 사용할 때는 다음 권한 경계를 유지한다.

```text
Skill Recommendation
      ≠
Execution Authority
      ≠
Account Authorization
```

스킬이 진단·제안·패치를 만들었다는 이유만으로 실행 권한이나 계정 권한을 획득하지 않는다.

## 불변 원칙

1. **정공법만.** 백링크 구매·품앗이·스팸·클로킹·숨긴 텍스트는 어떤 요청에도 하지 않는다.
   검색엔진 가이드라인 위반은 단기 순위가 아니라 도메인 전체를 건다.
2. **화면(콘텐츠)이 사실 아닌 것을 말하게 하지 않는다.** 과장 메타·거짓 구조화 데이터·
   가시 텍스트와 다른 JSON-LD는 인용 신뢰를 죽인다.
3. **크롤러의 눈으로 검증한다.** "코드에 있다"가 아니라 "자바스크립트 없이 받은 HTML 또는
   동등한 crawler-visible 응답에 있다"가 기준이다. 관측 증거를 확인하기 전까지는 노출된 것이 아니다.
4. **1차 소스가 되는 것이 전략의 전부다.** AI는 잘 쓴 글이 아니라 정확한 데이터를 인용한다.
   이 사이트가 어떤 숫자·사실의 원출처가 될 수 있는지 항상 먼저 묻는다.
5. **기존 것 먼저.** 코드베이스가 있으면 새 프레임워크나 새 계층을 만들기 전에 기존 컴포넌트,
   메타데이터 생성기, 라우팅, sitemap/robots 처리, structured-data 유틸리티를 먼저 재사용한다.
6. **권한과 증거를 분리한다.** 추천, 변경, 검증, 측정은 서로 다른 상태다. 하나가 다른 하나를 자동으로 의미하지 않는다.
7. **공개 의도를 먼저 확인한다.** 인증된 private surface의 401/403을 SEO 실패로 오판하지 않는다.
   검색 노출 대상이 아닌 화면의 인증을 약화시키는 것은 최적화가 아니라 보안 회귀다.

## Phase -1 — Target Classification (SEO 전에 반드시 수행)

SEO/AEO/GEO/LLMO/NEO 점수를 매기기 전에 대상이 **PUBLIC / PRIVATE / HYBRID** 중 무엇인지 먼저 판정한다.

### PUBLIC

검색엔진·답변엔진·생성 AI·네이버가 발견하고 읽도록 의도된 공개 페이지.

예:

- 제품/서비스 랜딩 페이지
- 공개 문서·개발자 문서
- 연구·논문·기술 소개 페이지
- 공개 데모/쇼케이스
- 블로그·뉴스·FAQ·용어집

PUBLIC에는 다섯 레인 진단을 정상 수행한다.

### PRIVATE

인증된 사용자, 관리자, 운영자, 고객에게만 허용된 화면.

예:

- Runtime Console
- Admin Console
- 내부 대시보드
- 고객 Workspace
- 계정/결제/운영 화면
- 민감한 실행·증거·로그 화면

PRIVATE의 401/403/login wall은 의도된 보안 경계일 수 있다.
그 경우 SEO/AEO/GEO/NEO는 `NOT_APPLICABLE`로 표시하고, 인증을 제거하라고 제안하지 않는다.
필요하면 `noindex`, robots 정책, 캐시/프록시 노출 여부 같은 **비공개 유지 상태**를 별도 검증한다.

### HYBRID

하나의 제품/도메인에 PUBLIC discovery surface와 PRIVATE application surface가 함께 존재하는 경우.

예:

```text
/                  PUBLIC landing
/docs              PUBLIC documentation
/research          PUBLIC papers
/demo              PUBLIC sanitized demo
/login             PUBLIC entry, non-content
/app               PRIVATE workspace
/admin             PRIVATE console
/runtime            PRIVATE runtime console
```

HYBRID에서는 surface별로 분리 평가한다.
PUBLIC 영역만 SEO/AEO/GEO/LLMO/NEO 대상으로 삼고 PRIVATE 영역은 검색 노출 대상에서 제외한다.

### 분류 규칙

다음 신호를 함께 본다.

```text
사용자의 명시적 공개 의도
인증 필요 여부
페이지의 기능/민감도
robots/noindex 정책
공개 링크 구조
실제 HTTP 응답
사이트의 제품 역할
```

인증 여부만으로 자동 PRIVATE 판정하지 않는다. 반대로 공개 URL이라는 이유만으로 자동 PUBLIC 판정하지도 않는다.
의도가 불명확하면 `INDETERMINATE`로 두고 보안에 유리한 방향으로 fail closed 한다.

### Target Classification 보고 형식

| Surface | Class | Search Target? | 근거 |
|---|---|---:|---|
| `/` | PUBLIC | Yes | 공개 랜딩, 비로그인 접근 의도 |
| `/demo` | PUBLIC | Yes/Conditional | 공개 시연, 민감정보 없음 확인 필요 |
| `/runtime` | PRIVATE | No | 인증된 운영 콘솔 |

PRIVATE surface 때문에 전체 사이트의 SEO 점수를 실패 처리하지 않는다.

## Phase 0 — 진단

PUBLIC 또는 HYBRID의 PUBLIC surface를 대상으로 다섯 레인을 훑고 점수표를 만든다.
가능한 환경에서는 아래와 같은 검증을 수행한다.

```bash
# 예시: 셸이 있는 경우의 crawler-eye 검증
curl -sL https://example.com | grep -c "<h1"          # 본문이 SSR/crawler-visible인가
curl -sL https://example.com/robots.txt                # 크롤러 허용 정책
curl -sL https://example.com/sitemap.xml | head        # 사이트맵 존재·규모
curl -sL https://example.com/llms.txt                  # GEO 준비 여부
curl -s -o /dev/null -w '%{http_code}' https://example.com/없는페이지  # 404가 404인가
```

셸이 없다면 같은 사실을 현재 웹/브라우저 도구로 확인한다. 검증 수단이 없으면 `INDETERMINATE`로 표시하고 추정으로 PASS 처리하지 않는다.

점수표 형식 (레인별 ✅/⚠️/❌ + 한 줄 근거):

| 레인 | 상태 | 근거 |
|---|---|---|
| SEO | ⚠️ | 본문은 crawler-visible이나 사이트맵에 상세 페이지 누락 |
| AEO | ❌ | FAQ 또는 적절한 구조화 데이터 증거 없음 |
| GEO | ⚠️ | 인용 가능한 1차 데이터는 있으나 llms.txt/출처 구조 미흡 |
| LLMO | ⚠️ | 브랜드·엔티티 일관성 추가 검증 필요 |
| NEO | ❌ | 네이버용 등록/노출 요건 미검증 |

진단 후 **우선순위와 근거**를 제안한다. 코드베이스 접근이 가능하고 사용자가 구현을 요청했다면
직접 고치고, 아니면 고칠 것을 파일·경로 수준으로 특정해 전달한다.

## Phase 1 — SEO 기반

`references/seo.md`를 읽고 체크리스트를 실행한다. 핵심 순서:
콘텐츠 crawler-visible 공개 → 사이트맵(대형이면 샤딩) → 메타(제목 50-60·설명 150-160) →
JSON-LD → canonical → 함정 점검(404 캐시 베이크, CSR 바일아웃).

구현 전 기존 SEO/metadata/sitemap/structured-data 코드가 있는지 먼저 검색하고 재사용한다.

## Phase 2 — 의도 랜딩

사용자의 도메인 지식으로 "사람들이 검색창에 치는 질문"을 목록화하고,
**질문 하나 = 페이지 하나** 원칙으로 랜딩을 설계한다. 각 페이지는:

- URL과 h1이 질문을 직접 반영
- 첫 문단에서 직답 (결론 먼저)
- 그 아래 근거 데이터 (표·수치·기준일)
- 주장마다 가능한 경우 원출처와 기준 시점을 명시

콘텐츠 양산 자체를 목표로 하지 않는다. 실제 사용자 의도와 1차 정보가 없는 페이지를 스팸처럼 만들지 않는다.

## Phase 3 — AEO + GEO + LLMO

`references/aeo.md` → `references/geo.md` → `references/llmo.md` 순서로 실행한다.
겹치는 작업(구조화 데이터, 인용 가능한 문단)은 한 번만 하되, 세 레인의 검증 기준을
각각 통과시킨다.

중요:

- `llms.txt` 존재만으로 LLM 인용을 보장한다고 주장하지 않는다.
- 생성 AI가 실제로 인용하는지는 별도 관측/측정 대상이다.
- GEO/LLMO 관련 업계 용어와 권고는 변할 수 있으므로 최신성이 중요한 사실은 현재 웹 자료로 재검증한다.

## Phase 4 — NEO (네이버)

한국 시장 대상 사이트면 필수. `references/neo-naver.md`를 읽고 실행한다.
서치어드바이저 등록처럼 사용자 계정이 필요한 단계는 사용자 권한 작업으로 분리하고,
나머지 사이트맵 제출 형식, 모바일/크롤러 가독성, 콘텐츠·인용 요건은 접근 범위 안에서 구현·검증한다.

네이버 정책/제품 동작은 변경될 수 있으므로 최신성이 중요한 항목은 현재 공식 자료나 실제 관측으로 다시 확인한다.

## Phase 5 — 검증

변경 후에는 구현 파일만 보는 것으로 끝내지 않는다.
가능한 경우 외부에서 다시 관측한다.

최소 검증:

```text
HTTP status
crawler-visible HTML
robots policy
sitemap inclusion
canonical
structured data
404 behavior
intended page title/description
```

PUBLIC/HYBRID에서는 PUBLIC surface의 노출을 확인하고, PRIVATE surface가 함께 있다면 비의도 노출이 없는지도 확인한다.
검증 불가능한 항목은 `INDETERMINATE`로 남긴다.

## Phase 6 — 측정 루프

`references/measure.md`를 읽고:

- 변경 직후 기준선 기록
- 재측정 일정 제안
- 지표 3종(노출·클릭·인용) 추적 방법 설정

**"고쳤다"로 끝나는 보고는 실패다.**
언제 무엇을 다시 재는지까지가 완료 조건이다.

AAPI에서 실행 증거를 남기는 경우 최소 다음 필드를 기록하는 것을 권장한다.

```text
skill_name
skill_commit
input_target
target_classification
execution_mode
observations
changes
verification_evidence
measurement_baseline
remeasurement_plan
result_status
```

권장 `result_status`:

```text
PASS
PARTIAL
INDETERMINATE
NOT_APPLICABLE
BLOCKED_USER_ACTION
```

## 보고 형식

작업 후 보고는 항상 다음을 포함한다.

1. **대상 분류** — PUBLIC / PRIVATE / HYBRID, surface별 검색 대상 여부
2. **바꾼 것** — before / after
3. **검증 결과** — crawler-eye 또는 동등한 외부 관측 증거
4. **측정 기준선과 다음 측정 일정**
5. **하지 않은 것과 이유** — 권한 부족, 증거 부족, 정책 위반 위험 등
6. **권한 경계** — 추천만 했는지, 실제 수정했는지, 사용자 계정 작업이 남았는지

측정이나 검증 없이 "완료", "노출 보장", "인용 보장"을 주장하지 않는다.
