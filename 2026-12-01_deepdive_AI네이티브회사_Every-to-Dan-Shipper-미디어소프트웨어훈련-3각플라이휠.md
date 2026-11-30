---
date: 2026-12-01
category: AI네이티브회사
subject: Every.to / Dan Shipper — 미디어·소프트웨어·훈련 3각 플라이휠
tags: [AI탐구, deepdive]
starred: false
micro_action: 비서앱 Obsidian 노트에 '나만의 글쓰기 평가 기준 3가지'를 오늘 30분 안에 적고, 다음에 AI로 글 쓸 때 그 기준으로 채점해 보기
---

# Every.to — 저널리즘·툴·트레이닝을 한 번에 파는 AI-native 미디어 회사

## 누구/무엇인가

Every.to는 뉴욕 기반의 AI-native 미디어·소프트웨어 회사다. 2020년 Dan Shipper와 Nathan Baschez가 창업했고, 초기에는 뉴스레터 번들로 출발했다. 지금은 35명 팀이 저널리즘(매일 AI 관련 에세이), 소프트웨어(Spiral·Cora·Sparkle 등 6개 AI 툴), 그리고 기업 AI-native 전환 트레이닝까지 단일 구독으로 묶어 팔고 있다.

2026년 11월 25일, Every는 $17.5M 시리즈 A를 IA Ventures 주도, Betaworks와 The Atlantic CEO Nicholas Thompson 참여로 클로즈했다. 포스트머니 밸류에이션은 $110M. Dan Shipper는 "딜을 들고 다니며 쇼핑한 게 아니라, 나를 찾아온 사람에게 했다(I didn't shop the deal)"고 말했고, 창업자 지분 통제권은 온전히 유지했다. 구독자 규모는 무료 13만 명, 유료 약 1만 명.

## 무엇이 특별한가

**① 저널리즘이 R&D 보고서처럼 기능한다**

Every의 에세이는 에디터가 "Claude Opus 4.8가 우리 시니어 엔지니어 벤치마크에서 79.6점, GPT-5.5는 73점"처럼 사내 테스트 결과를 직접 발행한다. 독자에게는 콘텐츠지만, Every 내부에서는 최신 모델을 실무에 먼저 돌려보는 R&D 과정 그 자체다. Shipper는 X에서 말했다: *"keeping up with AI is a full-time job. That's why every company needs a frontier team: the frontier team's job is to keep up as models change. Everyone else's job is to use what they learn."*

**② '퍼스널 벤치마크' — 모든 직원이 자기만의 평가 기준을 갖는다**

Every는 미디어·기술·에디토리얼 모든 직무자가 자기 과거 작업물 아카이브로 개인 eval을 만든다. 헤드 오브 에벌스 Mike Taylor는 본인의 글쓰기 아카이브 위에 AI 판사+옵티마이저 루프를 돌려 Spiral을 튜닝했고, 그 결과 하루 꼬박 걸리던 포스트 작성이 30~60분으로 줄었다. 모델 성능이 아니라 "내 기준에서 좋은 글" 여부를 측정하는 발상이다.

**③ 번들 모델 — 뉴스레터 + 소프트웨어 + 트레이닝을 월 $30에**

구독 하나로 Spiral v4(에이전트 네이티브 글쓰기 파트너), Cora(이메일 AI), Sparkle(파일 정리), Monologue(받아쓰기), Proof(협업 편집), Plus One(Slack 에이전트)까지 사용할 수 있다. 특히 Spiral v4는 단순 코파일럿에서 멀티스텝 에이전트 모드로 전환됐다. "에이전트 네이티브"라는 표현은 프롬프트 하나로 완성본을 받는 게 아니라, AI가 초안→수정→리뷰 사이클을 직접 돌린다는 의미다.

**④ '99% AI-written code'로 15명이 4개 제품을 운영**

Every의 개발 전략은 코드를 직접 짜지 않는 것이다. 15명 엔지니어 팀이 4개 프로덕트를 돌리고, AI 코드 비중이 99%에 육박한다고 보고했다. 이는 에이전트·LLM 비용을 오히려 인건비보다 싸게 유지하는 트레이드오프를 의미한다.

**⑤ $17.5M의 용처 — 미디어·소프트웨어·트레이닝 3각 완성**

발표문에서 Shipper는 자금을 "일간 AI 저널리즘, 소프트웨어, 스킬·트레이닝을 연결하는 AI-native 구독 심화"에 쓸 것이라고 했다. 단순 미디어 성장이 아니라, 기업이 Every를 통해 팀 전체의 AI-native 전환을 아웃소싱하는 플랫폼으로 가겠다는 선언이다.

## 와당탕/느린호밀 적용 포인트

**오늘 30분 (micro)**: Obsidian에 '나만의 글쓰기 평가 기준 3가지(명확성·개인 목소리·실행 가능 인사이트)'를 노트로 만들어 두기. 다음 AI 초안 완성 시 이 기준으로 1~5점 채점해 보기. — frontmatter `micro_action` 과 동일.

**이번 주 1-2시간 (mid)**: 비서앱의 뉴스레터 발송 흐름 하나를 'Spiral 방식'으로 재설계한다. 초안 → AI 채점 → 수정 → 발행 단계를 Claude Code 훅에 넣어 자동으로 채점 결과가 Obsidian에 기록되도록. 아래 스니펫 참고.

```python
# 간단한 글쓰기 eval 루프 (Claude API 사용)
def score_draft(draft: str, criteria: list[str]) -> dict:
    prompt = f"""다음 글을 아래 기준으로 각 1-5점 채점하고 JSON으로 반환하세요.
기준: {criteria}
글: {draft}
"""
    # anthropic.messages.create(...)
    return {"clarity": 4, "voice": 3, "insight": 5}  # 예시 출력
```

**이번 달 실험 (macro)**: 느린호밀 뉴스레터를 'AI 저널리즘 + 무료 미니툴 + 유료 트레이닝' 3층 구조로 리포지셔닝 가능성 검토. 측정 지표: 무료→유료 전환율, 콘텐츠 1건당 제작 시간, 독자 도구 활성 사용자 수.

## 한국 솔로 운영자 맥락에서 주의

**스케일 차이를 무시하면 위험하다.** Every는 35명 + $17.5M을 갖고도 "소규모"라고 포지셔닝한다. 1인 운영자가 Spiral·Cora 수준의 프로덕트를 직접 짜겠다는 접근은 번아웃의 지름길이다. 핵심은 도구를 짜는 것이 아니라 **자기 작업물 아카이브로 평가 기준을 만드는 것**이다. 그게 복잡한 UI 없이도 가능한 유일한 레버다.

**한국 시장에서 '번들 구독'의 가격 저항이 크다.** Every의 $30/월 모델이 한국에서 그대로 작동하기 어렵다. 대신, 무료 뉴스레터→유료 강의 코호트→비서앱 ERP 도구 체험판 순서로 단계화된 진입을 설계하는 것이 현실적이다.

## 더 깊이 보려면

- [We Raised $17.5 Million to Make You and Your Team AI-native](https://every.to/on-every/we-raised-17-5-million-to-make-you-and-your-team-ai-native)
- [Every Raises $17.5M Series A at $110M Valuation — Unite.AI](https://www.unite.ai/every-raises-17-5m-series-a-at-110m-valuation-to-help-teams-adopt-ai/)
- [99% AI-Written Code: How Every Runs 4 Products With 15 People — TeamDay](https://www.teamday.ai/ai/dan-shipper-every-compounding-engineering)
- [Spiral 4.0 Goes Agent-native](https://every.to/on-every/spiral-4-0-goes-agent-native)
- [Evals for Everyone — Every](https://every.to/context-window/evals-for-everyone)
- [How Every.to Built the Most Defensible Subscription Bundle — StartupSpells](https://startupspells.com/p/every-to-defensible-subscription-bundle-media-software-creator-economy)

## 강의 메모 후보 (Pain/숫자/삽질/훅)

- **Pain**: "AI 글쓰기 도구는 쓰면 쓸수록 나답지 않아진다." — Every의 퍼스널 벤치마크는 바로 이 고통에서 출발했다.
- **숫자**: 하루 종일 걸리던 글쓰기가 30~60분으로. 모델 업그레이드가 아니라 개인 eval 설계가 만든 결과다.
- **삽질**: 초기 Spiral은 AI 코파일럿이었지만 쓰임새가 모호했다. v4에서 에이전트 루프로 재설계한 뒤 활성 사용자가 살아났다.
- **훅**: "AI가 글을 써줬는데 왜 내 글이 아닌 것 같죠? 기준이 없어서입니다. 오늘 그 기준을 30분 만에 만들어 드리겠습니다."
