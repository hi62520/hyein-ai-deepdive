---
date: 2026-12-11
category: 에이전트빌딩
subject: IndyDevDan — 결정론적 Python이 에이전트를 소유한다
tags: [AI탐구, deepdive]
starred: false
micro_action: CLAUDE.md에 와당탕 비서앱 실행 단계(plan→build→validate)를 세 줄로 명시하고 각 단계가 반환해야 할 출력 형식을 적는다. (5분 / ADW 첫 뼈대)
---

# IndyDevDan — 결정론적 Python이 에이전트를 소유한다

## 누구/무엇인가

IndyDevDan은 본명 Dan Eisler, GitHub 핸들 `disler`로 활동하는 소프트웨어 엔지니어이자 교육 콘텐츠 크리에이터입니다. `agenticengineer.com`을 운영하며, YouTube 채널 구독자 약 136K–139K명, 영상 203개, 누적 조회 4.7M회(영상당 평균 23.4K회)를 기록하고 있습니다. 주간 업로드를 유지하면서 "에이전틱 엔지니어링"이라는 카테고리를 스스로 정의하고 있습니다. 그의 대표 슬로건은 **"Build LIVING software"** — 살아 움직이는 소프트웨어를 만들자는 선언입니다. 에이전트 시대에 개발자가 단순히 AI를 쓰는 것을 넘어, AI를 지휘하는 아키텍트가 되는 방법을 체계적으로 가르칩니다. 오픈소스 레포 `disler/super-simple-software-factory`는 GitHub 별 470–750개를 받았습니다.

## 무엇이 특별한가

**1. "루프 엔지니어링은 SDLC의 사기적 리브랜딩이다" — 본질 꿰뚫기**

2026년 7월 영상에서 Dan은 선언합니다: "루프 엔지니어링(loop engineering)이라는 말은 우리가 수십 년 동안 써온 소프트웨어 개발 라이프사이클(SDLC)을 멋있게 포장한 것뿐이다." 계획(Plan) → 빌드(Build) → 테스트(Test) → 리뷰(Review) → 배포(Ship)라는 고전적 파이프라인이 에이전틱 작업의 진짜 단위입니다. 유행어에 현혹되지 말고, 이 뼈대를 에이전트로 채우는 것이 핵심이라는 주장입니다. 이 명쾌함이 개발자들에게 강하게 먹힙니다.

**2. ADW: 결정론적 Python이 그래프를 소유한다**

그의 핵심 아키텍처는 **ADW(Agentic Developer Workflow)**입니다. 요점은 단순합니다: *"Deterministic Python owns the graph; coding agents are bounded nodes inside it."* 에이전트가 전체 흐름을 관제하는 것이 아니라, Python 코드가 워크플로 그래프를 확정적으로 제어하고, 에이전트는 그 안에서 명확하게 경계 지어진 노드로 동작합니다. 각 ADW 단계 간에는 순수한 Python이 데이터를 넘기고, 에이전트가 내놓은 출력이 다음 단계의 결정론적 검증(linting, 타입체크 등)을 통과해야 다음 에이전트로 넘어갑니다. `disler/super-simple-software-factory` 레포가 이를 SQLite 트레이스 DB에 모든 이벤트를 기록하면서 구현합니다. 에이전트 실패 시 Python이 같은 에이전트에게 되돌려 재시도를 지시합니다.

**3. 3단계 커리큘럼: 원칙 → 전술 → 무한**

Dan은 에이전틱 엔지니어링을 단계별 커리큘럼으로 체계화했습니다:
- **Phase 1 — Principled AI Coding ($299):** AI 코딩의 원칙, CLAUDE.md 작성법, 컨텍스트 엔지니어링 기초.
- **Phase 2 — Tactical Agentic Coding ($599):** 8가지 핵심 전술. 스펙 우선 개발, 서브에이전트 설계, ADW 구성. Claude Code 중심. API 비용 $50–$500 별도 예상.
- **Phase 3 — Infinite Agentic Engineering (프리세일 진행 중):** "루프에서 한 발 빠져나와 살아 움직이는 소프트웨어를 만드는 것." 미드/시니어 이상 엔지니어를 대상으로 한다고 명시.

**4. 스킬 위축(Skill Atrophy) 경고 — 에이전트에 넘긴 기술은 소멸한다**

Dan은 반복적으로 경고합니다: 에이전트가 대신하기 시작한 기술은 반드시 위축된다. 그래서 그는 에이전트에게 무엇을 위임할지를 의식적으로 선택하고, 위임 전에 그 기술을 직접 충분히 익혀야 한다는 "원칙 우선(Principled)" 접근을 주장합니다. 아무 생각 없이 바이브코딩만 하다 보면, 나중에는 에이전트가 내놓은 코드의 품질을 평가할 능력 자체를 잃게 됩니다. MLOps 커뮤니티 강연 제목도 "Why Real Agentic Engineering Beats Vibe Coding"입니다.

**5. 팟캐스트 "Agents and Engineers" — 커뮤니티 플라이휠**

YouTube 채널 외에 팟캐스트 "Agents and Engineers: Agentic AI, Software, and Agentic Engineering"를 Apple Podcasts 등에서 운영합니다. 영상 콘텐츠와 강의, 오픈소스, 팟캐스트를 묶어 커뮤니티를 쌓고, 그 커뮤니티가 다시 강의 판매 채널이 되는 플라이휠 구조입니다.

---

## 와당탕/느린호밀 적용 포인트

**오늘 30분 (micro):** CLAUDE.md에 와당탕 비서앱의 에이전트 실행 단계를 명시합니다. `plan` → `build` → `validate` 세 블록을 만들고, 각 단계에서 에이전트가 반환해야 할 출력 형식(예: JSON 스키마 또는 체크리스트 형태)을 주석으로 적습니다. ADW의 가장 작은 단위를 비서앱 CLAUDE.md 파일 안에 구현하는 것입니다.

**이번 주 1-2시간 (mid):** `disler/super-simple-software-factory`의 `.claude/commands/*.md` 패턴을 참고해, 와당탕 ERP 한 기능(예: 주간 리포트 생성)을 위한 ADW를 Python 함수 3개로 구성해 봅니다. 각 함수가 에이전트 호출을 감싸고, 출력이 다음 함수의 입력으로 전달되는 구조. SQLite에 각 단계 로그를 남기면 보너스.

```python
# ADW 미니 예시 (와당탕 주간리포트)
def plan_phase(prompt: str) -> dict:
    result = claude_agent("spec 작성: " + prompt)
    assert result["spec"], "스펙이 없으면 다음 단계 없음"
    return result

def build_phase(spec: dict) -> dict:
    result = claude_agent("구현: " + json.dumps(spec))
    return result

def validate_phase(build: dict) -> bool:
    # 결정론적 검증: Python이 직접 체크
    return "error" not in build.get("output", "")
```

**이번 달 실험 (macro):** 와당탕 비서앱의 가장 긴 에이전트 태스크(예: 월간 보고서 생성 또는 콘텐츠 초안 파이프라인)를 ADW로 리팩터링합니다. 각 단계별 소요 토큰·시간·에러율을 SQLite에 기록하고, 한 달 뒤 "어느 단계에서 에이전트가 가장 자주 실패했나"를 분석합니다. 측정 지표: 단계별 성공률, 평균 토큰 소비, 사람 개입 횟수.

---

## 구스누나 적용 포인트

**1. "루틴 먼저, 도구 나중" 1인칭 경험담 릴스**

Dan의 핵심 메시지 — "에이전트를 올리기 전에 루틴을 먼저 확정하라" — 는 구스누나 계정의 건강 루틴 콘텐츠와 그대로 맞닿습니다. "저도 AI 앱을 쓰기 전에 아침 체크리스트를 직접 적어봤어요. 루틴 없이 AI만 넣으면 오히려 더 혼란스러웠거든요" 같은 1인칭 경험을 릴스로 나눌 수 있습니다. 건강 효능 주장 없이 순전히 "제가 경험한 것" 형태로.

**2. 스킬 위축 역발상 — 아날로그 먼저 하는 이유**

"AI에게 너무 의지하면 나의 판단력이 사라진다"는 Dan의 경고를, 구스누나 계정에서는 "그래서 저는 아직도 손으로 만다라트를 씁니다"라는 1인칭 이야기로 변환할 수 있습니다. AI 도구 사용 전에 스스로 체크리스트를 직접 채우는 과정이 왜 중요한지, 커뮤니티 독자들도 같이 해볼 수 있는 챌린지로 연결됩니다.

**3. goosenuna.com 자료실: "나의 ADW" 체크리스트 PDF**

구스누나의 건강·루틴 체크리스트를 "나만의 일일 운영 워크플로우" 형식으로 정리해 PDF 자료로 제공합니다. Dan의 ADW 개념을 빌려 "오늘 계획 → 오늘 실행 → 오늘 돌아보기"의 간단한 3단계 종이 양식으로 만들면, 디지털 도구 없이도 쓸 수 있어 더 많은 독자에게 닿습니다.

---

## 한국 솔로 운영자 맥락에서 주의

**1. API 비용 현실 — 한국어는 더 비싸다**

Dan의 커리큘럼은 ADW 파이프라인 실습에 $50–$500의 API 비용을 별도로 예고합니다. 한국어 토큰은 영어보다 평균 2–3배 길기 때문에, 같은 태스크를 한국어로 돌리면 비용이 훨씬 더 나옵니다. 무턱대고 `disler/super-simple-software-factory`를 클론해서 한국어 콘텍스트로 돌리면 예상보다 훨씬 많은 비용이 나올 수 있습니다. 먼저 소규모 파이프라인에서 토큰 소비를 꼭 측정해 보세요.

**2. "에이전틱 엔지니어" 정체성 함정**

Dan의 콘텐츠는 "에이전틱 엔지니어는 에이전트를 쓰는 개발자가 아니라 에이전트를 설계하는 아키텍트"라는 정체성 전환을 강조합니다. 이는 서비스/강의/콘텐츠 사업을 함께 돌리는 솔로프레너보다 풀타임 개발 엔지니어에게 최적화된 프레임입니다. 대표님처럼 비서앱·ERP 개발 + 콘텐츠 + 강의를 동시에 돌리는 솔로 운영자는 ADW 패턴 자체는 쓸 수 있되, 그의 커리큘럼 전체를 따라가기보다는 2–3개의 핵심 ADW 단계만 추출해 적용하는 편이 현실적입니다.

---

## 더 깊이 보려면

- [super-simple-software-factory (GitHub)](https://github.com/disler/super-simple-software-factory)
- [Tactical Agentic Coding 공식 강의](https://agenticengineer.com/tactical-agentic-coding)
- [IndyDevDan · tomrochette.com 정리](https://tomrochette.com/agents/people-and-publications/indydevdan/)
- [MLOps Community — Why Real Agentic Engineering Beats Vibe Coding](https://home.mlops.community/public/videos/the-creator-of-superpowers-why-real-agentic-engineering-beats-vibe-coding)

---

## 강의 메모 후보 (Pain/숫자/삽질/훅)

- **Pain:** "에이전트를 쓸수록 뭔가 더 불안해지는 느낌, 내가 이해를 하고 있는 건지 모르겠다는 느낌 — 그건 스킬 위축이 시작된 신호입니다."
- **숫자:** YouTube 136K 구독자, 4.7M 조회, Phase 2 강의 $599 + 실습 API 비용 $50–$500. GitHub 오픈소스 `super-simple-software-factory` 별 470–750개.
- **삽질:** "루프 엔지니어링"이라는 말에 혹해서 에이전트가 전부 다 알아서 하게 뒀더니, 어디서 실패했는지 추적조차 불가능했던 경험. Dan의 해결: Python이 그래프를 소유하고, 에이전트는 경계 지어진 노드로 가둬라.
- **훅:** "에이전트를 많이 쓸수록 나는 더 멍청해지고 있었다 — 그 이유를 2026년에야 이해했습니다."
