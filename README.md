# Every Idea · 대화 속에서 놓친 아이디어 찾기

`/ei`를 치면 물어본 뒤 최근 14일 대화를 찾아, 놓친 아이디어 최대 3개와 먼저 해볼 것 하나를 알려 줍니다. 대화 검색이 없는 AI에서는 직접 적은 메모로 합니다. 무료이며 문서만으로 동작합니다. 스프린트 두 번을 비교할 때는 `/ei sprint`로 최근 28일 메모까지 씁니다.

Type `/ei`. EI asks first, then looks through your last 14 days of chats and shows up to three ideas you passed over and one to try first. Where the AI cannot search past chats, it works from notes you type. Free, instructions only. To compare two sprints, use `/ei sprint` with dated notes from the last 28 days.

## EI의 철학 · The idea behind EI

AI가 내 대신 생각하는 것보다, 내가 이미 품고 있었지만 놓친 생각을 함께 발견하는 것이 더 중요하다고 생각합니다. 일상 속 고민과 스쳐 지나간 아이디어를 다시 살펴보면, 그것이 내 경험에서 나온 생각이기에 더 깊이 공감하고 해결 방법도 고민하게 됩니다.

EI는 그런 생각을 찾아 연결하고, 질문과 작은 실험을 통해 더 발전시킬 수 있도록 돕습니다. 사람은 자신의 판단과 사고력을 키우고, AI는 사람이 제공한 맥락과 피드백을 바탕으로 더 적절한 도움을 줄 수 있습니다. 서로 생각을 주고받으며 발전하는 것이 EI의 목표입니다. 최종 판단과 선택은 사람에게 있습니다.

We believe AI is most helpful when it helps people rediscover their own overlooked thoughts, rather than thinking on their behalf. Ideas rooted in personal experience are easier to relate to, reflect on, and develop. EI helps uncover and connect those ideas through questions and small experiments. People strengthen their own judgment, while AI can offer more relevant assistance from the context and feedback they choose to share. The goal is to develop ideas together, with people retaining the final say.

## 3분 설치 · 쓰는 AI를 고르세요

| 쓰는 AI | 설치 | 첫 실행 |
|---|---|---|
| **아무 AI 채팅** (ChatGPT, Gemini, Grok, DeepSeek 등, 휴대폰 포함) | 설치 없음. [채팅용 지침](https://raw.githubusercontent.com/shinchuljin77/every-idea-retrospectives/main/chat/ei.ko.txt)을 전부 복사해 새 대화에 붙여넣기 | `예시` |
| **Claude 앱** (웹·데스크톱) | [ei.zip](https://github.com/shinchuljin77/every-idea-retrospectives/raw/main/download/ei.zip)을 받아 풀지 않고 업로드 ([메뉴 위치](#claude-앱에-올리기)) | `EI 예시` |
| **Claude Code** | `ei` 폴더를 `~/.claude/skills/`에 복사 | `/ei demo` |
| **Codex** | `ei` 폴더를 `~/.agents/skills/`에 복사 | `$ei demo` |
| **Gemini CLI · Cursor · GitHub Copilot CLI · Grok Build** | `ei` 폴더를 `~/.agents/skills/`에 복사 | `ei 스킬로 EI 예시 보여줘` |

`ei` 폴더는 [ei.zip](https://github.com/shinchuljin77/every-idea-retrospectives/raw/main/download/ei.zip)을 풀면 나옵니다. `skills` 폴더가 없으면 먼저 만드세요. 폴더 없이 복사하면 파일이 엉뚱한 곳에 들어갈 수 있습니다. 복사한 뒤 최종 경로가 `skills/ei/SKILL.md`인지 확인하세요. 다르면 `skills` 안에 `ei` 폴더를 만들어 파일 3개를 옮기세요. 그다음 **새 대화**를 여세요. Windows에서 `~`는 내 사용자 폴더입니다. 파일 탐색기 주소창에 `%USERPROFILE%`를 입력하면 열립니다. 이미 `ei`라는 스킬이 있으면 덮어쓰지 말고 먼저 다른 곳으로 옮기세요.

어느 방법이든 잘 안 되면 첫 줄의 채팅용 지침을 쓰세요. 스킬 기능이 없는 AI에서도 쓸 수 있습니다.

**예시를 봤다면** `/ei`(채팅용 지침은 붙여넣은 뒤 나오는 안내)에서 **1. 네, 찾아 주세요**를 고르세요. 이 질문은 AI가 지난 대화를 검색할 수 있을 때만 나옵니다. 앱, 요금제, 설정에 따라 다릅니다. 안 나오면 내 이야기를 **날짜와 함께** 적으세요. 날짜가 없는 일은 분석하지 않습니다.

> 어제 열쇠를 찾느라 10분 늦었어. 오늘은 장보기 목록을 집에 두고 왔어.

**스프린트 두 번을 비교하려면** `/ei sprint`(Claude 앱은 `EI 스프린트 비교`, Codex는 `$ei sprint`, 채팅용 지침은 `스프린트 비교`)를 친 뒤 최근 28일 안의 메모를 스프린트별로 날짜와 함께 적으세요. 요일 대신 날짜나 ‘N일 전’으로 적으세요. 지난 대화 검색은 14일까지만이라 그 전 메모는 직접 적어야 합니다.

> 지난 스프린트 20일 전: 테스트 서버를 기다리느라 하루 늦었어.<br>
> 이번 스프린트 6일 전: 또 테스트 서버를 반나절 기다렸어. 스프린트 시작 때 미리 예약하면 어떨까?

### Claude 앱에 올리기

1. **Settings → Capabilities**에서 **Code execution and file creation**을 켭니다. 새 화면에서는 **Create and edit files**로 표시됩니다.
2. 사이드바의 **Plugins → Add → Upload plugin**에서 `ei.zip`을 고릅니다. 사이드바에 **Customize**가 보이면 **Customize → Skills → + → Create skill → Upload a skill**입니다.
3. 새 대화에서 `EI 예시`라고 적습니다.

회사·팀 계정은 관리자가 스킬을 허용해야 합니다. 휴대폰 앱에서 직접 올릴 수 있는지는 공식 안내에 없어 확인하지 못했습니다. ChatGPT에도 스킬 업로드가 있지만 요금제와 앱에 따라 다르므로 채팅용 지침을 권합니다.

## Install in 3 minutes

| Your AI | Install | First run |
|---|---|---|
| **Any AI chat** (ChatGPT, Gemini, Grok, DeepSeek and others, phones included) | Nothing to install. Copy all of the [chat prompt](https://raw.githubusercontent.com/shinchuljin77/every-idea-retrospectives/main/chat/ei.en.txt) into a new chat | `demo` |
| **Claude app** (web, desktop) | Download [ei.zip](https://github.com/shinchuljin77/every-idea-retrospectives/raw/main/download/ei.zip), keep it zipped and upload it | `EI demo` |
| **Claude Code** | Copy the `ei` folder into `~/.claude/skills/` | `/ei demo` |
| **Codex** | Copy the `ei` folder into `~/.agents/skills/` | `$ei demo` |
| **Gemini CLI, Cursor, GitHub Copilot CLI, Grok Build** | Copy the `ei` folder into `~/.agents/skills/` | `Use the ei skill to show the EI demo` |

Extract [ei.zip](https://github.com/shinchuljin77/every-idea-retrospectives/raw/main/download/ei.zip) to get the `ei` folder. Create the `skills` folder first if it does not exist, or the files can land in the wrong place. The final path must end in `skills/ei/SKILL.md`. If the path is different, create an `ei` folder inside `skills` and move the three files there. Then start a **new session**. On Windows `~` is your user folder. Type `%USERPROFILE%` in the File Explorer address bar to open it. If a skill named `ei` already exists, move it elsewhere first instead of overwriting it.

**Claude app upload.** Turn on **Code execution and file creation** (or **Create and edit files**) under **Settings → Capabilities**. Then use **Plugins → Add → Upload plugin**, or **Customize → Skills → + → Create skill → Upload a skill** if your sidebar shows Customize. Work accounts may need an owner to allow skills. Uploading from the phone app is unconfirmed. ChatGPT skill uploads depend on your plan and app, so the chat prompt is the safer start there.

**Then type `/ei` and choose 1 to search recent chats.** The question appears only if your AI can search past chats, which depends on the app, plan and settings. Otherwise add your own notes with dates. Undated notes are not analyzed. Example: “Yesterday I was 10 minutes late looking for my keys.”

<sub>Menus and folders checked 2026-12-24 against vendor documentation or published guides: [Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude) · [Codex and ChatGPT](https://learn.chatgpt.com/docs/build-skills.md) · [Gemini CLI](https://github.com/google-gemini/gemini-cli/blob/main/docs/cli/skills.md) · [Cursor](https://cursor.com/docs/skills.md) · [GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills) · [Grok Build](https://github.com/xai-org/grok-build/blob/main/crates/codegen/xai-grok-pager/docs/user-guide/08-skills.md). Folder placement follows those pages. Each app was not individually tested.</sub>

## About · 소개

**EI Free 2.9.0** · Type `/ei` to search recent chats after you agree, or add dated, anonymous notes from the last 14 days, including today. To compare two sprints, type `/ei sprint` and paste dated notes from the last 28 days. Recover passing thoughts and connect ideas across conversations, even when nothing went wrong. The first reply is short. Type `more` to see every distinct idea and its check, then what happened and which idea to try first. A star highlights a promising difference within your notes only. Ask for details by ID.

**무심코 한 말에서 아이디어를 다시 찾습니다.** · `/ei`를 치고 지난 대화를 찾게 하거나, 오늘까지 14일 동안 있었던 일을 날짜와 함께 익명으로 적어 주세요. 첫 답은 짧고, ‘더 보기’라고 하면 전체 목록이 나옵니다. 전체 목록에서는 각 아이디어에 비교 조건, 확인할 변화, 성공과 중단 기준을 붙입니다. 회고에서 반복 횟수와 실제 영향을 살펴 먼저 시험할 후보와 이유를 알려 줍니다.

불편한 일이 없어도 됩니다. 스쳐 간 제안이나 보류했던 생각을 다시 찾고, 서로 다른 대화에서 연결할 만한 단서가 있으면 새로운 활용법을 제안합니다. 내 생각과 AI의 가설은 출처를 붙여 구분합니다. 같은 제안은 근거를 모아 한 번만 보여 주고, 같은 불편의 다른 해결책은 각각 남깁니다. ★는 내 기록에서 기존 방식과 다른 점이 뚜렷한 후보입니다. 시장 독창성은 확인하지 않습니다. 긴 목록은 ‘이어하기’, 자세한 설명은 ‘2번 자세히’처럼 요청하세요.

**Chat handoff** · Copy the short recap after a full review or experiment plan to resume later. No automatic file saving.

**이어하기** · 회고나 실험 계획이 끝날 때 큰 단락별로 요약을 한 번 표시합니다. 필요하면 직접 복사하세요. 파일에 자동 저장되지 않습니다.

**New in 2.9 · 2.9에서 바뀐 점** · The window is now 14 days instead of seven, for typed notes and for past-chat search. 기본 기간을 7일에서 14일로 늘렸습니다(직접 적은 메모와 지난 대화 검색 모두). `/ei sprint` compares two sprints from dated notes of the last 28 days, so two back-to-back two-week sprints fit when the later one ends today or later. It shows what repeated, what improved or changed and what is new, then one thing to try next sprint. Past-chat search covers 14 days. `/ei sprint`(EI 스프린트 비교)로 최근 28일 안의 스프린트 두 번을 비교합니다. 반복된 것, 나아졌거나 달라진 것, 새로 생긴 것과 다음 스프린트에 해볼 것 하나를 알려 줍니다. 지난 대화 검색은 14일까지입니다.

**New in 2.8 · 2.8에서 바뀐 점** · `/ei` alone now offers to search your recent chats, and the first reply is cut to three ideas and one next step. `/ei`만 쳐도 지난 대화를 찾을지 묻고, 첫 답을 아이디어 3개와 할 일 하나로 줄였습니다.

**Changes in 2.2** · Free moved from one month to one rolling week. 2.9 widens it to 14 days. All seven commands remained (2.9 adds /ei sprint). Older, future and undated records are excluded from analysis. The original occurrence date matters, not the date of copying. The built-in fictional demo needs no dates. This is an instruction for the assistant, not tamper-proof access control. It reads past chats only after you agree, only for the last 14 days, and only where the assistant already has that feature. It does not reset weekly quotas, bill you or upgrade automatically. Existing copies retain their terms.

**2.2에서 바뀐 점** · 분석 기간을 한 달에서 일주일로 줄였습니다. 2.9에서 14일로 늘렸습니다. 명령 7개는 유지했습니다(2.9에서 /ei sprint 추가). 오래된 기록과 미래 기록은 분석하지 않고 날짜가 없거나 잘못된 기록은 따로 묻지 않고 제외 건수만 표시합니다. 복사한 날짜로는 기간이 바뀌지 않습니다. 가상 예시는 날짜 없이 실행됩니다. 이 기간은 AI 지침으로 적용되며 기술적 접근 통제는 아닙니다. 주간 이용 횟수 제한은 EI에 없으며 AI 서비스 자체 한도는 별도입니다. 한도에 도달하면 분석이 중단될 수 있습니다. 지난 대화는 동의한 뒤에만, 최근 14일 것만, AI에 그 기능이 있을 때만 읽습니다. EI가 자동으로 결제하거나 구독을 바꾸지 않습니다.

**Why I built Every Idea**

While taking part in South Korea’s **모두의 창업** entrepreneurship program, I reread my AI conversations and noticed how often I’d mentioned the same frustrations without acting on them. I started this independent project to revisit those problems and test ideas one at a time. The program’s name inspired **모두의 아이디어**, the Korean name for **Every Idea**.

**만든 계기**

‘모두의 창업’에 참여하면서 AI와 나눈 대화를 다시 읽다가, 같은 불편을 여러 번 이야기하고도 그냥 지나쳤다는 걸 발견했습니다. 그 문제들을 다시 찾아 하나씩 시험해 보려고 이 개인 프로젝트를 시작했고, ‘모두의 창업’에서 이름을 따 **‘모두의 아이디어’(Every Idea)**라고 지었습니다.

[Read the skill](ei/SKILL.md) · [Review cases](EXAMPLES.md) · [한국어](#한국어) · [Terms](ei/LICENSE.md)

**날짜 입력 예시** · 같은 날 발생한 일은 “아래 두 건은 모두 어제 발생했습니다”라고 한 번만 적어도 됩니다. 대화를 저장한 날짜는 사건 날짜가 아닙니다. 최근 기록이 한 건이면 그 한 건만 정리합니다. 기간 안에 해당하는 기록이 없으면 기간과 제외 건수 한 줄, 날짜를 적는 예시 한 줄만 표시합니다. 원본을 삭제하지 않습니다.

### 직접 해 보기

> /ei 사흘 전 식물 사진으로 성장 영상을 만들면 재미있겠다고 했어. 어제 음악 시간에는 장면마다 리듬을 다르게 붙였어.

**내가 꺼낸 생각** · 식물 사진을 시간순으로 엮어 성장 영상을 만든다.

**AI가 연결한 아이디어** · 잎이 펴지는 장면에 맞춰 리듬을 바꿔 본다. 영상과 음악 수업에서 각각 가져온 단서다. 같은 영상에 일정한 리듬과 변화하는 리듬을 붙여 어느 쪽에서 성장 시점이 더 잘 보이는지 비교한다. 리듬 때문에 변화가 오히려 덜 보인다면 보류한다.

### 불편을 발견한 경우

> /ei 어제 집에서 열쇠를 찾느라 10분 늦었고 오늘도 8분 늦었어. 현관에 열쇠함을 두면 어떨까? 오늘은 장보기 목록도 집에 두고 왔어. 휴대폰 메모를 써 볼까?

**먼저 시험할 후보 예시** · 열쇠함부터 권합니다. 두 번의 지각이 기록됐습니다. 비슷한 아침 외출 때 기존 방식과 열쇠함을 쓸 때의 찾는 시간을 비교합니다. 시간이 줄면 개선 신호로 보고, 출입에 방해되면 중단합니다. 장보기 메모도 목록에 남깁니다. 비슷한 장보기에서 목록을 빠뜨리는 일이 줄어드는지 확인하고, 매장에서 메모를 열 수 없으면 보류합니다. 모두 제안이며 시험 결과는 아직 없습니다.

## Before sharing notes · 입력 전 확인

Past-chat search can surface private details. EI is told to leave them out, but that is an instruction, not a guarantee. Choose 2 and type notes if you prefer. · 지난 대화를 찾으면 사적인 내용이 섞일 수 있습니다. EI는 그 부분을 빼도록 지시받지만 보장은 아닙니다. 걱정되면 2번을 골라 직접 적으세요.

Use a made-up example first. Replace names with roles, exact dates with relative periods, and customer details with counts. Do this **before** sending anything to the assistant. These instructions cannot remove material already sent to a provider. If a copy asks for your password, payment or a complete chat export, stop.

먼저 가상 예시를 써 보세요. 이름은 역할로, 날짜는 상대적인 기간으로, 고객 정보는 건수로 바꾼 뒤 입력하세요. 이미 AI 서비스에 전송한 내용은 이 지침으로 회수할 수 없습니다. 비밀번호, 결제, 대화 전체 내보내기를 요구하는 사본은 사용을 중단하세요.

## Try it

In an assistant that supports skills, load the [ei directory](ei/) and type **/EI demo**. The demo uses two fictional sprints. Or use this example after loading the skill.

> /EI  
> Goal: reduce review delays without shifting work to QA.  
> A. 5 days ago, the reviewer waited a day for a test account.<br>
> B. Yesterday, QA waited three hours for a test account.  
> Today, a different team cut deployment time with a build cache.

Possible first idea: add a test-account readiness check before review handoff. This is a proposal only. Two incidents suggest an access bottleneck. The build cache result is unrelated. Keep adoption on hold. Measure how long access takes. If your team proposes requesting accounts at planning time, provide that change explicitly. Then compare similar tasks and check whether QA spends more time on setup.

The same commands work in the chat prompt. There you can type `sprint`, `kit 1`, `field-check` or `revive` without a prefix. 채팅용 지침에서는 `스프린트 비교`, `실험 1`, `현장점검`, `재검토`라고만 적어도 됩니다. 끊긴 답은 `계속`이라고 적으세요.

| Request | What you get |
| --- | --- |
| /ei | Asks to search recent chats, then up to three ideas and one to try first |
| /ei sprint · EI 스프린트 비교 | Compares two sprints from dated notes of the last 28 days, then one thing to try next sprint |
| more · 더 보기 | Every idea, problem, check and priority |
| /EI summary | Observations and gaps, without ranking |
| /EI field-check | A hidden assumption and a test that could disprove it |
| Every Idea kit 1 | A measurement card for idea 1 in the latest reply, or problem 1 if there is none, plus a trial if you supply a change. After `/ei sprint`, it measures the Try next sprint change |
| Every Idea revive | The old blocker and evidence needed to reconsider |
| /EI help | Commands and an example |

No scripts, dependencies or accounts beyond your chosen assistant are required. The skill is a set of instructions, not an access control mechanism. Only submit anonymized notes you are allowed to share. Your assistant's data policies, limits and charges still apply. Results depend on the model. A human must check sources and decide whether to act.

## 한국어

회고 기록에서 반복된 문제와 확인할 지표를 정리합니다. 같은 사건의 여러 보고는 한 번만 세고, 다른 작업의 성공 사례는 채택 근거에서 제외합니다.

설치는 [3분 설치](#3분-설치--쓰는-ai를-고르세요)를 보세요. **EI 회고**, **EI 현장점검**, **EI 실험 1**, **EI 재검토**도 사용할 수 있습니다. 이름과 민감한 정보를 지운 메모만 사용하세요. 결과는 사람이 확인해야 합니다.

## Scope and terms

**EI Free** is free to use and modify for your own use. A separate paid EI Pro is planned. There is no automatic upgrade or charge. Earlier copies keep their original terms. See the [Free license](ei/LICENSE.md).

**EI 무료판**은 무료로 사용하고 자신이 쓸 사본을 수정할 수 있습니다. 유료판 EI Pro는 별도로 출시할 계획이며 자동 전환이나 자동 청구는 없습니다. 기존 사본에는 당시의 조건이 유지됩니다. [무료판 사용 조건](ei/LICENSE.md)을 확인하세요.

This is the maintainer's public retrospective edition of Every Idea 2.9.0. It uses supplied notes from the last 14 days (28 days when comparing two sprints) and, after you agree, the assistant's own past-chat search for the last 14 days. It omits history import tools, scoring automation and prototype execution. It does not claim validated business outcomes. Free to use and modify locally under the [custom terms](ei/LICENSE.md). Separate redistribution or sale requires permission. [Origin and changes](ei/NOTICE.md).

## Verify EI Free · 공식 배포본 확인

Start at **[shinchuljin77/every-idea-retrospectives](https://github.com/shinchuljin77/every-idea-retrospectives)**. Check the owner and repository name in the address bar. This edition contains five Markdown files including this README, two chat prompts, `ei.zip` (a zipped copy of the `ei` folder) and `.gitattributes`, which only fixes line endings. It requires no installer, payment, password or API key. A fork or modified copy is not an official release merely because it carries these notices. Independent implementations and permitted forks remain welcome.

**공식 주소를 먼저 확인하세요.** 주소창에서 소유자와 저장소 이름을 대조하세요. 무료판은 이 설명서를 포함한 문서 5개, 채팅용 지침 2개, `ei` 폴더를 묶은 `ei.zip`, 줄바꿈 설정 파일 `.gitattributes`로 구성됩니다. 별도 설치 프로그램, 결제, 비밀번호나 API 키를 요구하지 않습니다. 출처 문구를 복사한 사본이 공식판임을 보장하지 않습니다. 허용된 포크와 독자 개발은 존중합니다.

[Fixed source for the files below · 아래 파일의 기준본](https://github.com/shinchuljin77/every-idea-retrospectives/tree/1cb1dde3823a517b5abb300ae3c2b737437367d9) · [Report suspected impersonation · 사칭 의심 제보](https://github.com/shinchuljin77/every-idea-retrospectives/issues)

Compare the extracted files from GitHub's **Download ZIP** before editing. In PowerShell, run the following from the extracted folder. Compare against the official repository, not a checksum supplied by a third party. A match confirms file content only. These files have no separate creator signature.

GitHub에서 받은 ZIP을 풀고 수정하기 전에 해당 폴더의 PowerShell에서 아래 명령을 실행하세요. 공식 저장소의 값과 다르면 사용을 멈추고 원본을 다시 확인하세요. 줄바꿈 변환으로도 값이 달라집니다. 검증값은 파일 일치 여부만 보여 줍니다. 제작자의 별도 전자서명은 없습니다. 공개 제보에는 공개 주소만 적고 개인 기록이나 유료 파일은 올리지 마세요.

~~~powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\.gitattributes, .\EXAMPLES.md, .\ei\LICENSE.md, .\ei\NOTICE.md, .\ei\SKILL.md, .\chat\ei.ko.txt, .\chat\ei.en.txt, .\download\ei.zip | Format-List Path,Hash
~~~

| File | SHA-256 |
|---|---|
| .gitattributes | 920c8b8cfbdd93e20aa7bb9b18f251bfffddb0f93ad2c843f8a691bc55d935eb |
| EXAMPLES.md | 18ee65ca6959b8da76c895e1f941306b7776fa27f75ddc350430d3cb7012f0d3 |
| ei/LICENSE.md | e7f06e6fd04bb3bd88d1a5f51127c57bcf4194d871105a824ddc7f58b1c31352 |
| ei/NOTICE.md | 7e99dae82eb7d5121d76abab0cefaa1c2b6c88b8309623088bfdea4803307d91 |
| ei/SKILL.md | 652177ba7f3cb944d3377fd6ab5d31492c23a4a99ea4968ef4a77acb517a9581 |
| chat/ei.ko.txt | e376363a7c8fcb5240bf92c3a648277d34362b912e90b27a3a5fd4643e7714c5 |
| chat/ei.en.txt | 655d35d0896753690d287d6e08e3079831d4b1b3fc18c90f3839844e7e385f14 |
| download/ei.zip | cf178f15c7ea8c00a4519001de5158b0c15d8fd304b5ccc02a5a3a909f427e05 |
