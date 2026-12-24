# Every Idea · 대화 속에서 놓친 아이디어 찾기

**EI Free 2.7** · Type `/ei` with dated, anonymous notes from the last seven days, including today. Recover passing thoughts and connect ideas across conversations, even when nothing went wrong. See every distinct idea and its check, then review what happened and which idea to try first. A star highlights a promising difference within your notes only. Ask for details by ID.

**무심코 한 말에서 아이디어를 다시 찾습니다.** · `/ei`와 함께 오늘까지 7일 동안 있었던 일을 날짜와 함께 익명으로 적어 주세요. 각 아이디어에 비교 조건, 확인할 변화, 성공과 중단 기준을 붙입니다. 회고에서 반복 횟수와 실제 영향을 살펴 먼저 시험할 후보와 이유를 알려 줍니다.

불편한 일이 없어도 됩니다. 스쳐 간 제안이나 보류했던 생각을 다시 찾고, 서로 다른 대화에서 연결할 만한 단서가 있으면 새로운 활용법을 제안합니다. 내 생각과 AI의 가설은 출처를 붙여 구분합니다. 같은 제안은 근거를 모아 한 번만 보여 주고, 같은 불편의 다른 해결책은 각각 남깁니다. ★는 내 기록에서 기존 방식과 다른 점이 뚜렷한 후보입니다. 시장 독창성은 확인하지 않습니다. 긴 목록은 ‘이어하기’, 자세한 설명은 ‘I2 자세히’처럼 요청하세요.

## 3분 설치 · 3-minute setup

Choose one assistant. Inspect [SKILL.md](ei/SKILL.md) and [terms](ei/LICENSE.md) first. 모든 AI용으로 같은 공개 **ei** 폴더 하나를 사용합니다. 기존 EI가 있다면 덮어쓰지 말고 별도 시험 환경에서 확인하세요.

### Claude Code

1. [EI ZIP 다운로드 · Download EI ZIP](EI-Free-2.7-Claude.zip?raw=true) and extract the `ei` folder. ZIP을 풀어 `ei` 폴더를 준비합니다.
2. Copy it to `~/.claude/skills/ei` (Windows: `%USERPROFILE%\.claude\skills\ei`). 폴더 안에 `SKILL.md`가 있는지 확인합니다.
3. Start a new session and enter `/ei demo` (or `/ei` with dated notes). 새 세션에서 `/ei demo`로 가상 예시를 확인합니다.

[Claude Code Skills · 공식 안내](https://code.claude.com/docs/en/skills)

### Claude app · 웹 / 모바일

1. [Claude용 ZIP 다운로드 · Download Claude ZIP](EI-Free-2.7-Claude.zip?raw=true). Upload the ZIP as-is; 압축을 풀지 않습니다.
2. On Claude web, enable **Code execution and file creation** (also called **Create and edit files**) in Settings → Capabilities. Open Plugins → Add → Upload plugin, choose the ZIP and enable it under Your plugins; in the legacy layout use Customize → Skills → + → + Create skill → Upload a skill, then enable it. 웹 설정 → 기능에서 코드 실행 및 파일 생성(또는 파일 생성 및 편집)을 켜세요. Plugins → Add → Upload plugin에서 ZIP을 올리고 Your plugins에서 활성화합니다. 이전 메뉴는 Customize → Skills → + → + Create skill → Upload a skill입니다.
3. Open a new chat and type **EI 예시** or **EI demo**. 새 대화에서 실행합니다. Mobile: use the same account; direct mobile ZIP upload and cross-device availability are unverified, so register on the web first and check whether it appears on your phone. 모바일 앱에서 직접 ZIP 등록 및 기기 간 활성화는 미확인입니다.

[Claude app Skills · 공식 안내](https://support.claude.com/en/articles/12512180-use-skills-in-claude) · [ZIP packaging · ZIP 규격](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills). Official guidance covers individual Free, Pro, Max and Ultra with the relevant capability enabled; managed accounts may impose restrictions. Claude Free도 해당 기능이 활성화된 경우 공식 안내에 포함됩니다. 메뉴와 이용 한도는 계정별로 다를 수 있습니다.

### Codex

1. [EI ZIP 다운로드 · Download EI ZIP](EI-Free-2.7-Claude.zip?raw=true) and extract the `ei` folder. ZIP을 풀어 `ei` 폴더를 준비합니다.
2. Copy it into your project's `.agents/skills/ei`; confirm `.agents/skills/ei/SKILL.md`. 프로젝트 폴더 안의 해당 경로에 복사합니다.
3. Start a new Codex session in that project and type `$ei demo` (select the ei skill through `/skills` if needed). 새 세션에서 `$ei demo`로 확인합니다.

[Codex skills · 공식 안내](https://learn.chatgpt.com/docs/build-skills)

### Other assistants · 다른 AI

The source follows the open [Agent Skills format](https://agentskills.io/specification), not a provider-specific plugin. The table describes documented host support, not successful EI runtime tests. Keep the same `ei/SKILL.md`, `LICENSE.md` and `NOTICE.md` intact. 아래는 공식 문서 기준이며 EI 실제 호출 시험이나 모바일 설치 성공을 뜻하지 않습니다.

| Assistant · AI | Native skill path / mode · 등록 방법 | How to try / status · 사용법 |
|---|---|---|
| [Gemini CLI](https://github.com/google-gemini/gemini-cli/blob/main/docs/cli/using-agent-skills.md) | User `~/.gemini/skills/ei` or `~/.agents/skills/ei`; project `.gemini/skills/ei` or `.agents/skills/ei` | New session → `/skills list` (refresh `/skills reload` if needed) → ask for Every Idea demo; approve activation if prompted. `/ei` 미보장. |
| [Grok Build](https://github.com/xai-org/grok-build/blob/main/crates/codegen/xai-grok-pager/docs/user-guide/08-skills.md) | `~/.grok/skills/ei` or project `.grok/skills/ei` / `.agents/skills/ei` | Check `/skills` or `grok inspect`; try `/ei demo` only when the discovered skill supports that command. Collisions and older versions may differ. Grok 채팅 앱 등록 미확인. |
| [Qwen Code](https://qwenlm.github.io/qwen-code-docs/en/users/features/skills/) | `~/.qwen/skills/ei` / `~/.agents/skills/ei` or project `.qwen/skills/ei` / `.agents/skills/ei` | New session; ask to use ei for the fictional demo. Exact slash alias, collisions and Qwen 채팅 앱 등록 미확인. |
| [Kimi Code](https://www.kimi.com/code/docs/en/kimi-code-cli/customization/skills) | `~/.kimi-code/skills/ei` (default) / `~/.agents/skills/ei` or project `.kimi-code/skills/ei` / `.agents/skills/ei` | New session; try `/skill:ei demo` via the documented command pattern. Kimi 채팅 앱 등록 미확인. |
| [DeepSeek](https://api-docs.deepseek.com/news/news250115/) | No documented native skill installation confirmed. · 설치 미확인 | Chat fallback below; no registered slash command claimed. 채팅 지침 방식만 안내. |

**Chat fallback · 스킬 등록 기능이 없는 AI:** In a new chat, paste the complete [SKILL.md](ei/SKILL.md) as instructions you want the assistant to follow, then try **EI 예시** with fictional notes. 새 채팅에 SKILL.md 전체 내용을 지침으로 넣고 **EI 예시**를 입력해 보세요. This is a one-chat prompt, not installation or future-session registration; typing /ei alone is not guaranteed to load it. 실제 등록·영구 저장·자동 작동을 보장하지 않습니다. Do not paste personal notes or passwords. EI itself does not automatically call another service or model.

### Korean AI services · 국내 AI

These are additional **text-prompt candidates**, not installed EI integrations. Nine example names are listed, including related or revamped services; they are not nine separately verified products. 서로 연관된 서비스 등을 포함한 예시 명칭 9개이며 별개의 독립 제품 9개를 검증했다는 뜻이 아닙니다. The same fully reviewed public SKILL.md is used. Native Agent Skills installation and EI runtime behavior are **unverified for every row**. 아래 모든 항목은 공통 지침을 활용할 수 있는 후보이며, 네이티브 스킬 등록·실제 EI 동작은 아직 검증하지 않았습니다.

| Korean service · 국내 AI | Where to try (if you already have access) · 이용 가능한 경우 |
|---|---|
| Upstage **Solar Pro** ([model catalog](https://console.upstage.ai/docs/models/history), [Playground](https://console.upstage.ai/playground/chat)) | In an available chat, use the shared text instructions. 콘솔/Playground 이용료가 발생할 수 있어 별도 가입이나 API 이용은 필요하지 않습니다. |
| NAVER **HyperCLOVA X** ([CLOVA Studio](https://guide.ncloud-docs.com/docs/en/clovastudio-playground01)) | Use an available system-prompt editor or chat. CLOVA Studio의 Skill Trainer는 EI의 Agent Skills 표준 등록 방식과 다릅니다. 기존 [CLOVA X 소비자 서비스는 종료](https://clova-x.naver.com/)되었습니다. Studio/API 과금에 유의하세요. |
| LG AI Research **ChatEXAONE** ([official product](https://showroom.exaone.ai/en/solutions?tab=chatexaone)) | If your authorized workspace accepts long text prompts, try the shared instructions. 접근 권한이 있는 채팅에서만 사용해 보세요. |
| Kakao **Kanana** ([web/app announcement](https://www.kakaocorp.com/page/detail/11809)) / **톡톡박사** ([official launch](https://www.kakaocorp.com/page/detail/12228)) | Use a private AI chat that accepts the full text, not a public or group chat. 본인 AI 채팅에서만 시도하고 카카오톡 친구 대화에 붙이지 마세요. |
| SKT **에이닷** ([official](https://news.sktelecom.com/227226)) / **에이닷올** ([official](https://news.sktelecom.com/233980)) | A.Dot and A.ll are related SKT offerings. Try only a private text-chat interface, not telephone, SMS automation or task execution. 에이닷과 에이닷올은 관련 서비스이며, 긴 지침 입력이 가능한 개인 대화에서만 시도하세요. |
| KT **이음큐브** ([official](https://ax.kt.com/eeumcube)) | Use an available private text-chat interface, not TV/telephone or automated services. 웹/앱의 개인 텍스트 대화에 한합니다. |
| **뤼튼 (Wrtn)** ([official chat help](https://help.wrtn.ai/chat_qna)) | Use ordinary private chat if it accepts the full instructions. 개인 텍스트 채팅을 사용하세요. |

**Any other text AI · 국내외 다른 텍스트 AI 공통 방법**

1. Open the public [SKILL.md](ei/SKILL.md). Download, inspect, and copy its full text (UTF-8). 공개 파일 전체를 열어 확인하고 복사합니다.
2. In a new private chat, paste it as instructions, or import that same file into a documented user-instructions feature if available. Ask the AI to apply the supplied instructions to fictional examples only, without tools or external actions. 새 개인 대화에 지침으로 붙여넣거나 해당 서비스가 공식 지원하는 사용자 지침에 같은 파일을 가져오세요. 가상 예시만, 도구 사용이나 외부 행동 없이 적용하도록 요청하세요.
3. Enter **EI 예시** (or **EI demo**). If the host truncates the instructions, cannot follow them, or calls tools automatically, stop. Do not assume /ei registers anything. 지침이 잘리거나 준수하지 못하거나 자동 도구 호출이 일어나면 중단하세요. 일반 대화 방식은 등록이나 모든 서비스의 호환성을 보장하지 않습니다.

Use an existing service without additional charges if possible. Avoid paid consoles, paid APIs, account signup, and data export merely to test EI. EI is free; provider fees, data policies and limits are separate. 가능하면 이미 이용 중인 서비스에서 추가 비용 없이 가상 예시로 먼저 확인하세요. 유료 콘솔/API, 새 가입이나 대화 내보내기는 EI 시험에 필요하지 않습니다.


**Chat handoff** · Copy the short recap after a full review or experiment plan to resume later. No automatic file saving.

**이어하기** · 회고나 실험 계획이 끝날 때 큰 단락별로 요약을 한 번 표시합니다. 필요하면 직접 복사하세요. 파일에 자동 저장되지 않습니다.

**Changes since 2.2** · Free now reviews one rolling week. All seven commands remain. Older, future and undated records are excluded from analysis. After the mandatory privacy check and confirmation of a reliable local reference date, if supplied records are present but none qualify, report only the window, eligible count (0), and aggregate old/future/undated-or-invalid counts, then one fixed example line: Example: Yesterday: [anonymous observation]. Never show excluded event labels or contents or ask a follow-up question in this zero-eligible response. The privacy stop always takes precedence; if the reference date is missing or ambiguous, ask for the local date and timezone before analysis. Never ask for missing dates of excluded events. The original occurrence date matters, not the date of copying. The built-in fictional demo needs no dates. This is an instruction for the assistant, not tamper-proof access control. It does not read chat history, reset weekly quotas, bill you or upgrade automatically. Existing copies retain their terms.

**2.2에서 바뀐 점** · 분석 기간을 한 달에서 일주일로 줄였습니다. 명령 7개는 유지합니다. 오래된 기록과 미래 기록은 분석하지 않고 날짜가 없거나 잘못된 기록은 따로 묻지 않고 제외 건수만 표시합니다. 복사한 날짜로는 기간이 바뀌지 않습니다. 가상 예시는 날짜 없이 실행됩니다. 이 기간은 AI 지침으로 적용되며 기술적 접근 통제는 아닙니다. 주간 이용 횟수 제한은 EI에 없으며 AI 서비스 자체 한도는 별도입니다. 한도에 도달하면 분석이 중단될 수 있습니다. EI가 자동으로 결제하거나 구독을 바꾸지 않습니다.

**Why I built Every Idea**

While taking part in South Korea’s **모두의 창업** entrepreneurship program, I reread my AI conversations and noticed how often I’d mentioned the same frustrations without acting on them. I started this independent project to revisit those problems and test ideas one at a time. The program’s name inspired **모두의 아이디어**, the Korean name for **Every Idea**.

**만든 계기**

‘모두의 창업’에 참여하면서 AI와 나눈 대화를 다시 읽다가, 같은 불편을 여러 번 이야기하고도 그냥 지나쳤다는 걸 발견했습니다. 그 문제들을 다시 찾아 하나씩 시험해 보려고 이 개인 프로젝트를 시작했고, ‘모두의 창업’에서 이름을 따 **‘모두의 아이디어’(Every Idea)**라고 지었습니다.

[Read the skill](ei/SKILL.md) · [Review cases](EXAMPLES.md) · [한국어](#한국어) · [Terms](ei/LICENSE.md)

**날짜 입력 예시** · 같은 날 발생한 일은 “아래 두 건은 모두 어제 발생했습니다”라고 한 번만 적어도 됩니다. 대화를 저장한 날짜는 사건 날짜가 아닙니다. 최근 기록이 한 건이면 그 한 건만 정리합니다. 개인정보 검사와 신뢰할 수 있는 현지 기준 날짜 확인을 먼저 마친 뒤, 제공된 기록 중 기간에 해당하는 것이 없으면 기간·해당 건수(0)·이전/미래/날짜 없음 또는 오류의 제외 건수를 집계하고 한 줄만 덧붙입니다. 입력 예시: 어제: [익명 관찰 기록]. 이 0건 응답에는 제외된 사건 원문·라벨이나 후속 질문을 넣지 않습니다. 개인정보 보호에 따른 중단이 항상 우선이며 기준 날짜 자체가 없거나 불명확하면 분석 전에 현지 날짜와 시간대를 묻습니다. 제외된 개별 사건의 날짜는 다시 묻지 않습니다. 원본을 삭제하지 않습니다.

### 직접 해 보기

> /ei 사흘 전 식물 사진으로 성장 영상을 만들면 재미있겠다고 했어. 어제 음악 시간에는 장면마다 리듬을 다르게 붙였어.

**내가 꺼낸 생각** · 식물 사진을 시간순으로 엮어 성장 영상을 만든다.

**AI가 연결한 아이디어** · 잎이 펴지는 장면에 맞춰 리듬을 바꿔 본다. 영상과 음악 수업에서 각각 가져온 단서다. 같은 영상에 일정한 리듬과 변화하는 리듬을 붙여 어느 쪽에서 성장 시점이 더 잘 보이는지 비교한다. 리듬 때문에 변화가 오히려 덜 보인다면 보류한다.

### 불편을 발견한 경우

> /ei 어제 집에서 열쇠를 찾느라 10분 늦었고 오늘도 8분 늦었어. 현관에 열쇠함을 두면 어떨까? 오늘은 장보기 목록도 집에 두고 왔어. 휴대폰 메모를 써 볼까?

**먼저 시험할 후보 예시** · 열쇠함부터 권합니다. 두 번의 지각이 기록됐습니다. 비슷한 아침 외출 때 기존 방식과 열쇠함을 쓸 때의 찾는 시간을 비교합니다. 시간이 줄면 개선 신호로 보고, 출입에 방해되면 중단합니다. 장보기 메모도 목록에 남깁니다. 비슷한 장보기에서 목록을 빠뜨리는 일이 줄어드는지 확인하고, 매장에서 메모를 열 수 없으면 보류합니다. 모두 제안이며 시험 결과는 아직 없습니다.

## Before sharing notes · 입력 전 확인

Use a made-up example first. Replace names with roles, exact dates with relative periods, and customer details with counts. Do this **before** sending anything to the assistant. These instructions cannot remove material already sent to a provider. If a copy asks for your password, payment or a complete chat export, stop.

먼저 가상 예시를 써 보세요. 이름은 역할로, 날짜는 상대적인 기간으로, 고객 정보는 건수로 바꾼 뒤 입력하세요. 이미 AI 서비스에 전송한 내용은 이 지침으로 회수할 수 없습니다. 비밀번호, 결제, 대화 전체 내보내기를 요구하는 사본은 사용을 중단하세요.

## Try it

Load the [ei directory](ei/) using the assistant-specific setup above. Choose its documented invocation: Claude Code **/ei demo**, Codex **$ei demo**, Kimi Code **/skill:ei demo**, or the supported command/menu on other hosts. In a plain-text chat that has the full instructions, ask **EI 예시** or **EI demo**. The demo uses two fictional sprints. Or use this example after loading the skill.

> /EI  
> Goal: reduce review delays without shifting work to QA.  
> A. 5 days ago, the reviewer waited a day for a test account.<br>
> B. Yesterday, QA waited three hours for a test account.  
> Today, a different team cut deployment time with a build cache.

Possible first idea: add a test-account readiness check before review handoff. This is a proposal only. Two incidents suggest an access bottleneck. The build cache result is unrelated. Keep adoption on hold. Measure how long access takes. If your team proposes requesting accounts at planning time, provide that change explicitly. Then compare similar tasks and check whether QA spends more time on setup.

| Request | What you get |
| --- | --- |
| /ei | Recovered ideas, new connections, checks and what to try first |
| /EI summary | Observations and gaps, without ranking |
| /EI field-check | A hidden assumption and a test that could disprove it |
| Every Idea kit 1 | A measurement card for the selected idea or problem 1, plus a trial if you supply a change |
| Every Idea revive | The old blocker and evidence needed to reconsider |
| /EI demo | Fictional example only |
| /EI help | Commands and an example |

## Install / use safely

Follow the [3-minute setup](#3분-설치--3-minute-setup) above. All installations use the same source folder. No scripts, dependencies or accounts beyond your chosen assistant are required. The skill is a set of instructions, not an access control mechanism. Only submit anonymized notes you are allowed to share. Your assistant's data policies, limits and charges still apply. Results depend on the model. A human must check sources and decide whether to act.

## 한국어

회고 기록에서 반복된 문제와 확인할 지표를 정리합니다. 같은 사건의 여러 보고는 한 번만 세고, 다른 작업의 성공 사례는 채택 근거에서 제외합니다.

위 3분 설치 안내에서 사용 중인 AI에 맞는 등록 방법을 선택하세요. 기존 ei가 있다면 별도 시험 환경을 사용하세요. 새 대화에서 스킬을 선택한 다음 **EI 예시**를 입력합니다. **EI 회고**, **EI 현장점검**, **EI 실험 1**, **EI 재검토**도 사용할 수 있습니다. 이름과 민감한 정보를 지운 메모만 사용하세요. 결과는 사람이 확인해야 합니다.

## Scope and terms

**EI Free** is free to use and modify for your own use. A separate paid EI Pro is planned. There is no automatic upgrade or charge. Earlier copies keep their original terms. See the [Free license](ei/LICENSE.md).

**EI 무료판**은 무료로 사용하고 자신이 쓸 사본을 수정할 수 있습니다. 유료판 EI Pro는 별도로 출시할 계획이며 자동 전환이나 자동 청구는 없습니다. 기존 사본에는 당시의 조건이 유지됩니다. [무료판 사용 조건](ei/LICENSE.md)을 확인하세요.

This is the maintainer's public retrospective edition of Every Idea 2.7. It uses supplied notes only. It omits private history connectors, scoring automation and prototype execution. It does not claim validated business outcomes. Free to use and modify locally under the [custom terms](ei/LICENSE.md). Separate redistribution or sale requires permission. [Origin and changes](ei/NOTICE.md).

## Verify EI Free · 공식 배포본 확인

Start at **[shinchuljin77/every-idea-retrospectives](https://github.com/shinchuljin77/every-idea-retrospectives)**. Check the owner and repository name in the address bar. This edition contains five Markdown files including this README, plus one optional Claude-ready ZIP containing only the same three public ei files. It requires no installer, payment, password or API key. A fork or modified copy is not an official release merely because it carries these notices. Independent implementations and permitted forks remain welcome.

**공식 주소를 먼저 확인하세요.** 주소창에서 소유자와 저장소 이름을 대조하세요. 무료판은 이 설명서를 포함한 문서 5개와 선택 사항인 Claude용 ZIP 1개(동일한 공개 ei 문서 3개만 포함)로 구성됩니다. 별도 설치 프로그램, 결제, 비밀번호나 API 키를 요구하지 않습니다. 출처 문구를 복사한 사본이 공식판임을 보장하지 않습니다. 허용된 포크와 독자 개발은 존중합니다.

[Fixed source for the four files below · 아래 네 파일의 기준본](https://github.com/shinchuljin77/every-idea-retrospectives/tree/9c33265323b3ae2fa19600e9d9e0a79145a8dc6c) · [Report suspected impersonation · 사칭 의심 제보](https://github.com/shinchuljin77/every-idea-retrospectives/issues)

Compare the extracted files from GitHub's **Download ZIP** before editing. In PowerShell, run the following from the extracted folder. Compare against the official repository, not a checksum supplied by a third party. A match confirms file content only. These files have no separate creator signature.

GitHub에서 받은 ZIP을 풀고 수정하기 전에 해당 폴더의 PowerShell에서 아래 명령을 실행하세요. 공식 저장소의 값과 다르면 사용을 멈추고 원본을 다시 확인하세요. 줄바꿈 변환으로도 값이 달라집니다. 검증값은 파일 일치 여부만 보여 줍니다. 제작자의 별도 전자서명은 없습니다. 공개 제보에는 공개 주소만 적고 개인 기록이나 유료 파일은 올리지 마세요.

~~~powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\EXAMPLES.md, .\ei\LICENSE.md, .\ei\NOTICE.md, .\ei\SKILL.md | Format-List Path,Hash
~~~

| File | SHA-256 |
|---|---|
| EXAMPLES.md | 4824105670d48b69e95661a3c87ae9c9eb69b56b608cd33c6e40fbb891989314 |
| ei/LICENSE.md | e7f06e6fd04bb3bd88d1a5f51127c57bcf4194d871105a824ddc7f58b1c31352 |
| ei/NOTICE.md | 57205fa160ee240a0059bd6e8ddfb10fd5e8ffd7f5b8c9b5c2859674ff4895c8 |
| ei/SKILL.md | 5e62389f430a50e5a93ad9795665daa791f8b3d5a4b99b71dc2b3cd07992a938 |

Optional Claude ZIP SHA-256: `5ccf4539bcbf6bf97b3a54c1641ed9e7e2b3ef9a86f61251bcf7f8539456d3ec`. After unpacking, verify the three `ei/` entries against the table above.
