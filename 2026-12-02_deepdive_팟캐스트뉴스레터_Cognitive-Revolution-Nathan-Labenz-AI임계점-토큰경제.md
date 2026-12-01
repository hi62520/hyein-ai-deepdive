---
date: 2026-12-02
category: 팟캐스트·뉴스레터
subject: Cognitive Revolution — Nathan Labenz
tags: [AI탐구, deepdive]
starred: false
micro_action: 비서앱 대시보드에 "AI 비용 추적" 항목 추가 — 이번 달 Claude API 토큰 사용량을 월 인건비 환산치(시간당 단가×투입시간)와 나란히 적어 비교 시작
---

# Cognitive Revolution — "AI 임계점에 선 솔로 운영자: 토큰이 인건비를 넘어설 때"

## 누구/무엇인가

**The Cognitive Revolution**은 Nathan Labenz와 Erik Torenberg가 공동 진행하는 팟캐스트다. 풀 타이틀이 "AI Builders, Researchers, and Live Player Analysis"인 이 쇼는 2023년 시작해 2026년 현재 AI 팟캐스트 중 가장 밀도 있는 현장 분석으로 꼽힌다. Turpentine 네트워크 소속으로, 주 2회 에피소드 외에 매일 아침 "AI:AM" 라이브 하이라이트를 추가로 발행한다. Labenz는 사업가 출신으로, 프론티어 모델 연구자·투자자·기업 현장 모두를 인터뷰하며 "지금 실제로 무엇이 일어나고 있는가"를 추적하는 "AI 현장 조사관" 역할을 자처한다. 2026년 초 AI:AM 형식을 도입한 이후 하루가 멀다 하고 쏟아지는 AI 뉴스를 압축 정리하는 일일 브리핑 시리즈로 구독자 기반을 크게 넓혔다.

## 무엇이 특별한가

**1. "Live Player Analysis" 프레임워크 — 실행하는 자를 가려내는 법**

Labenz가 2026년 1월 AMA 에피소드("Is Claude Code AGI? Are we in a bubble?")에서 명시한 개념이다. 그는 AI 공간에서 두 종류의 플레이어를 구분한다. "Live Player"는 AI가 자신의 업무와 비즈니스 모델을 어떻게 바꾸는지를 직접 실험하며 세계관을 계속 갱신하는 사람이고, "Dead Player"는 2023년 멘탈 모델 그대로 AI를 "도구"로만 이야기하는 사람이다. 그가 인터뷰 대상을 고르는 기준은 단 하나다: "이 사람은 오늘 아침에도 실제로 무언가를 바꿨는가?" 솔로 운영자로서 정보 과부하 속에 누구의 말을 들을지 필터링할 때 이 프레임은 즉시 쓸 수 있다.

**2. "A Level We Shouldn't Pass" — The Curve 컨퍼런스 보고 (2026년 10월)**

Labenz는 2026년 10월 버클리에서 열린 소규모 AI 컨퍼런스 "The Curve"에 참석하고 에피소드 "AI:AM: A Level We Shouldn't Pass? Notes from The Curve + Tokens vs. Salaries & Is SaaS Cooked?"(2026-10-08)에서 익명 보고를 했다. Chatham House 규칙(내용은 공개하되 발언자를 밝히지 않음)이 적용된 자리였다. 그가 꺼낸 가장 충격적인 한 줄은 Helen Toner에게 귀속된 것이다: *"Long timelines have got super short."* (장기 타임라인이 갑자기 단기로 수렴했다.) 프론티어 랩 임원 중 일부는 "지나서는 안 되는 지능 수준이 존재한다"는 견해를 비공식적으로 공유했다고 한다. 이런 발언이 나온다는 것 자체가, 내부 사람들이 느끼는 긴장의 밀도를 보여준다.

**3. "Tokens vs. Salaries" — 비용 구조의 역전**

같은 에피소드에서 Positron CTO Thomas Sohmers의 사례가 소개된다. AI-네이티브 제조 스타트업인 Positron은 토큰 비용이 하루 최고 10만 달러를 돌파하며 인건비를 추월한 순간을 경험했다. 최적화를 통해 다시 역전됐지만, 핵심 메시지는 뚜렷하다: **AI-네이티브 조직에서 토큰은 이미 새로운 인건비다.** swyx(Latent Space)도 같은 무렵 "내 회사에서 토큰 지출이 직원 급여 합계를 넘었다"고 밝혔다. 이제 AI 운영비를 인건비 대비 비율로 추적하는 것이 AI-네이티브 사업의 기본 재무 리터러시가 됐다.

**4. "Is SaaS Cooked?" — 에이전트가 사용자를 대체할 때**

에피소드의 세 번째 주제는 SaaS 생존론이다. 에이전트가 UI를 거치지 않고 API를 직접 호출하면서, "에이전트를 사용자로 설계하지 않은 SaaS"는 존재 이유를 잃는다. OutSystems CEO Woodson Martin은 "AI가 결정론적으로 코드를 생성하는 추상 계층"이 없으면 규제 산업에서 에이전트를 쓸 수 없다고 말한다. 중간 계층 SaaS는 에이전트에게 API만 열어줬을 뿐 역할 기반 보안도, 감사 로그도 없는 경우가 많다. Labenz의 결론: "에이전트 퍼스트 SaaS이거나, 아니면 사라지거나."

## 와당탕/느린호밀 적용 포인트

**오늘 30분 (micro)**: 비서앱 대시보드에 "AI 비용 추적" 섹션 추가. 이번 달 Claude API 토큰 사용량(Anthropic 콘솔 → Usage 페이지에서 확인)을 월 외주비 환산치와 나란히 기록하는 항목 한 줄. 숫자가 보여야 비율이 보인다.

```python
# 비서앱 ERP - AI 비용 모니터링 스니펫
{
  "월_Claude_API_비용": 0,      # Anthropic 콘솔에서 USD 확인
  "월_외주_절감_추정": 0,       # 에이전트가 대체한 작업 시간 × 외주 단가
  "토큰_인건비_비율": "0%",     # API비용 / (외주절감+대표님 AI 활용시간가치) × 100
  "메모": ""
}
```

**이번 주 1-2시간 (mid)**: Live Player Analysis 필터를 옵시디언 People 노트에 적용. 팔로우 중인 AI 계정 20개에 `#live-player` / `#dead-player` 태그를 붙이고, dead player 계정은 알림 OFF. 정보 소비 품질을 높이는 주간 큐레이션 습관.

**이번 달 실험 (macro)**: 비서앱의 외부 SaaS 의존성 목록 작성 → 각 항목을 "에이전트 API 직접 호출로 대체 가능한가?"로 분류. SaaS 위기 프레임에서 역설적으로 도출되는 솔로 운영자 전략은 **내부 도구 우선 직접 개발**이다. 와당탕 비서앱·ERP가 이미 그 길 위에 있다. 측정 지표: 대체 완료 항목 수 / 월 SaaS 절감 금액.

## 한국 솔로 운영자 맥락에서 주의

**"토큰이 인건비를 넘어섰다"는 말을 낭만적으로 듣지 말 것.** Positron은 최적화 전 하루 10만 달러였다. 한국 솔로 운영자의 규모에서 최적화 없이 에이전트를 풀어놓으면 월 비용이 감당 불가 수준이 된다. 토큰 과금 구조(캐시 히트율, 배치 처리, 모델 라우팅)를 먼저 이해하고 에이전트 자동화를 도입해야 한다.

**"SaaS is cooked" 명제는 B2B 기업 SaaS 중심 이야기다.** 솔로 운영자가 쓰는 옵시디언·노션 같은 개인 생산성 도구는 맥락이 다르다. 에이전트가 위협하는 것은 "월 수백만 원짜리 세일즈포스 계층" 같은 중간 계층 SaaS다. 작고 집중된 개인 도구는 오히려 에이전트의 플러그인으로 살아남는다.

## 더 깊이 보려면

- [AI:AM: A Level We Shouldn't Pass? (Spotify)](https://open.spotify.com/episode/1LmUqTm6z6P85F0LmWGxVl)
- [AMA Part 1: Is Claude Code AGI? + Live Player Analysis](https://www.cognitiverevolution.ai/ama-part-1-is-claude-code-agi-are-we-in-a-bubble-plus-live-player-analysis/)
- [Lindy Teammate: Flo Crivello on Multiplayer Agents (YouTube)](https://www.youtube.com/watch?v=4JYoTE_VKaU)
- [Vibe-Coding an Attention Firewall — Steve Newman](https://www.cognitiverevolution.ai/vibe-coding-an-attention-firewall-w-steve-newman-creator-of-the-curve/)
- [AI in the AM Week 2 Highlights (June 2026)](https://www.cognitiverevolution.ai/ai-in-the-am-week-2-highlights-june-2026/)

## 강의 메모 후보 (Pain/숫자/삽질/훅)

- **Pain**: 매일 AI 뉴스가 쏟아지는데 "다 읽어야 할 것 같은" 불안감 → Live Player Analysis 프레임으로 팔로우 대상 20개를 5개로 줄이면 오히려 더 깊이 보게 된다.
- **숫자**: Positron, 토큰 비용이 하루 최고 $100,000 — 최적화 전. AI 네이티브 운영에서 비용 설계가 먼저다.
- **삽질**: Labenz 본인이 2024년까지 "AI는 보조 도구"라는 프레임을 갖고 있었다고 인정. 2025년 Claude Code를 쓰기 시작하며 세계관이 바뀌었다고. 도구를 쓰기 전과 후는 같은 사람이 아니다.
- **훅**: "당신이 팔로우하는 AI 계정 중 오늘 아침 실제로 무언가를 바꾼 사람은 몇 명입니까?" — Live Player 테스트.
