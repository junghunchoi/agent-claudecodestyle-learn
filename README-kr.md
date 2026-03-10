[English](./README.md) | [中文](./README-zh.md) | [日本語](./README-ja.md) | [한국어](./README-kr.md)

# Learn Claude Code -- 나노 Claude Code형 에이전트를 0부터 1까지 직접 구현하기

**12개의 점진적 세션으로 구성된 실습 학습 프로젝트입니다. 단순한 루프에서 시작해 격리된 자율 실행까지 단계별로 배웁니다.**
**각 세션은 하나의 메커니즘을 추가합니다. 각 메커니즘에는 하나의 핵심 격언이 있습니다.**

---

## 핵심 개념: 에이전트 패턴

```
                THE AGENT PATTERN (에이전트 패턴)
                =================================

    사용자 --> messages[] --> LLM --> 응답
                                       |
                             stop_reason == "tool_use"?
                            /                          \
                          yes (예)                      no (아니오)
                           |                              |
                     도구 실행                          텍스트 반환
                     결과 추가
                     루프 반복 -----------------> messages[]


    이것이 최소 루프입니다. 모든 AI 코딩 에이전트는 이 루프가 필요합니다.
    프로덕션 에이전트는 여기에 정책, 권한, 생명주기 레이어를 추가합니다.
```

---

## 12개 세션 한눈에 보기

| 세션 | 핵심 격언 | 배우는 내용 |
|------|-----------|-------------|
| **s01** | *"루프 하나와 Bash면 충분하다"* | 도구 1개 + 루프 1개 = 에이전트 |
| **s02** | *"도구 추가는 핸들러 추가다"* | 루프는 그대로, 새 도구만 디스패치 맵에 등록 |
| **s03** | *"계획 없는 에이전트는 표류한다"* | 먼저 단계를 나열하고 실행; 완성도가 2배 향상 |
| **s04** | *"큰 작업은 분해하라; 각 하위 작업은 깨끗한 컨텍스트를 가진다"* | 서브에이전트는 독립된 messages[]를 사용해 메인 대화를 깨끗하게 유지 |
| **s05** | *"필요할 때 지식을 로드하라, 미리 로드하지 말라"* | 시스템 프롬프트가 아닌 tool_result를 통해 주입 |
| **s06** | *"컨텍스트는 차오른다; 공간을 만드는 방법이 필요하다"* | 무한 세션을 위한 3단계 압축 전략 |
| **s07** | *"큰 목표는 작은 태스크로 분해하고, 순서를 정해 디스크에 저장하라"* | 의존성 그래프를 가진 파일 기반 태스크 시스템 |
| **s08** | *"느린 작업은 백그라운드에서 실행하라; 에이전트는 계속 생각한다"* | 데몬 스레드로 명령 실행, 완료 시 알림 주입 |
| **s09** | *"혼자 감당하기 너무 크면 팀원에게 위임하라"* | 영속적 팀원 + 비동기 메일박스 |
| **s10** | *"팀원들은 공유된 소통 규칙이 필요하다"* | 하나의 요청-응답 패턴으로 모든 협상을 처리 |
| **s11** | *"팀원들이 직접 보드를 스캔하고 작업을 가져간다"* | 리드가 일일이 배정할 필요 없음 |
| **s12** | *"각자 자신의 디렉토리에서 작업하며 간섭 없음"* | 태스크로 목표 관리, 워크트리로 디렉토리 관리 |

---

## 핵심 패턴 코드

```python
def agent_loop(messages):
    while True:
        response = client.messages.create(
            model=MODEL, system=SYSTEM,
            messages=messages, tools=TOOLS,
        )
        messages.append({"role": "assistant",
                         "content": response.content})

        if response.stop_reason != "tool_use":
            return  # 도구 사용이 없으면 종료

        results = []
        for block in response.content:
            if block.type == "tool_use":
                # 도구 이름으로 핸들러를 찾아 실행
                output = TOOL_HANDLERS[block.name](**block.input)
                results.append({
                    "type": "tool_result",
                    "tool_use_id": block.id,
                    "content": output,
                })
        messages.append({"role": "user", "content": results})
```

모든 세션은 이 루프 자체를 변경하지 않고 그 위에 하나씩 메커니즘을 쌓습니다.

---

## 빠른 시작

```sh
git clone https://github.com/shareAI-lab/learn-claude-code
cd learn-claude-code
pip install -r requirements.txt
cp .env.example .env   # .env 파일에 ANTHROPIC_API_KEY를 입력하세요

python agents/s01_agent_loop.py               # 여기서 시작
python agents/s12_worktree_task_isolation.py  # 최종 단계
python agents/s_full.py                       # 캡스톤: 모든 메커니즘 통합
```

### 웹 플랫폼 (선택사항)

인터랙티브 시각화, 단계별 다이어그램, 소스 뷰어, 문서를 제공합니다.

```sh
cd web && npm install && npm run dev   # http://localhost:3000
```

---

## 프로젝트 구조

```
learn-claude-code/
|
|-- agents/       # Python 참조 구현 (s01-s12 + s_full 캡스톤)
|-- docs/         # 정신 모델 중심 문서 (영어/중국어/일본어)
|-- web/          # 인터랙티브 학습 플랫폼 (Next.js)
|-- skills/       # s05에서 사용하는 스킬 파일
+-- .github/      # CI: 타입체크 + 빌드
```

---

## 학습 경로 다이어그램

```
Phase 1: 루프 (THE LOOP)              Phase 2: 계획 & 지식 (PLANNING & KNOWLEDGE)
======================               ==========================================
s01  에이전트 루프          [도구 1개]  s03  TodoWrite               [도구 5개]
     while + stop_reason                   TodoManager + 리마인더
     |                                     |
     +-> s02  도구 사용      [도구 4개]  s04  서브에이전트            [도구 5개]
              디스패치 맵: name->handler      자식별 독립 messages[]
                                             |
                                        s05  스킬                  [도구 5개]
                                             SKILL.md를 tool_result로
                                             |
                                        s06  컨텍스트 압축          [도구 5개]
                                             3단계 압축

Phase 3: 영속성 (PERSISTENCE)         Phase 4: 팀 (TEAMS)
=============================         =====================
s07  태스크                 [도구 8개]  s09  에이전트 팀             [도구 9개]
     파일 기반 CRUD + 의존성 그래프        팀원 + JSONL 메일박스
     |                                    |
s08  백그라운드 태스크       [도구 6개]  s10  팀 프로토콜            [도구 12개]
     데몬 스레드 + 알림 큐                  종료 + 계획 승인 FSM
                                           |
                                      s11  자율 에이전트           [도구 14개]
                                           유휴 사이클 + 자동 클레임
                                      |
                                      s12  워크트리 격리           [도구 16개]
                                           태스크 조정 + 격리 실행
```

---

## 이 프로젝트의 범위 (중요)

이 저장소는 나노 Claude Code형 에이전트를 구축하는 0→1 학습 프로젝트입니다.
의도적으로 여러 프로덕션 메커니즘을 단순화하거나 생략합니다:

- 완전한 이벤트/훅 버스 (PreToolUse, SessionStart/End, ConfigChange 등)
  s12는 교육용으로 최소한의 append-only 생명주기 이벤트 스트림만 포함
- 규칙 기반 권한 거버넌스 및 신뢰 워크플로우
- 세션 생명주기 제어 (재개/포크) 및 고급 워크트리 생명주기 제어
- 완전한 MCP 런타임 세부사항 (transport/OAuth/resource subscribe/polling)

---

## 다음 단계 -- 이해에서 실전으로

12개 세션을 마치면 에이전트 내부 동작을 완전히 이해하게 됩니다. 이 지식을 활용하는 두 가지 방법:

### Kode Agent CLI -- 오픈소스 코딩 에이전트 CLI

```
npm i -g @shareai-lab/kode
```

스킬 & LSP 지원, Windows 호환, GLM / MiniMax / DeepSeek 등 오픈 모델과 플러그인 연결 가능.

GitHub: **[shareAI-lab/Kode-cli](https://github.com/shareAI-lab/Kode-cli)**

### Kode Agent SDK -- 앱에 에이전트 기능 내장

공식 Claude Code Agent SDK는 내부적으로 전체 CLI 프로세스와 통신합니다 -- 동시 사용자마다 별도의 터미널 프로세스가 필요합니다. Kode SDK는 사용자별 프로세스 오버헤드 없이 백엔드, 브라우저 확장, 임베디드 장치 등 어느 런타임에나 내장 가능한 독립 라이브러리입니다.

GitHub: **[shareAI-lab/Kode-agent-sdk](https://github.com/shareAI-lab/Kode-agent-sdk)**

---

## 관련 저장소: 온디맨드 세션 → 항상 켜져 있는 어시스턴트

이 저장소에서 배우는 에이전트는 **사용 후 폐기** 방식입니다 -- 터미널을 열고, 작업을 주고, 완료 후 닫으면 다음 세션은 빈 상태에서 시작합니다. 이것이 Claude Code 모델입니다.

항상 켜져 있는 에이전트를 만들려면 두 가지 메커니즘이 더 필요합니다:

- **하트비트** -- 30초마다 시스템이 에이전트에게 메시지를 보내 할 일이 있는지 확인. 없으면 다시 슬립. 있으면 즉시 행동.
- **크론** -- 에이전트가 자신의 미래 작업을 스케줄링하고, 때가 되면 자동 실행.

**[claw0](https://github.com/shareAI-lab/claw0)** 는 이 메커니즘들을 처음부터 분해해서 가르치는 동반 학습 저장소입니다:

```
claw 에이전트 = 에이전트 코어 + 하트비트 + 크론 + IM 채팅 + 메모리 + 소울
```

---

## 라이선스

MIT

---

**모델이 곧 에이전트입니다. 우리의 역할은 도구를 제공하고 방해하지 않는 것입니다.**

---

---

# 한국어 학습 가이드: 순서와 방법

## 사전 준비

### 필수 조건
- Python 3.8 이상
- Anthropic API 키 ([console.anthropic.com](https://console.anthropic.com)에서 발급)
- 기본 Python 지식 (함수, 딕셔너리, while 루프)

### 환경 세팅
```sh
git clone https://github.com/shareAI-lab/learn-claude-code
cd learn-claude-code
pip install -r requirements.txt
cp .env.example .env
# .env 파일을 열고 ANTHROPIC_API_KEY=your_key_here 입력
```

---

## 학습 단계별 가이드

### Phase 1: 루프의 본질 이해 (1~2일)

#### s01 - 에이전트 루프 (`agents/s01_agent_loop.py`)
**목표:** 에이전트가 무엇인지 이해한다.

```
읽어야 할 것:
  - docs/en/s01-the-agent-loop.md (개념 설명)
  - agents/s01_agent_loop.py (코드 확인)

핵심 질문:
  Q. stop_reason이 "tool_use"가 아닐 때 왜 루프를 종료하는가?
  Q. messages[] 배열에 무엇이 쌓이는가?

실습:
  python agents/s01_agent_loop.py
  → "현재 디렉토리에 있는 파일 목록을 알려줘" 라고 입력해보기
```

#### s02 - 도구 사용 (`agents/s02_tool_use.py`)
**목표:** 도구 추가 방식의 패턴을 익힌다.

```
핵심 개념: 디스패치 맵 (TOOL_HANDLERS = {"bash": bash_handler, ...})
핵심 질문:
  Q. 새 도구를 추가하려면 정확히 무엇을 바꿔야 하는가?
  Q. 루프 코드는 변경되는가?

실습:
  python agents/s02_tool_use.py
  → 파일 읽기, 쓰기, bash 명령 실행을 연달아 요청해보기
```

---

### Phase 2: 계획과 지식 (2~3일)

#### s03 - TodoWrite (`agents/s03_todo_write.py`)
**목표:** 에이전트가 스스로 계획을 세우게 만드는 방법을 배운다.

```
핵심 개념: 작업 목록 도구 (TodoWrite/TodoRead)
핵심 질문:
  Q. 계획이 없으면 에이전트는 왜 "표류"하는가?
  Q. 완료 체크가 에이전트 성능에 어떤 영향을 미치는가?

실습:
  python agents/s03_todo_write.py
  → "웹 스크래퍼를 만들어줘" 같은 복잡한 작업을 요청해보기
  → 에이전트가 먼저 계획을 세우는 것을 관찰하기
```

#### s04 - 서브에이전트 (`agents/s04_subagent.py`)
**목표:** 큰 작업을 독립적인 서브에이전트로 분해하는 방법을 배운다.

```
핵심 개념: 각 서브에이전트는 자신만의 새로운 messages[]를 가짐
핵심 질문:
  Q. 왜 서브에이전트에게 메인 컨텍스트를 공유하지 않는가?
  Q. 언제 서브에이전트를 써야 하고 언제 쓰지 말아야 하는가?
```

#### s05 - 스킬 로딩 (`agents/s05_skill_loading.py`)
**목표:** 필요할 때만 지식을 로드하는 lazy loading 패턴을 익힌다.

```
핵심 개념: SKILL.md 파일을 tool_result로 주입
핵심 질문:
  Q. 왜 모든 지식을 시스템 프롬프트에 넣지 않는가?
  Q. 컨텍스트 창 효율과 어떤 관계인가?
```

#### s06 - 컨텍스트 압축 (`agents/s06_context_compact.py`)
**목표:** 긴 대화에서 컨텍스트를 관리하는 3단계 전략을 배운다.

```
핵심 개념:
  1단계: 오래된 메시지 요약
  2단계: 도구 결과 압축
  3단계: 전체 컨텍스트 재작성

핵심 질문:
  Q. 언제 압축을 트리거해야 하는가?
  Q. 무엇을 보존하고 무엇을 버려야 하는가?
```

---

### Phase 3: 영속성 (2~3일)

#### s07 - 태스크 시스템 (`agents/s07_task_system.py`)
**목표:** 파일에 태스크를 저장하고 의존성을 관리하는 방법을 배운다.

```
핵심 개념: 파일 기반 태스크 그래프 (JSONL 형식)
핵심 질문:
  Q. 메모리 내 태스크와 파일 기반 태스크의 차이는?
  Q. 의존성 그래프가 왜 멀티에이전트 협업의 기반이 되는가?
```

#### s08 - 백그라운드 태스크 (`agents/s08_background_tasks.py`)
**목표:** 블로킹 작업을 백그라운드에서 실행하면서 에이전트가 계속 응답하게 만든다.

```
핵심 개념: 데몬 스레드 + 알림 큐
핵심 질문:
  Q. 왜 긴 작업을 블로킹으로 실행하면 안 되는가?
  Q. 알림을 어떻게 에이전트 루프에 주입하는가?
```

---

### Phase 4: 팀 협업 (3~5일)

#### s09 - 에이전트 팀 (`agents/s09_agent_teams.py`)
**목표:** 여러 에이전트가 협력하는 팀 구조를 구현한다.

```
핵심 개념: 영속적 팀원 + JSONL 메일박스
핵심 질문:
  Q. 에이전트 간 통신은 어떻게 이루어지는가?
  Q. 메일박스 방식의 장단점은?
```

#### s10 - 팀 프로토콜 (`agents/s10_team_protocols.py`)
**목표:** 팀원들이 따르는 공유 통신 규칙을 설계한다.

```
핵심 개념: 요청-응답 패턴 + 유한 상태 기계(FSM)
핵심 질문:
  Q. 왜 표준화된 프로토콜이 필요한가?
  Q. 종료와 계획 승인을 FSM으로 어떻게 표현하는가?
```

#### s11 - 자율 에이전트 (`agents/s11_autonomous_agents.py`)
**목표:** 에이전트가 스스로 작업을 찾아 수행하는 자율성을 구현한다.

```
핵심 개념: 유휴 사이클 + 자동 클레임
핵심 질문:
  Q. 어떻게 에이전트가 "할 일이 있는지" 스스로 판단하는가?
  Q. 여러 에이전트가 같은 작업을 중복으로 가져가지 않으려면?
```

#### s12 - 워크트리 격리 (`agents/s12_worktree_task_isolation.py`)
**목표:** 각 에이전트가 독립된 디렉토리에서 작업하도록 격리한다.

```
핵심 개념: 태스크 ID로 워크트리를 바인딩
핵심 질문:
  Q. 디렉토리 격리가 왜 팀 협업에서 중요한가?
  Q. 워크트리와 태스크 시스템이 어떻게 연결되는가?

최종 실습:
  python agents/s12_worktree_task_isolation.py
  python agents/s_full.py  ← 모든 메커니즘 통합 버전
```

---

## 효과적인 학습 방법

### 1. 코드 변경 비교 (핵심 학습법)
각 세션에서 이전 세션과 무엇이 달라졌는지 반드시 비교하세요.
```sh
# s01과 s02의 차이 비교
diff agents/s01_agent_loop.py agents/s02_tool_use.py
```
웹 플랫폼(`npm run dev`)의 **Diff 뷰**를 사용하면 더 편리합니다.

### 2. 핵심 루프는 변하지 않는다
s01의 `agent_loop` 함수가 s12까지 어떻게 그대로 유지되는지 추적하세요. 추가되는 것은 **도구**와 **메커니즘**이지, 루프 자체가 아닙니다.

### 3. 격언을 외우지 말고 이해하세요
각 세션의 격언은 해당 세션이 해결하는 **구체적 문제**를 담고 있습니다. 격언을 보면서 "어떤 상황에서 이 문제가 생기는가?"를 먼저 생각해보세요.

### 4. 직접 실행하고 깨보기
```python
# s01을 실행하고 일부러 무한 루프를 만들어보세요
# stop_reason 조건을 제거하면 어떻게 되는지 확인하세요
```

### 5. 웹 플랫폼 활용
```sh
cd web && npm install && npm run dev
```
- **Visualizations**: 각 메커니즘의 동작을 애니메이션으로 확인
- **Simulator**: 에이전트 루프를 단계별로 시뮬레이션
- **Diff**: 세션 간 코드 변경 사항 시각적 비교
- **Timeline**: 전체 학습 경로 한눈에 보기

---

## 주차별 학습 계획 (예시)

| 주차 | 세션 | 집중 포인트 |
|------|------|-------------|
| 1주차 | s01, s02 | 루프의 본질, 도구 디스패치 패턴 완전 이해 |
| 2주차 | s03, s04, s05, s06 | 계획, 위임, 지식 관리 전략 |
| 3주차 | s07, s08 | 영속성과 비동기 처리 |
| 4주차 | s09, s10, s11, s12 | 멀티에이전트 협업 아키텍처 |
| 5주차 | s_full.py + 개인 프로젝트 | 배운 패턴으로 나만의 에이전트 구현 |

---

## 학습 완료 후 체크리스트

- [ ] `agent_loop` 함수를 보지 않고 직접 작성할 수 있다
- [ ] 새 도구를 TOOL_HANDLERS에 추가하는 방법을 안다
- [ ] 서브에이전트를 언제 사용해야 하는지 판단할 수 있다
- [ ] 컨텍스트 압축이 필요한 시점을 식별할 수 있다
- [ ] 파일 기반 태스크 시스템을 직접 구현할 수 있다
- [ ] 멀티에이전트 팀의 통신 프로토콜을 설계할 수 있다
- [ ] `s_full.py`를 읽고 각 메커니즘이 어떻게 통합되었는지 설명할 수 있다
