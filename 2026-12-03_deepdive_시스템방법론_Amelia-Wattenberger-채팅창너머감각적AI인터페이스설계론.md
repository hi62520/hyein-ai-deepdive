---
date: 2026-12-03
category: 시스템방법론
subject: Amelia Wattenberger — 채팅창 너머의 감각적 AI 인터페이스 설계론
tags: [AI탐구, deepdive]
starred: false
micro_action: 비서앱에서 가장 많이 쓰는 명령 3가지를 버튼·슬래시 커맨드로 명시화하는 어포던스 개선 메모를 옵시디언에 1장 작성하기
---

# Amelia Wattenberger — 채팅창이 AI를 가장 나쁘게 보여주는 이유

## 누구/무엇인가

Amelia Wattenberger는 디자인 엔지니어이자 AI UX 연구자다. GitHub Next에서 Principal Research Engineer로 일하며 AI 보조 작업 도구를 연구했고, 이후 에이전트 인터페이스 디자인 작업을 거쳐 2026년 현재 Augment Code의 Intent 프로덕트 리드 겸 Sutter Hill Ventures 파트너를 맡고 있다.

그는 "챗봇은 미래가 아니다"(2023), "우리의 인터페이스는 감각을 잃었다"(2024), Intent 에이전트 워크스페이스 출시(2026년 2월)로 이어지는 3년간의 에세이와 제품으로 AI 인터페이스 설계의 핵심 논점을 만들어왔다. 특히 "채팅창이라는 UI 패턴은 게으른 기본값일 뿐"이라는 주장은 AI 제품 설계자들 사이에서 필독 텍스트가 됐다.

---

## 무엇이 특별한가

**1. "채팅창은 로그인 폼과 똑같이 생겼다" — 2023년 경고**

2023년 5월 에세이 "Why Chatbots Are Not the Future"에서 Wattenberger는 충격적으로 단순한 질문을 던졌다. 채팅 입력창이 로그인 폼, 신용카드 입력창, 구글 검색창과 어떻게 다른가?

> "Good tools make it clear how they should be used."
> (좋은 도구는 어떻게 사용해야 하는지를 그 모양 자체로 알려준다.)

채팅 인터페이스는 어포던스(affordance, 사용법을 암시하는 단서)가 거의 없다. 무엇을 입력해야 하는지, 무엇이 가능한지, 어디까지 할 수 있는지 아무것도 알려주지 않는다. 이는 LLM의 능력을 대화 한 줄짜리 명령어로 압축해버리는 설계 실패다. 또한 응답을 기다리는 지연 시간이 사고의 흐름을 끊는다는 점도 비판했다. Simon Willison은 이 에세이를 "챗봇이 LLM의 형편없는 인터페이스라는 것을 설득력 있게 증명한다"고 평했다.

**2. "유리 위의 텍스트가 인간의 감각을 빼앗았다" — 2024년 에세이**

2024년 에세이 "Our Interfaces Have Lost Their Senses"에서는 더 근본적인 주장을 편다. 디지털 기술이 인간 경험 전체를 '유리 위의 텍스트'로 납작하게 만들어버렸다는 것이다.

인간은 움직임·공간·소리·패턴을 통해 생각한다. 손으로 조각하고, 눈으로 스캔하고, 귀로 패턴을 감지한다. 그런데 현재의 인터페이스는 이 모든 것을 텍스트 입력창 하나로 환원해버린다. '마찰(friction) 제거'가 UX의 미덕이라는 믿음이 오히려 사용자가 도구와 맺는 의미 있는 관계를 끊어버린다고 그는 주장한다. 드로잉이나 악기 연주처럼 약간의 저항이 있을 때 오히려 의미와 만족이 생긴다는 것이다.

해법으로 그는 멀티모달 인터페이스, 즉 클릭하면서 말하고 제스처를 취하면서 타이핑하는 "감각이 교차하는" 인터페이스를 제안한다. LLM이 음성 처리를 현실화했으니, 생각을 소리 내어 말하면서 작업하는 인터페이스가 이제 가능하다고 본다.

**3. "안정적 객체가 없으면 그냥 진흙덩어리다" — 2026년 Intent 설계 원칙**

2026년 2월 출시한 Intent는 Wattenberger의 UI 철학이 제품으로 구현된 결과다. IDE 이후 시대의 개발 환경을 표방하는 Intent는 여섯 종류의 전문 에이전트(Investigate·Implement·Verify·Critique·Debug·Code Review)가 협력하는 멀티에이전트 워크스페이스다.

가장 중요한 개념은 **리빙 스펙(Living Spec)**이다. 에이전트가 작업하면서 스펙 자체가 계속 업데이트된다. 요구사항이 바뀌면 활성 에이전트 전체에 변경사항이 전파된다. 채팅창 하나로 에이전트를 호출하는 것과 근본적으로 다른 접근이다.

> "Configurable AI software needs stable primitives — workspaces, specs, subtasks — or it collapses into a pile of goop."
> (구성 가능한 AI 소프트웨어에는 워크스페이스·스펙·서브태스크 같은 안정적인 기본 요소가 필요하다. 그게 없으면 그냥 진흙덩어리가 된다.)

각 태스크는 격리된 Git 워크트리(worktree)에서 실행된다. Claude Code, Codex, OpenCode를 포함한 다양한 에이전트 프로바이더를 연결할 수 있으며, Augment Code 월 $20 플랜부터 사용 가능하다. macOS 데스크탑 앱으로만 제공된다.

**4. "지금 개발자의 병목은 에이전트 추적이다"**

Wattenberger의 핵심 진단은 개발자의 병목이 "코드 작성"에서 "에이전트·계획·변경사항 추적"으로 이동했다는 것이다. 현재의 IDE는 이 새로운 병목을 해결하도록 설계되지 않았다. Intent의 론치 블로그는 이렇게 선언한다.

> "Intent is our vision for what comes after the IDE."
> (Intent는 IDE 이후를 위한 우리의 비전이다.)

**5. PenPal과 Learning Sandbox: 철학을 프로토타입으로 증명하다**

GitHub Next 시절 Wattenberger는 PenPal(2023, AI 글쓰기 도구)과 Learning Sandbox(2024, 작업 중 이해도 테스트 프로토타입)를 직접 만들었다. 이 프로토타입들은 "에이전트가 사용자 대신 완성품을 내놓는 것"이 아니라 "사용자가 과정을 통해 사고를 발전시키는 것"을 목표로 한다는 그의 일관된 철학을 보여준다. 그는 아이디어를 말로만 옹호하지 않고 직접 구현해 증명하는 방식을 고수한다.

---

## 와당탕/느린호밀 적용 포인트

**오늘 30분 (micro)**: 비서앱에서 가장 많이 쓰는 명령 3가지를 버튼·슬래시 커맨드로 명시화하는 어포던스 개선 메모를 옵시디언에 1장 작성하기. "숨겨진 가능성"을 UI가 먼저 드러내야 한다는 Wattenberger 원칙 직접 적용. 메모 제목: `AI 비서앱 어포던스 감사 2026-12`.

**이번 주 1-2시간 (mid)**: ERP 태스크 처리에 "미니 리빙 스펙" 패턴을 도입해보세요. Claude Code로 태스크를 시작할 때 `SPEC.md`를 하나 만들고, 에이전트 실행 후 실제 구현과 달라진 부분을 그 자리에서 업데이트하는 한 사이클을 돌립니다.

```markdown
# SPEC.md 예시 (와당탕 주문관리)
## 태스크: 주문 완료 알림 자동화
### 목표: 주문 확인 후 1시간 내 고객 알림 전송
### 상태 (에이전트가 업데이트):
- [x] 웹훅 엔드포인트 구현 완료 (2026-12-03)
- [ ] 카카오 알림 연동 → 이메일로 변경 (제약 발견)
### 발견한 제약: 카카오 채널 심사 7일 소요
```

**이번 달 실험 (macro)**: 느린호밀 주문관리 UX에 어포던스 감사(affordance audit)를 수행하세요. 사용하는 버튼·메뉴·명령 중 처음 보는 사람이 용도를 알 수 없는 것들을 목록화하고, 아이콘·툴팁·예시 텍스트로 보완합니다. 측정 지표: 새 직원 또는 처음 쓰는 사람의 첫 주 질문 횟수. Wattenberger의 원칙대로 "도구가 사용법을 가르쳐야" 합니다.

---

## 한국 솔로 운영자 맥락에서 주의

**Intent는 엔터프라이즈 개발팀을 전제로 설계됐습니다.** 솔로 운영자에게 6종의 전문 에이전트와 리빙 스펙 관리 오버헤드는 과할 수 있습니다. Claude Code + 단순한 SPEC.md 파일 한 장이 오히려 더 실용적인 대안입니다. 도구의 복잡도가 솔로 운영자의 실행력을 넘어서면 안 됩니다.

**"감각적 인터페이스"는 사용자가 여러 명일 때 더 중요합니다.** Wattenberger의 UX 철학은 다양한 사용자의 멀티모달 경험을 전제합니다. 본인 혼자 쓰는 비서앱이라면, 멀티모달 복잡도보다 "항상 작동하는 단순한 채팅"이 더 유효할 수 있습니다. 단, 다른 사람에게 비서앱을 소개하거나 고객이 쓸 UI를 만들 때는 이 원칙이 즉시 적용됩니다.

---

## 더 깊이 보려면

- [Why Chatbots Are Not the Future (Wattenberger, 2023)](https://wattenberger.com/thoughts/boo-chatbots)
- [Our Interfaces Have Lost Their Senses (Wattenberger, 2024)](https://wattenberger.com/thoughts/our-interfaces-have-lost-their-senses)
- [Intent: A Workspace for Agent Orchestration (Augment, 2026)](https://www.augmentcode.com/blog/intent-a-workspace-for-agent-orchestration)
- [What Comes After the IDE — Refactoring.fm 인터뷰](https://refactoring.fm/p/what-comes-after-the-ide-with-amelia)
- [Amelia Wattenberger — Latent Space Wiki](https://latent.space/wiki/amelia-wattenberger/)

---

## 강의 메모 후보 (Pain/숫자/삽질/훅)

- **Pain**: 에이전트를 써봤는데, 무엇을 시키고 있는지 모르겠고, 뭘 완료했는지도 모르겠다. 채팅창 하나로는 에이전트 팀을 감독할 수 없다.
- **숫자**: Intent 2026년 2월 출시 / 6종 전문 에이전트 / Augment Code $20/월 시작 / Context Engine 400,000+ 파일 색인.
- **삽질**: 2023년부터 "챗봇은 형편없는 인터페이스"라고 주장했지만, 그 이후에도 모든 AI 제품이 채팅창으로 나왔다. 비판이 맞아도 관성을 이기는 데는 3년이 걸렸다.
- **훅**: "AI 도구를 써봤는데 왜 더 똑똑해진 느낌이 안 드는지 아세요? 도구가 당신에게 무엇을 해야 할지 아무것도 말해주지 않기 때문입니다. 로그인 폼과 AI 에이전트가 똑같이 생긴 세상에서 우리는 살고 있습니다."
