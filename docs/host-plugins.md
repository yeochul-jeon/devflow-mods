# Orca·Paseo 플러그인으로 옮길 수 있는가 (조사)

devflow-mods 의 기능을 Orca 나 Paseo 의 플러그인으로 옮길 수 있는지 조사한 결과입니다. 조사일 2026-12-24, Orca 1.4.320, Paseo 0.22.3 기준입니다. **플러그인을 만들어 돌려 보지는 않았습니다.** 문서, 설치본, 기존 대화 기록만 확인했습니다.

## 결론

- 모드를 플러그인으로 완전히 대체할 수는 없습니다. 두 앱의 플러그인 API 에 대응하는 기능이 없는 훅이 있습니다.
- 모드가 규칙과 기록을 맡고 플러그인이 화면을 맡는 구조는 가능합니다.
- 채팅 화면을 바꿀 수 있는 범위는 Paseo 가 넓고 Orca 가 좁습니다.

## 쓰려는 구성

채팅창을 리더 세션으로, 터미널을 서브 세션으로 씁니다. 주로 Orca 를, 보조로 Paseo 를 씁니다. 채팅창은 마크다운과 그림을 읽기 좋지만, 모드가 그리는 터미널 화면은 채팅창에서 쓸 수 없는 것으로 보입니다(아래 "확인하지 못한 것").

## 채팅에서 이미 되는 것

| 항목 | Orca 채팅 | Paseo 채팅 |
|---|---|---|
| work-plan 규칙과 보고 | 됨 | 됨 |
| plain-terms 규칙 | 됨 | 됨 |
| team-board 기록 파일(`~/.claude/team-board`) | 남음 | 남음 |
| look-back 기록 | 안 남음 | 안 남음 |
| 답변 안에 HTML 표시 | 기본 기능(`orca-chat-visuals` 스킬) | 플러그인으로 가능 |

## 새로 개발할 때의 판정

| 기능 | Orca 채팅 | Paseo 채팅 |
|---|---|---|
| 결정을 그림·표로 설명 | 가능: 스킬이 답변 안에 HTML 표시 | 가능: 대화 안 전용 카드(`addTimelineRenderer`, `HtmlFrame`) |
| 흐름 그림, 쉬운 설명, 학습지 | 가능: 같은 방식 | 가능: 카드나 패널 |
| 전체 세션 상황판 | 가능: 오른쪽 패널만 | 가능: 패널, 사이드바, 입력창 위(`addComposerPillItem`) |
| 기간별 돌아보기 | 가능: 오른쪽 패널 | 가능: 패널 |
| 다음 요청 제안 | 일부: 패널에서 누르면 바로 전송(`orca agent send`) | 가능: 입력창에 채워 넣기(`setPrompt`) |
| 초안 다듬기 | 일부: 패널에 따로 쓰고 전송 | 가능: 입력창 버튼(`addComposerItem`) |
| 결정 카드 바로 위 설명 | 불가 | 가능(`addChatFooterItem`) |
| 붙인 이미지 미리보기 | 불가 | 불가: 앱이 붙인 이미지를 플러그인에 주지 않음 |

결정 설명은 새로 만들기 전에 기존 것을 먼저 봅니다. team-board 의 `/board` 결정 카드에는 `12살`·`ASD-STE100` 탭이 있어 왜 지금 정하는지와 선택지별 결과를 설명합니다. 설명을 요청하는 글(`team-board/hooks/board.ts` 의 `explainPrompt`)은 화면과 분리된 함수라 패널에서도 다시 쓸 수 있습니다. 다만 작업 전체의 목표는 담지 않습니다.

## 새로 개발해도 안 되는 것

- **요청마다 규칙 넣기(둘 다):** Paseo 는 에이전트를 열 때만 지침을 넣습니다(`agent.open.before`). Orca 의 `agent.prompt.before` 는 사람이 직접 친 요청에는 실행되지 않습니다.
- **작업 중인 Claude 에게 도구 결과로 알리기(둘 다):** Orca 의 `agent.tool.after` 는 보기만 하고, Paseo 에는 도구 호출 훅이 없습니다. 대신 작업 중인 대화에 메시지를 보내는 방법은 있습니다(Orca 채팅 `orca agent send --now`, Paseo SDK `send`). 같은 효과가 나는지는 확인하지 못했습니다.
- **채팅 화면과 입력창에 버튼·카드 추가(Orca):** 플러그인 API 에 채팅용 항목이 없습니다.
- **보내기 직전에 초안 자동으로 고치기(Paseo):** 보내기 전에 끼어드는 훅이 없습니다.
- **도구 실행 막기:** Orca 는 로컬 터미널의 Claude Code 만 됩니다(`agent.tool.before`). Paseo 는 승인 요청이 뜰 때만 개입합니다.

모드 6개(team-board, draw, eli12, look-back, next-steps, prompt-coach)는 `$.model.complete` 로 Haiku 를 부릅니다. 두 플러그인 API 에서 이에 해당하는 호출은 찾지 못했습니다. 별도 에이전트로 대신하면 토큰이 더 들 수 있습니다(미측정).

## 조사 중 발견한 문제

- **look-back:** `isInteractive` 가 참일 때만 기록합니다(`look-back/hooks/register.tsx`). 최근 10일 세션을 세어 보니 터미널은 207개 중 162개가 기록됐고, Orca 채팅 9개와 Paseo 채팅 15개는 하나도 없었습니다(봇 대화 제외). 이 조건 때문으로 추정합니다.
- **team-board 결정 대기 알림:** 같은 조건을 써서 채팅에서는 울리지 않을 것으로 추정합니다.
- **next-steps:** 코드에 채팅인지 확인하는 조건이 없어, 일정 길이가 넘는 답변마다 Haiku 를 부릅니다. 채팅에서 제안이 안 보인다면 토큰만 씁니다. 채팅에서 실제로 부르는지는 확인하지 못했습니다.

## 확인하지 못한 것

- 모드 화면이나 `/board` 가 두 채팅에서 조금이라도 보이는지
- Orca 플러그인이 실제로 `~/.claude/team-board` 를 읽고 `orca` 명령을 실행하는지. 문서상 사용자 계정 권한으로 도는 Node 프로세스이지만, 실행하려면 승인이 필요해 돌려 보지 않았습니다.
- Orca 플러그인의 `contributes.mcpServers` 가 채팅에도 적용되는지
- Orca 채팅에서 답변 안 HTML 이 질문 창보다 먼저 보이는지

## 근거

- Orca: `orca skills get orca-plugin-authoring` 과 그 참고 문서, `orca plugin types` 가 만든 형식 정의
- Paseo: <https://paseo.sh/docs/reference/plugins.md>, <https://paseo.sh/docs/reference/sdk.md>. 문서가 설치본보다 앞설 수 있으니 개발 전에 필요한 버전을 다시 확인하세요.
- 대화 기록: Orca 채팅은 `~/.claude/projects` 기록의 `entrypoint` 값(`orca`)으로 찾았습니다. Paseo 채팅의 값(`sdk-cli`)은 다른 도구도 쓰므로 `~/.paseo/agents` 의 세션 번호와 맞춰 골랐습니다.
