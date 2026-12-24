---
date: 2026-12-25
category: 에이전트빌딩
subject: Greg Brockman — "12월 이후의 계단 함수": 엔지니어는 에이전트 함대의 관리자가 된다
tags: [AI탐구, deepdive]
starred: false
micro_action: 옵시디언에 "에이전트 병렬 런 로그" 노트 1개를 만들고, 오늘 Claude Code 세션 2개를 동시에 돌려 각각 맡긴 일·검수에 든 시간을 3줄로 기록하기
---

# Greg Brockman — 12월 이후의 계단 함수: 일의 단위가 "코드 한 줄"에서 "에이전트 한 팀"으로 바뀌었다

## 누구/무엇인가

Greg Brockman은 OpenAI 공동창업자이자 President입니다. 10월 23일 글에서는 "커넥터의 죽음"과 1만 에이전트 수학 실험을, 7월 3일 글에서는 "인간의 주의력이 유일한 희소 자원"이라는 관점을 다뤘습니다. 오늘은 세 번째 각도로, **"작년 12월을 기점으로 일하는 방식이 계단처럼 달라졌다"**는 그의 진단과 그 뒤에 따라온 현장의 변화를 봅니다.

검색으로 확인한 공개 발언을 정리하면, Brockman은 올해 2월 글에서 "since December, there's been a step function improvement in what tools like Codex can do"(12월 이후 Codex 같은 도구가 할 수 있는 일에 계단식 도약이 있었다)고 썼고, OpenAI의 뛰어난 엔지니어들이 "자기 직무가 12월 이후 근본적으로 바뀌었다"고 말했다고 전했습니다. 또 TIME 프로필은 그가 주 60~100시간을 일하고 그중 약 80%를 직접 코딩에 쓴다고 소개합니다. 즉 이 사람은 경영진이면서 매일 에이전트를 직접 돌리는 사용자입니다.

※ 이 글의 수치·인용은 검색 결과 요약에서 가져왔고, 이번 실행 환경에서는 원문 사이트(Stratechery, Every 등) 접속이 막혀 WebFetch 로 본문을 직접 검증하지 못했습니다. 아래 링크는 검색에 노출된 주소이며, 강의·콘텐츠에 쓰시기 전에 원문 확인을 권합니다.

## 무엇이 특별한가

### 1. "모델이 좋아졌다"가 아니라 "일의 모양이 바뀌었다"
Brockman의 표현은 성능 향상이 아니라 **직무의 변화**에 초점이 있습니다. "their job has fundamentally changed since December"(직무가 근본적으로 바뀌었다). 코드를 치는 사람이 아니라, 일을 쪼개 맡기고 결과를 판단하는 사람이 되었다는 뜻입니다. 대표님이 비서앱·ERP를 Claude Code로 만드실 때 이미 체감하시는 지점과 같습니다.

### 2. 병렬 에이전트가 기본값이 되었다
팟캐스트 요약(Sherwin Wu 발언으로 전해짐, 2차 자료)에 따르면 많은 엔지니어가 10~20개의 Codex 스레드를 병렬로 돌리고, 엔지니어의 역할은 "코드를 쓰는 일에서 AI 에이전트 함대를 관리하는 일"로 이동하고 있습니다. OpenAI 글은 2026년 6월 기준 상위 1% 사용자가 하루 60시간 넘는 Codex 에이전트 작업 시간(병렬 합산)을 만든다고 적었습니다. 하루는 24시간이니, 이 숫자는 "사람 한 명이 여러 명분의 작업시간을 지휘한다"는 뜻입니다.

### 3. Codex는 개발자용이 아니라 "범용 에이전트"가 됐다
Big Technology 인터뷰 요약에 따르면 Brockman은 Codex를 코더용으로 생각했는데, 사용자가 영상 편집을 시켜 보았고, OpenAI 안에서는 커뮤니케이션 팀이 Slack·이메일을 연결해 피드백을 종합하는 데도 쓴다고 합니다. 또 ChatGPT·Codex·브라우저를 합친 "슈퍼앱" 계획도 전해집니다. 비개발 업무(CS, 기획, 콘텐츠)가 같은 도구 위로 올라온다는 신호입니다.

### 4. 쉬운 보안 점검 같은 "기성품 에이전트의 즉시 가치"
한 대담 요약에서 그는 기성 Codex에게 개인 웹사이트를 스캔시키자 13건의 발견 사항이 나왔다고 말합니다(자료 출처는 대담 발췌이며 세부는 원문 확인 필요). 핵심은 맞춤 개발 없이 "그냥 시켜 보는 것"만으로 바로 쓸 만한 결과가 나온다는 점입니다.

### 5. 병목은 컴퓨트, 그리고 사람의 검수
인터뷰 제목 자체가 "There's not going to be enough compute"(컴퓨트는 충분하지 않을 것이다)입니다. 에이전트가 늘수록 비용·한도가 제약이 되고, 이전 글들에서 본 것처럼 결국 남는 병목은 사람의 주의력과 리뷰입니다.

## 와당탕/느린호밀 적용 포인트

**오늘 30분 (micro)**: 옵시디언에 "에이전트 병렬 런 로그" 노트를 만들고, 오늘 Claude Code 세션 2개를 동시에 돌려 각각 맡긴 일·검수에 든 시간을 3줄로 기록하기.

**이번 주 1-2시간 (mid)**: 비서앱/ERP 백로그에서 서로 파일이 겹치지 않는 작업 3개(예: 주문 목록 필터, 알림 문구, 테스트 보강)를 고르고 git worktree 로 병렬 실행합니다.

```bash
# 작업별 worktree 분리 후 각각 Claude Code 세션 실행
git worktree add ../erp-filter  -b feat/order-filter
git worktree add ../erp-notice  -b feat/notice-copy
git worktree add ../erp-tests   -b chore/test-coverage
# 각 디렉터리에서 claude 실행 → 결과는 PR 3개로 받아 한 번에 검수
```

**이번 달 실험 (macro)**: "병렬 3개 vs 순차 1개" 2주 비교. 지표: 주간 머지된 PR 수, PR당 검수 시간, 되돌린(revert) 비율, 대표님이 실제로 일한 시간. 병렬이 처리량은 올리되 검수 시간이 폭증하면 동시 개수를 2개로 낮춥니다.

## 구스누나 적용 포인트

- **"제가 겪은 것" 기록형 콘텐츠**: 도구 이야기보다 대표님이 회복 루틴(체크리스트·일기)을 어떻게 가볍게 이어 가는지를 1인칭 릴스로 보여 주세요. "계단식으로 바뀐 시점이 있었다"는 구조처럼, 제가 겪은 전환점 한 장면(예: 건강 검사를 챙기게 된 날)을 이야기로 풉니다. 효능 주장은 하지 않고 "제 경우엔 이랬어요" 꼴로만 씁니다.
- **자료실 병렬 말고 '한 번에 하나'**: 에이전트는 병렬이지만 구독자에게는 오히려 "이번 주 한 가지만" 체크리스트가 맞습니다. 자료실 신규 자료는 주 1개로 제한해 신뢰를 지키세요.
- **같이 하기**: 주 1회 일기를 "이번 주 한 줄 공유" DM·댓글 챌린지로 열어, 정보 전달보다 서로 안부를 확인하는 장으로 씁니다.

## 한국 솔로 운영자 맥락에서 주의

- **OpenAI 내부 사례는 컴퓨트·인력이 다릅니다.** 하루 60시간 병렬 에이전트는 비용 한도가 큰 상위 1% 환경 이야기입니다. 솔로 운영자는 구독 한도·API 비용이 먼저 막힙니다. 2~3개 병렬에서 시작해 비용을 기록하세요.
- **검수자가 한 명뿐입니다.** 팀은 리뷰어를 늘릴 수 있지만 솔로는 대표님 한 분이 병목입니다. 병렬 수를 늘리기보다 테스트·체크리스트로 검수 시간을 줄이는 쪽이 먼저입니다. 또 주 60~100시간 근무 사례를 그대로 따라 하지 마세요. 특히 회복 중이거나 건강 루틴을 지키는 시기에는 반대로 "에이전트에게 맡겨 내 시간을 줄이는" 방향이 맞습니다.

## 더 깊이 보려면

- [Stratechery — Interview with Greg Brockman about Astra and Alignment](https://stratechery.com/2026/an-interview-with-openai-president-greg-brockman-about-astra-and-alignment/) (검색 노출 주소, 접속 불가로 미검증)
- [Latent Space — How GPT5 + Codex took over Agentic Coding ft. Greg Brockman](https://www.latent.space/p/gpt5-codex) (검색 노출, 미검증)
- [Every — How Codex Happened](https://every.to/p/how-codex-happened) (검색 노출, 미검증)
- [Big Technology — Brockman: Doubling Down on Text Models, Superapp, Codex](https://www.bigtechnology.com/p/openai-president-greg-brockman-doubling) (검색 노출, 미검증)
- [OpenAI — how agents are transforming work](https://openai.com/index/how-agents-are-transforming-work/) (검색 노출, 미검증)

## 강의 메모 후보 (Pain/숫자/삽질/훅)

- **Pain**: 에이전트를 써도 하루가 안 줄어듭니다. 맡기는 일보다 검수·재지시가 더 오래 걸리기 때문입니다.
- **숫자**: 상위 1% 사용자의 하루 60시간 이상 Codex 에이전트 작업(2026년 6월, OpenAI 글). 엔지니어 다수가 10~20 병렬 스레드(2차 자료). Brockman 주 60~100시간, 코딩 80%(TIME).
- **삽질**: 병렬 수만 늘리면 파일 충돌과 검수 폭증이 옵니다. worktree 분리와 "서로 겹치지 않는 작업만"이 기본 규칙입니다.
- **훅**: "작년 12월 이후, 제 직업은 코드를 치는 사람에서 일을 맡기고 판단하는 사람으로 바뀌었습니다."
