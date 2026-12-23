# Every Idea · Retrospectives

Turn two redacted sprint notes into one small experiment. Every Idea (EI) helps a project lead distinguish recurring blockers from duplicate reports, decide what to test first and identify when a shelved idea deserves another look.

**Why I built Every Idea**

While taking part in South Korea’s **모두의 창업** entrepreneurship program, I reread my AI conversations and noticed how often I’d mentioned the same frustrations without acting on them. I started this independent project to revisit those problems and test ideas one at a time. The program’s name inspired **모두의 아이디어**, the Korean name for **Every Idea**.

**만든 계기**

‘모두의 창업’에 참여하면서 AI와 나눈 대화를 다시 읽다가, 같은 불편을 여러 번 이야기하고도 그냥 지나쳤다는 걸 발견했습니다. 그 문제들을 다시 찾아 하나씩 시험해 보려고 이 개인 프로젝트를 시작했고, ‘모두의 창업’에서 이름을 따 **‘모두의 아이디어’(Every Idea)**라고 지었습니다.

[Read the skill](ei/SKILL.md) · [Review cases](EXAMPLES.md) · [한국어](#한국어) · [Terms](ei/LICENSE.md)

## Try it

In an assistant that supports skills, load the [ei directory](ei/) and type **/EI demo**. The demo uses two fictional sprints. Or use this example after loading the skill.

> /EI  
> Goal: reduce review delays without shifting work to QA.  
> A. In sprint 8, the reviewer waited a day for a test account.  
> B. In sprint 9, QA waited three hours for a test account.  
> A different team cut deployment time with a build cache.

Expected reasoning: two incidents suggest an access bottleneck. The build cache result is unrelated. Keep adoption on hold. Measure how long access takes, then try requesting an account at planning time. Compare similar tasks and check whether QA spends more time on setup.

| Request | What you get |
| --- | --- |
| /EI summary | Observations and gaps, without ranking |
| /EI field-check | A hidden assumption and a test that could disprove it |
| Every Idea kit 1 | A baseline, one change, a success measure and a stop rule for candidate 1 |
| Every Idea revive | The old blocker and evidence needed to reconsider |
| /EI help | Commands and an example |

## Install

1. Download this repository with **Code → Download ZIP** and extract it. Inspect [SKILL.md](ei/SKILL.md).
2. Copy the complete **ei** folder into the skills directory supported by your assistant. For a project using Codex, the resulting path is **.agents/skills/ei/SKILL.md**. If another skill named ei is present, use a separate test project. Do not overwrite it.
3. Start a new session, explicitly select the ei skill and try **/EI demo**. Host command menus vary. If your assistant has no skill loader, paste the instructions from SKILL.md into a new chat and then send the example.

No scripts, dependencies or accounts beyond your chosen assistant are required. The skill is a set of instructions, not an access control mechanism. Only submit anonymized notes you are allowed to share. Your assistant's data policies, limits and charges still apply. Results depend on the model. A human must check sources and decide whether to act.

## 한국어

두 번의 회고에서 반복된 문제를 찾고 다음에 할 작은 실험을 정합니다. 한 사건을 두 사람이 기록했다면 한 번만 셉니다. 관련 없는 성공 사례나 아직 시험하지 않은 가설은 채택 근거에서 제외합니다.

저장소 ZIP을 풀고 **ei** 폴더를 사용 중인 AI의 스킬 폴더에 복사하세요. 기존 ei가 있다면 별도 시험 프로젝트를 사용하세요. 새 대화에서 스킬을 선택한 다음 **EI 예시**를 입력합니다. **EI 회고**, **EI 현장점검**, **EI 실험 1**, **EI 재검토**도 사용할 수 있습니다. 이름과 민감한 정보를 지운 메모만 사용하세요. 결과는 사람이 확인해야 합니다.

## Scope and terms

**EI Free** is free to use and modify for your own use. A separate paid EI Pro is planned. There is no automatic upgrade or charge. Earlier copies keep their original terms. See the [Free license](ei/LICENSE.md).

**EI 무료판**은 무료로 사용하고 자신이 쓸 사본을 수정할 수 있습니다. 유료판 EI Pro는 별도로 출시할 계획이며 자동 전환이나 자동 청구는 없습니다. 기존 사본에는 당시의 조건이 유지됩니다. [무료판 사용 조건](ei/LICENSE.md)을 확인하세요.

This is the maintainer's public retrospective edition of Every Idea 2.0. It uses supplied notes only. It omits private history connectors, scoring automation and prototype execution. It does not claim validated business outcomes. Free to use and modify locally under the [custom terms](ei/LICENSE.md). Separate redistribution or sale requires permission. [Origin and changes](ei/NOTICE.md).
