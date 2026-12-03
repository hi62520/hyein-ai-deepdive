---
date: 2026-12-04
category: 에이전트빌딩
subject: McKay Wrigley — 모델 라우터 엔지니어링의 시대
tags: [AI탐구, deepdive]
starred: false
micro_action: 비서앱에서 Claude Code 태스크 2개 이상 병렬로 띄워두고, '에이전트가 쉬는 동안 다음 에이전트가 준비된다'는 흐름 한 번 경험해보기
---

# McKay Wrigley — "모델 멜딩"과 3단 레이어 엔지니어링으로 에이전트 지능을 높이다

## 누구/무엇인가

McKay Wrigley는 AI 에이전트 빌딩 분야에서 꾸준히 최전선을 걸어온 솔로 개발자-교육자입니다. OpenAI API가 공개되던 2022년부터 에이전트 아키텍처를 직접 짜고, 그 과정을 유튜브·트위터에 실시간으로 공개해온 것으로 유명합니다. AI를 도구로 쓰는 사람이 아니라 "에이전트가 에이전트를 돌리는" 구조를 직접 설계하는 사람에 가깝습니다.

그가 창업한 Takeoff(AI 개발 교육 스쿨)를 2026년 초 MagicLearn로 리브랜딩하고, Magic MCP(AI 어시스턴트가 강의 콘텐츠를 직접 불러오는 MCP 서버)를 론칭했습니다. 10만 명 이상의 트위터 팔로워를 보유한 그의 발언은 AI 에이전트 커뮤니티에서 거의 실시간 현장 보고서처럼 받아들여집니다. 2026년 하반기 들어 그는 단순한 "어떻게 에이전트를 쓸까"에서 "어떻게 에이전트 지능을 더 높일까"로 프레임을 옮겼습니다.

## 무엇이 특별한가

**1. 3단 레이어 프레임: 모델 → 하네스 → 라우터**

2026년 8월 McKay는 AI 성능을 끌어올리는 세 가지 엔지니어링 레이어를 명확히 정리했습니다.

> "model engineering → harness engineering → router engineering — 3rd new layer from which we can now increase intelligence. i predict surprisingly robust gains here."
> ("모델 엔지니어링 → 하네스 엔지니어링 → 라우터 엔지니어링 — 세 번째 새 레이어에서 이제 지능을 올릴 수 있다. 여기서 놀랍도록 강력한 성과를 예측한다.")

대표님이 이미 모델(Claude)을 쓰고, 하네스(Claude Code + 훅)를 직접 짜고 계신다면, 다음 레이어는 **라우터**입니다. 모델을 하나만 쓰는 게 아니라, 각 태스크 성격에 맞게 최적 모델·추론 강도를 동적으로 선택하는 구조입니다.

**2. "모델 멜딩" — 고르지 않은 모델들을 블렌딩해 더 부드러운 지능 만들기**

McKay는 단순한 모델 라우팅("같은 성능을 더 싸게")보다 한 단계 더 나아간 개념을 제시했습니다.

> "there are massive gains to be had by creating 'smoother' intelligence via blending multiple jagged models together. the era of model melding begins."
> ("여러 울퉁불퉁한 모델들을 블렌딩해 더 '부드러운' 지능을 만드는 데 엄청난 성과가 있다. 모델 멜딩의 시대가 시작된다.")

GPT-5.5는 코딩에 강하지만 에이전트 조율에 약하고, Claude는 반대입니다. 이 둘을 각각의 강점 구간에서 번갈아 쓰면, 단일 모델보다 훨씬 균형 잡힌 결과물이 나옵니다. McKay 자신도 "코딩은 80%를 GPT로, 비코딩 에이전트 작업은 80%를 Claude로" 쪼갠 뒤 성능이 올라갔다고 밝혔습니다.

**3. 클로드 에이전트 SDK + 스웜 — "지금 당장 쓸 수 있는 무기"**

McKay는 Claude Agent SDK의 스웜(Swarms) 기능을 "지금 바로 어떤 제품에든 꽂을 수 있다"고 강조했습니다.

> "reminder that swarms is available in the claude agent sdk as well. you can build swarms into *any* product literally right now."
> ("Claude Agent SDK에 스웜이 이미 있다는 걸 상기시킵니다. 지금 당장 어떤 제품에든 스웜을 집어넣을 수 있습니다.")

특히 "Claude Code의 새 태스크 시스템이 멀티에이전트 작업의 완전한 게임 체인저"라고 했습니다. 단일 LLM 호출이 아닌, 태스크 단위로 에이전트 집합을 구성하고 실행하는 아키텍처입니다.

**4. "지금 이 순간 숨겨진 것이 있다" — 선행 발견 태도**

McKay가 가장 반복하는 태도 중 하나는 "지금도 클로드 에이전트처럼 숨어 있는 게임 체인저가 있다"는 것입니다.

> "claude agent was right in front of you like 9 months ago. and there are new things just like this right now hiding in plain sight. worth asking what those things are."
> ("클로드 에이전트는 9개월 전부터 바로 눈앞에 있었다. 지금도 꼭 같은 것들이 숨어 있다. 그것이 무엇인지 묻는 것이 가치 있다.")

이 태도 자체가 그의 차별점입니다. 최신 릴리스 발표에 반응하는 게 아니라, 아직 미발견된 가능성을 먼저 찾아 써보는 선행 탐색자 포지션입니다.

**5. MagicLearn + Magic MCP — 강의 콘텐츠를 에이전트가 직접 꺼낸다**

Takeoff를 MagicLearn로 리브랜딩하면서 AI for Code와 AI for Work 두 트랙으로 재편했고, Magic MCP 서버를 출시했습니다. AI 어시스턴트가 대화 중에 그의 강의 콘텐츠를 직접 참조해 답변하는 구조입니다. "강의를 LLM 컨텍스트에 붙이는" 방식으로 콘텐츠-에이전트 통합을 직접 실험하고 있습니다.

## 와당탕/느린호밀 적용 포인트

**오늘 30분 (micro)**: 비서앱에서 Claude Code 태스크를 2개 이상 병렬로 실행해보세요. 한 태스크가 처리되는 동안 다른 태스크가 준비되는 "스웜 맛보기"입니다. 이 흐름을 한 번 경험하면 단일 에이전트 순차 실행과의 차이가 체감됩니다. `micro_action`과 동일합니다.

**이번 주 1-2시간 (mid)**: 비서앱의 반복 태스크 하나를 "모델 라우팅 실험" 대상으로 고르세요. 예: 고객 메모 요약(Claude), 코드 버그 수정(GPT-5.5), 아이디어 발산(Claude). 같은 태스크를 두 모델로 돌려 출력 품질 차이를 비교하는 메모를 옵시디언에 남기세요. 한 주 뒤 이 비교 메모가 "나만의 모델 라우팅 규칙 초안"이 됩니다.

```python
# 간단한 모델 라우팅 스켈레톤 (비서앱 ERP 연동용)
task_router = {
    "code_debug": "gpt-latest",         # GPT 강점 구간
    "agent_orchestration": "claude-latest",  # Claude 강점 구간
    "content_draft": "claude-latest",
    "data_analysis": "gpt-latest",
}

def route_task(task_type: str, prompt: str) -> str:
    model = task_router.get(task_type, "claude-latest")
    # 실제 API 호출로 대체
    return f"[{model}] {prompt[:30]}..."
```

**이번 달 실험 (macro)**: 와당탕 ERP에서 반복되는 5가지 태스크 유형을 목록화하고, 각 유형에 "어느 모델이 더 나은가"를 2주간 A/B 테스트 방식으로 추적하세요. 측정 지표: 출력 품질 체감 점수(1-5), 처리 속도, 비용. 한 달 후 나만의 태스크-모델 매핑표가 완성되면, 이것이 와당탕 고유의 라우터 엔지니어링 레이어 v1입니다.

## 한국 솔로 운영자 맥락에서 주의

**"모델 멜딩"은 오버엔지니어링 리스크가 있습니다.** McKay는 수십 개 에이전트 워크플로우를 매일 직접 실행하는 풀타임 빌더입니다. 솔로 운영자가 모든 태스크에 모델 라우팅을 붙이면 유지 비용과 복잡도가 급증합니다. 먼저 단일 모델로 70% 품질을 확보한 뒤, 품질 차이가 체감되는 태스크 1-2개에만 선택적으로 적용하세요.

**스웜 아키텍처는 "조율 비용"이 숨어 있습니다.** 에이전트 여러 개를 병렬로 돌리면 각 에이전트의 오류가 중첩되고, 디버깅이 훨씬 어려워집니다. McKay 자신도 "에이전트가 스스로 작동하는 것처럼 보일 때 가장 주의해야 한다"고 언급했습니다. 와당탕 ERP처럼 실제 고객 데이터를 다루는 환경에서는 에스컬레이션 게이트(사람 확인 단계)를 먼저 설계하고 스웜을 도입하세요.

## 더 깊이 보려면

- [McKay Wrigley X(트위터) — 에이전트 스웜 발표](https://x.com/mckaywrigley/status/2019558241139859765)
- [McKay Wrigley — 모델 라우터 엔지니어링 프레임](https://x.com/mckaywrigley/status/2084683536452497805)
- [McKay Wrigley — 모델 멜딩 선언](https://x.com/mckaywrigley/status/2084681158697337182)
- [Claude Agent SDK 공식 문서](https://docs.anthropic.com/en/docs/claude-code/agent-sdk)
- [Claude Code 태스크 시스템 발표](https://x.com/mckaywrigley/status/2015811031675662507)

## 강의 메모 후보 (Pain/숫자/삽질/훅)

- **Pain**: "Claude 하나로 모든 걸 하려다 코딩 품질이 계속 아쉬웠다. GPT로 갈아탔더니 비코딩 에이전트가 무너졌다. 두 모델의 강점 구간이 다르다는 걸 나중에야 알았다."
- **숫자**: McKay는 3개월 만에 코딩 모델 사용 비율을 Claude 80% → GPT 80%로 역전시켰다. 그러나 비코딩 에이전트 작업은 여전히 Claude가 압도적이다. 모델 선택이 "설정 한 번"이 아니라 "태스크별 판단"이라는 증거.
- **삽질**: 모든 에이전트 워크플로우를 o1 모델에서 o3-mini로 바꿨더니 "9배 싸고 4배 빨라졌는데 성능은 그대로거나 더 좋았다." 비싼 모델이 항상 옳지 않다는 현장 증거.
- **훅**: "에이전트 시대의 진짜 경쟁 우위는 더 좋은 모델이 아니라 — 어떤 모델을 어느 순간에 쓸지 아는 것이다."
