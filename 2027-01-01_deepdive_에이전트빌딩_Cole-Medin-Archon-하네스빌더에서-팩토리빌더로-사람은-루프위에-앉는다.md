---
date: 2027-01-01
category: 에이전트빌딩
subject: Cole Medin — Archon, 하네스 빌더에서 팩토리 빌더로: 사람은 루프 "안"이 아니라 "위"에 앉는다
tags: [AI탐구, deepdive]
starred: false
micro_action: 옵시디언에 "내 반복업무 1개"를 plan→build→review→land 4칸 표로 적고, 사람이 반드시 멈춰야 하는 칸 1개에만 ✋ 표시하기
---

# Cole Medin — Archon은 이제 "코딩 하네스"가 아니라 "공장을 짓는 도구"다

> 리서치 주의: 이번 세션은 WebFetch가 GitHub raw 문서만 열렸습니다(그 외 사이트는 네트워크 허용 목록 밖). 아래 사실은 Archon 공식 README(직접 열람)와 검색 요약에 근거하며, 영상 속 발언은 요약 수준이니 원문 확인이 필요합니다. 10월 30일 글(YAML 워크플로우)과 겹치지 않도록 "무엇이 바뀌었나"에 집중합니다.

## 누구/무엇인가

Cole Medin(GitHub `coleam00`)은 에이전트 빌딩 실무 YouTuber이자 오픈소스 Archon의 메인테이너입니다. 검색 요약에 따르면 Archon은 2026년 4월 7일 Python 기반 원본을 아카이브하고 TypeScript 워크플로우 엔진으로 전면 재작성됐습니다. 초기에는 "AI 코딩을 결정론적·반복 가능하게 만드는 하네스 빌더"로 소개됐습니다. 그런데 지금 README의 첫 정의는 한 단계 더 나아갑니다. 스스로를 **"factory builder"** 라고 부르고, 소프트웨어는 "첫 번째 사용처"일 뿐이라고 적습니다. Claude Code, Codex, Pi를 각자의 CLI·SDK로 실행하는 감독층이며, 별도의 코딩 에이전트가 아닙니다.

## 무엇이 특별한가

### 1. 정의가 바뀌었다: 하네스(마구) → 팩토리(공장)
README 원문: "Archon is a factory builder. You describe a process as YAML workflows, and it runs them with AI agents, scripts, and your decisions where needed. Software is its first use case." — 대표님식 의역: "Archon은 공장을 짓는 도구입니다. 프로세스를 YAML로 쓰면, AI 에이전트·스크립트·사람의 결정이 필요한 곳에서 돌아갑니다. 소프트웨어는 첫 번째 용도일 뿐입니다." 하네스는 에이전트 하나를 다루는 말이고, 팩토리는 여러 단계와 여러 일꾼이 도는 라인을 뜻합니다. 같은 도구가 말만 바꾼 게 아니라 "코딩 말고도 프로세스면 된다"는 방향 선언입니다.

### 2. "Take yourself out of the loop and sit on top of it"
README는 이렇게 씁니다: "Take yourself out of the loop and sit on top of it." (루프에서 빠져나와 그 위에 앉으세요.) 그리고 설계 원칙은 "The workflow fixes the steps, the checks and the gates. The agent supplies the judgment inside each step." (워크플로우가 단계·검사·관문을 고정하고, 에이전트는 각 단계 안의 판단만 낸다.) 핵심은 사람이 매 단계를 지켜보는 대신, 관문(gate)에서만 호출된다는 점입니다. 내부 구성도 이를 반영해 엔진·격리·내구 상태·**attention queue(주의 큐)**·감사 기록만 코어에 두고, 나머지는 플러그인입니다.

### 3. 노드 종류가 "에이전트"만이 아니다
예시 `build-feature` 워크플로우는 계획 → 구현(테스트 통과까지 루프) → **사람 승인 대기** → PR 생성입니다. 노드는 에이전트 프롬프트, bash, 스크립트, 루프, 대기, 하위 워크플로우가 가능합니다. 즉 "에이전트에게 맡길 부분"과 "코드로 고정할 부분"을 같은 그래프에서 섞습니다. 검색 요약에는 노드별로 모델을 달리해 단순 단계는 싼 모델로 돌릴 수 있다는 점도 있습니다.

### 4. 참조 구현이 같이 온다: sdlc-reference와 소프트웨어 팩토리 팩
README에 따르면 `sdlc-reference`는 triage → plan → build → review → land 5단계 번들이고 "팩 작성법을 배우기 위한" 용도입니다. 별도의 software factory pack은 이슈에서 머지된 PR까지를 처리합니다. 도구만 던지지 않고 "이렇게 쓰는 거다"까지 같이 배포한 점이 도입 장벽을 낮춥니다. 앞선 12/30 Latent Space 글(소프트웨어 팩토리)과 12/25 Brockman 글(에이전트 함대의 관리자)과 같은 흐름이 도구 레벨로 내려온 사례입니다.

### 5. 솔직한 한계도 같이 적혀 있다
README는 Archon을 사설 네트워크에서 쓰라고 합니다. 한 번의 실행이 사용자가 할 수 있는 모든 걸 할 수 있기 때문입니다. 저장소 단위 실행은 기본적으로 git worktree로 격리돼 여러 실행이 한 저장소에서 동시에 돕니다. 한 검색 요약은 "하네스는 결정론적이지만 그 안의 AI 노드는 아니다", 또 다른 요약은 프로젝트의 버스 팩터가 사실상 1에 가깝다고 지적합니다. (이 두 줄은 2차 자료이므로 참고만 하세요.)

## 와당탕/느린호밀 적용 포인트

**오늘 30분 (micro)**: 옵시디언에 반복 업무 1개(예: 주간 발주 정리)를 `plan → build → review → land` 4칸 표로 적고, 사람이 반드시 멈춰야 하는 칸 1개에만 ✋를 찍습니다. 프론트매터 `micro_action`과 동일합니다.

**이번 주 1-2시간 (mid)**: 비서앱 쪽에 "attention queue" 최소판을 만듭니다. 에이전트가 판단 불가일 때만 한 줄 질문을 쌓는 테이블 하나입니다.

```sql
create table attention_queue (
  id serial primary key,
  workflow text, step text,
  question text,         -- "재고 부족, 대체품 A/B 중?"
  options jsonb,
  answered_at timestamptz, answer text
);
```
에이전트는 막히면 insert만 하고 멈춥니다. 대표님은 하루 한 번 이 큐만 비웁니다(실제 Archon 설치 없이도 개념 검증 가능).

**이번 달 실험 (macro)**: ERP 반복 업무 1개를 4칸 파이프라인으로 2주 운영하고 지표 3개를 잽니다. ① 사람 개입 횟수/주 ② 큐 응답까지 걸린 시간 ③ 되돌린(롤백한) 결과 수. 개입이 주마다 줄지 않으면 "단계 정의가 문제"라는 신호입니다.

## 구스누나 적용 포인트

1. **"나를 루프 위에 앉히기"를 1인칭 이야기로**: 암 수술 후 회복하며 매일 챙기던 일을 전부 직접 기억하려다 지쳤던 경험이 있다면, 「저는 체크리스트 칸을 4개로 줄여서 제가 꼭 보는 칸만 남겼어요」 꼴로 풀 수 있습니다. 효능이 아니라 "제가 해 본 정리 방식"만 말합니다.
2. **자료실(goosenuna.com)에 "멈춤 칸이 있는 루틴표"**: 해야 할 일 4칸 중 '오늘은 내 몸에게 물어보고 정하는 칸' 하나를 두는 양식을 같이 써보자고 초대합니다. 의료 판단은 병원에, 칸은 기록용이라고 한 줄 덧붙입니다.
3. **DM·댓글로 "같이 하기"**: 「여러분은 어떤 칸에서 멈추세요?」를 묻고 답을 모아 다음 릴스에 "제가 겪은 것 + 다른 분들이 적어 주신 것"으로 엮습니다. 주 1회 일기 흐름과 붙이기 좋습니다.

## 한국 솔로 운영자 맥락에서 주의

**1. "팩토리"라는 말에 속지 마세요.** README가 가리키는 첫 용도는 소프트웨어이고, 비개발 업무 팩은 직접 만들어야 합니다. 와당탕의 발주·CS·콘텐츠는 아직 팩이 없으니 "개념만 차용 → 비서앱 큐로 구현"이 현실적입니다.
**2. 보안·단일 유지자 리스크.** 실행 권한이 곧 대표님 권한이고 프로젝트 의존이 한 사람에게 쏠려 있습니다. 결제·고객정보가 있는 서버에 바로 얹지 말고 별도 사설 환경에서 먼저 시험하세요. 대표님 혼자 운영하는 상황에서는 "검수 관문"이 오히려 병목이 되기 쉬우므로, 관문은 1-2개로 시작하는 편이 좋습니다.

## 더 깊이 보려면
- [Archon README (raw, 직접 열람)](https://raw.githubusercontent.com/coleam00/Archon/HEAD/README.md)
- [Archon 저장소](https://github.com/coleam00/archon)
- [DEV Community: Archon v2 개요 (검색 결과, 미열람)](https://dev.to/jangwook_kim_e31e7291ad98/archon-v2-open-source-coding-agent-harnesses-1n6f)
- 이전 글: 2026-10-30 Cole Medin Archon YAML 워크플로우

## 강의 메모 후보 (Pain/숫자/삽질/훅)
- **Pain**: 에이전트를 늘릴수록 대표님이 모든 화면을 지켜보게 됩니다. 자동화했는데 감시 업무가 생기는 역설입니다.
- **숫자**: 원본 Python 코드를 1만 스타 이후에도 버리고 4월 7일에 재작성(검색 요약). `sdlc-reference`는 5단계, 예시 `build-feature`는 4단계.
- **삽질**: 에이전트에게 "무엇을 할지"까지 맡긴 초기 설계가 재현 불가 결과를 낳았다는 것이 재작성의 이유로 전해집니다(10월 글 기준 2차 요약).
- **훅**: "자동화의 목표는 사람을 없애는 게 아니라, 사람을 딱 한 칸에만 서 있게 하는 겁니다."
