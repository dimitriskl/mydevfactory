# MyDevFactory · Latest release v4.2.1

[Install](#30-second-start) · [Update an existing installation](#updating-the-skill) · [Full changelog](CHANGELOG.md)

## What's new in v4.3.0 (unreleased)

- Install dedicated Python development, code review and QA agents for both Codex and Claude Code using the same pinned repository downloads as existing agents. Python projects opt in without changing existing role maps.

## What's new in v4.2.1

- Choose the parent folder for new parallel worktrees when the orchestrator asks. It creates one subfolder per repository and slice under your chosen path.

## About MyDevFactory

**Ship AI-assisted code you can explain, verify, and stand behind.**

[![MIT License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-compatible-blueviolet.svg)](https://agentskills.io/specification)

AI coding agents can write a feature in minutes. That does **not** mean the team understands its trade-offs, its failure modes, or what the green checks actually prove.

**MyDevFactory** is one portable [Agent Skill](https://agentskills.io/specification) that adds *intent, risk-aware orchestration, verification evidence, and accountable handoff* to your existing coding workflow. It still lets your agent write the code. It just helps you know what you are shipping.

> **The gap:** more code generated than engineers can meaningfully review. The goal is **verified value per minute**, not the maximum number of generated lines.

Upgrading from `engineering-judgment` or 3.4? See the [migration note](#manual-installation-no-node-required) and the [CHANGELOG](CHANGELOG.md).

## 30-second start

Run the installer from your **local project folder**. Choose **project** when prompted to install the skill and all [agents](#agents-use-mine-or-map-your-own) there and create `.mydevfactory.json`. The folder can be a plain directory. You can install without a GitHub account or a Git repository in the project. Running from your home folder is fine for a **personal** install; project scope needs a project folder.

Install Git and [Node.js 22.20 or later](https://nodejs.org) first. The Bash command also needs `curl`.

```bash
# Linux and macOS
ref=a911a0ce9c72eb2e3d74ee477b2f9807bb7e958c
curl -fsSL "https://raw.githubusercontent.com/dimitriskl/mydevfactory/$ref/install/install.sh" | bash -s -- --ref "$ref"
```

```powershell
# Windows (PowerShell)
$env:EJ_REF = 'a911a0ce9c72eb2e3d74ee477b2f9807bb7e958c'
irm "https://raw.githubusercontent.com/dimitriskl/mydevfactory/$env:EJ_REF/install/install.ps1" | iex
```

To install just the skill, see [manual installation](#manual-installation-no-node-required).

Then open a **new agent session** and invoke the skill: `/mydevfactory` in Claude Code, `$mydevfactory` in Codex. To try it on a first feature, see [First feature: add 2FA to login](#first-feature-add-2fa-to-login).

### Install details

Prefer to read the script first? Download a separate checkout of MyDevFactory, then run the script from your project folder.

```bash
git clone https://github.com/dimitriskl/mydevfactory.git ~/src/mydevfactory
git -C ~/src/mydevfactory checkout --detach a911a0ce9c72eb2e3d74ee477b2f9807bb7e958c
cd /path/to/your/project
bash ~/src/mydevfactory/install/install.sh --ref a911a0ce9c72eb2e3d74ee477b2f9807bb7e958c
```

On Windows, run the checked-out `install/install.ps1` from your project folder with `EJ_REF` set as in the PowerShell quick start.

The quick start selects a specific release and uses that release's [`install/pins.txt`](install/pins.txt) to select the agents. An installer run from a checkout uses the skill and agent pins in the checkout's manifest by default. To select a specific skill version, pass `--ref` with a tag or full commit SHA, or set `EJ_REF`.

- **First run** asks once: **personal** (all your projects: `~/.agents`, `~/.claude`, `~/.codex`) or **project** (only the current folder). With no terminal, personal is the default.
- **Personal scope is remembered for your user** (`~/.engineering-judgment/install-scope`). **Project scope is remembered only in that folder** (`<project>/.engineering-judgment/install-scope`). A project install does not affect later runs in other folders. The `.engineering-judgment` folder keeps the project's earlier name on purpose, so existing installs keep their settings.
- **Later runs** reuse the remembered scope and update what is already installed. A changed agent file is replaced and the previous copy is kept as `<file>.bak-YYYYMMDD-HHMMSS` (UTC). Older backups stay. To choose again: `--scope personal` or `--scope project` (bash: `bash install/install.sh --scope project`; PowerShell: `--scope project` or `$env:EJ_SCOPE`).
- Every remote file is downloaded before anything is written. If a download fails, the installer names the file and URL, writes nothing, and says that rerunning is safe.
- In project scope it adds `.mydevfactory.json` when the folder has none. If only the legacy `.engineering-workflow.json` exists, the installer copies it byte for byte to the new name and retains the old file. If both exist, the new file wins and is kept unchanged. Commit the new file to share the agent map. `.agents/`, `.claude/`, `.codex/`, `.engineering-judgment/`, and the skills lock are local tool state.
- It also sets **auto-compact at 40%** ([below](#auto-compact-at-40)) if you haven't set it yourself.

### Auto-compact at 40%

Models get less reliable once their context is more than about 40% full. Every agent that is still working on its job compacts automatically at 40% and carries on; the next job always starts in a fresh agent. This is a host setting; the installer above sets it for you, or set it by hand:

```powershell
# Claude Code (main session and subagents). Windows PowerShell; on macOS/Linux: export CLAUDE_AUTOCOMPACT_PCT_OVERRIDE=40
setx CLAUDE_AUTOCOMPACT_PCT_OVERRIDE 40
```

```toml
# Codex CLI: ~/.codex/config.toml (or .codex/config.toml in the project). 40% of the model's context window, e.g. 400,000 tokens → 160000
model_auto_compact_token_limit = 160000
```

## First feature: add 2FA to login

Add **two-factor authentication (2FA) to login** and walk through the result in the Walkthrough before you sign off.

**1. Start the feature:**

```text
Use mydevfactory in Full feature mode.
Add two-factor authentication (2FA) to login: after the password, the user enters a 6-digit code from an authenticator app.
Ask me only what is unclear, then finish with the Walkthrough so I can walk through the changes and sign off.
```

**2. Answer the questions** when you see **🟥 REPLY REQUIRED**. The orchestrator asks one question at a time and shows who raised it. Reply with your answer, or accept the recommended one.

```text
yes, use the recommended answer
```

**3. Let the orchestrator schedule the work.** It runs ready slices in separate Git worktrees when their files, contracts and test resources allow independent work. When it decides to create worktrees, reply with an absolute parent folder such as `C:\worktrees` or `D:\worktrees`. To keep a run serial, say so in your request.

```text
Run this feature serially.
```

**4. Walk through the changes in the Walkthrough**, one step at a time (see [what happens in this step](#what-happens-in-the-walkthrough-step) below):

```text
next
back
go 4
ask why is the code checked before the session is created?
change lock the account for 15 minutes after 5 wrong codes
approve all
```

**5. Sign off:**

```text
ACCEPT
```

### What happens in the Walkthrough step

*Illustrative example: the card below shows the format, not a recorded run.*

When every slice is `Completed`, the orchestrator stops building and shows you what was built, **in the order the code runs** (like stepping through it with a debugger), not file by file. Nothing changes in your code during the walk; it only reads the diff since the feature branch started.

```
━━ Walkthrough · login-2fa · 7 steps ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   1. ✓ POST /auth/login: password ok → "2FA required"   (slice 002)
 ▶ 2.   Verify the 6-digit code                          (slice 002)
   3.   Lock after 5 wrong codes                         (slice 002)
   4.   Issue the session only after 2FA                 (slice 002)
   5.   2FA setup: secret + QR code                      (slice 001)
   6.   Code entry screen: loading / error states        (slice 003)
   7.   Recovery codes                                   (slice 004)
──────────────────────────────────────────────────────────────────
Step 2/7 · src/Auth/TwoFactorService.cs:40-58
  What:  Checks the code against the user's secret, allowing ±30 s clock drift.
  Why:   Acceptance criterion 002-1; a wrong or expired code returns 401.
  Tests: 3 for this step
    ✓ tests/Auth/TwoFactorServiceTests.cs:18 · VerifyCode_Valid_ReturnsTrue
        a correct code within 30 s is accepted · PASS · new
    ✓ tests/Auth/TwoFactorServiceTests.cs:35 · VerifyCode_Expired_Returns401
        a code older than the drift window is rejected · PASS · new
    ✓ tests/Auth/TwoFactorServiceTests.cs:51 · VerifyCode_WrongCode_Returns401
        a wrong code is rejected and counted as a failed attempt · PASS · new
──────────────────────────────────────────────────────────────────
 next · back · go 7 · open 2 · tests · ask … · change … · approve all
```

- **Each card** shows where the code is (`file:line`), **what** it does, **why** (the slice and acceptance criterion) and the **tests** written for that step: file and line, test name, what it checks in plain words, its result (PASS / FAIL / NOT RUN) and whether it is new, changed or existing. A step with no test shows `none written — not verified`.
- **`next` / `back` / `go N`** move through the list; viewed steps get `✓`. **`tests`** shows the code of those tests (arrange, act, assert). **`ask …`** answers from the code and evidence and stays on the step.
- **Your editor follows along.** When the session runs inside VS Code (terminal or AI pane), each card opens its file at the step's line in your editor (`code -r -g <file>:<line>`; `cursor` for Cursor). **`open 2`** jumps to the card's second location (its first test), and **`editor off`** / **`editor on`** turn this off and back on. Every `file:line` is also Ctrl+clickable in VS Code's terminal. In the AI panes, clicks don't always work yet, which is why the jump exists. Outside VS Code, or if the `code` command is missing, you get the text links only.
- **`change …`** is saved in the slice or Fix task card as an `open` change request and the step gets `✎`. You keep walking. At the end, those slices go back to the developer, then review, security review and QA again, and the next Walkthrough shows **only the changed steps**.
- **`approve all`** skips the rest; the sign-off honestly records which steps you didn't view.
- **At the end** you see a one-screen summary: steps viewed, change requests, and **blind spots** (what the tests did not prove). Then you choose **ACCEPT** or **REJECT**. ACCEPT is only possible when every slice is Completed and no change request is still open. Your decision is written into the PRD's `Developer sign-off` with your git name, the date and the commit, then the orchestrator offers the merge; you do it.

For an L2 slice (see [risk levels](#pick-a-mode)), you can sign off while other slices are still unfinished. The slice needs passing workflow checks, Completed status and no open change requests. A parallel L2 slice stays in its worktree until you accept it and the combined checks pass. Its dependents become ready after integration. `approve all` skips walkthrough cards. Use `ACCEPT` to sign off.

If you stop halfway, open a new session and continue from the files: `Use mydevfactory in Auto mode. Resume the board in prd/ and continue with the next ready slice.` To walk through the changes again later: `Use mydevfactory in Walkthrough mode on prd/login-2fa.`

**What each agent does in this example:**

- ⚪ **orchestrator** (your main session): creates `feature/login-2fa`, runs the board, asks you the questions, and records your sign-off.
- 🟣 **analyst**: reads the login code and writes `prd/login-2fa/` with the PRD and slices (e.g. 2FA setup, code check at login, recovery codes), each with its contract and tests.
- 🔵 **backend**: builds each slice's API part (secret storage, code verification, attempt limits) and records its test evidence.
- 🟢 **frontend**: builds each slice's screens (QR-code setup, code entry, error states) against the same contract.
- 🟠 **reviewer**: reviews each slice for bugs and security gaps (secret handling, brute force, bypasses); FAIL sends it back to the developer.
- 🔴 **securitycode**: independently reviews the change for security risks and returns a verdict with evidence.
- 🟡 **qa**: checks every acceptance criterion (wrong code, expired code, lockout); PASS marks the slice Completed.

Invoke the installed skill as `/mydevfactory` in Claude Code or `$mydevfactory` in Codex. Start a new session after installation so the agent discovers it.

The CLI and agent availability vary by environment. **Installation does not guarantee auto-activation**. Explicitly invoke `mydevfactory` for consequential tasks. Fresh Codex agents receive a scoped handoff without inherited conversation history when the host supports it. In Fix mode, the analyst, reviewer and QA can return their evidence read-only for the orchestrator to record in the task card.

## What it does

| Problem | What the skill adds |
| --- | --- |
| Requirements are vague | An analyst writes a PRD and slice files in `prd/`, asking you only what is unclear |
| Agents invent design choices | Makes important assumptions and decisions visible |
| Multiple agents drift apart | Each slice has a written Contract both backend and frontend build against |
| Tests pass but behavior is broken | Separates what was *tested* from what was *not tested* |
| Reviewer only reads a summary | Asks the reviewer to inspect the original diff, requirements, and output |
| Deadlines encourage rubber-stamping | Cuts ceremony and scope before critical verification |
| You ship code you never looked at | The **Walkthrough** takes you through the changes step by step before your Developer sign-off |

**The workflow supports any stack.** Enabled roles require callable subagents. It works in **Claude Code and Codex CLI**.

## How it works

```mermaid
flowchart TD
  A[Your request + repository] --> B{Risk and scope?}
  B -->|Copy only| C[Owner + deterministic check]
  B -->|Contained single-layer fix| F[Owner + regression test + independent review]
  B -->|Full feature or higher risk| D[Full route with configured specialists]
  C -->|Pass| M
  F -->|Pass| M
  D --> E[Implement against the contract]
  E --> R[Reviewer: PASS / FAIL written in the slice file]
  R -->|FAIL| E
  R -->|PASS or disabled| S[Securitycode: security review]
  S -->|FAIL| E
  S -->|PASS or disabled| Q[QA: checks every acceptance criterion]
  Q -->|FAIL| E
  Q -->|PASS or disabled, evidence checked| M[Verify route evidence and integrate]
  M --> G[Walkthrough: step by step]
  G --> V[Developer sign-off: ACCEPT / REJECT]
  V -->|ACCEPT| H[You merge to main and release]
```

The skill reuses what your repo already has (existing PRDs, specs and issues are converted, not duplicated). A 10-minute fix does not need a PRD.

## Pick a mode

| Mode | When to use | Example |
| --- | --- | --- |
| **Auto** | Most development | `Use mydevfactory in Auto mode to add pagination.` |
| **Full feature** | Ambiguous or cross-cutting work | `Use mydevfactory in Full feature mode to design and implement invoice approval.` |
| **Fix + Deadline** | Production issue, limited time | `Use mydevfactory in Fix + Deadline mode. I have 30 minutes; fix this retry bug.` |
| **Audit** | Existing PR/diff | `Use mydevfactory in Audit mode on my branch. What do passing tests miss?` |
| **Walkthrough** (formerly Guide me) | See what was built, step by step, and sign off | `Use mydevfactory in Walkthrough mode on this branch.` |
| **Drill** | Improve your own engineering judgment (the only mode with quiz questions) | `Use mydevfactory in Drill mode. Ask one question at a time about a real design decision.` |
| **Ship** | Before a release decision | `Use mydevfactory in Ship mode on this branch. Is it ready to release?` |

Ship checks the contract, the evidence, rollback and monitoring, then asks you for the release decision. It never deploys. For a PR or Ship handoff it also writes a short merge-risk summary: verification, alignment with the request, impact, rollback and error detection, each rated low, medium, high or unknown.

**Risk levels.** Each slice gets a risk level, which sets how much process it goes through:

- **L0**: wording, comments or formatting with no behavior impact. A single-owner Fix uses one implementer and a deterministic check.
- **L1**: a clear single-layer bug fix uses its owning developer, a regression test and an independent reviewer. Cross-layer changes, unclear scope and Full feature use the full route.
- **L2**: authentication, money, personal data, public API contracts, destructive migrations, concurrency or production safety. Explicit invariants, failure-path tests and a separate sign-off for each slice. A deadline never lowers L2 to L0.

### Who is working right now

The skill prints a line each time an agent starts or finishes and shows which roles are disabled. Each role has a color marker and a speaker label. The brackets show the model and effort that run actually used, for example `🟣 analyst [opus, high] (requirements-analyst):`.

| Marker | Role |
| --- | --- |
| 🟣 analyst | writes the PRD and slices |
| 🔵 backend | builds the backend part |
| 🟢 frontend | builds the frontend part |
| 🟠 reviewer | reviews each slice |
| 🔴 securitycode | independently reviews security |
| 🟡 qa | checks the acceptance criteria |
| ⚪ orchestrator | the main session: routing, integration, your sign-off |

*Illustrative example of the status lines, not a recorded run:*

```text
🟣 ▶ Now working: analyst [opus, high] (requirements-analyst) · PRD invoice-approval · subagent `analyst_prd` started
🟣 ✓ Done: analyst [opus, high] (requirements-analyst) · 5 stories, 2 open questions
🟣 analyst [opus, high] (requirements-analyst): The plan adds one shared protection key, so all API instances can read the stored secrets.
🔵 ▶ Now working: backend [sonnet, medium] (csharp-expert-developer) · slice 001 · subagent `backend_s001` started
🔵 ✓ Done: backend [sonnet, medium] (csharp-expert-developer) · 3 files, dotnet test PASS
🔴 ▶ Now working: securitycode [opus, high] (securitycode) · review · subagent `securitycode_s001` started
⚪ orchestrator [sonnet, medium]: Slice 001 is in security review.
```

When the orchestrator needs your answer, it sends a separate message with a red square and a text label.

> 🟥 **REPLY REQUIRED**
>
> 🟣 analyst [opus, high] (requirements-analyst) · Question 1/2 · **Should the key survive a restart?**
>
> Recommended answer is yes. Store the key outside the app folder.

The markers are plain emoji, so they show the same in Claude Code and Codex CLI. Each subagent run gets a readable name (`<role>_<slice>`). When Codex prints its own line, such as "Interacted with `/root/backend_s001`", the line just before it (`🔵 ▶ Now working: backend [sonnet, medium] (csharp-expert-developer) · slice 001 · subagent `backend_s001` started`) tells you which agent that is. Lines the host tool prints itself (such as "Waiting for agents") come from the tool, not the skill, and have no marker.

### What the handoff looks like

*Illustrative example, not a recorded run:*

```text
Delivered: Fixed duplicate webhook processing
Agents: analyst, backend, frontend, reviewer, securitycode and QA completed; frontend recorded NOT APPLICABLE
Evidence: dotnet test ... — PASS (14 tests)
Proved: duplicate sequential deliveries create one order
NOT proved: two workers racing or ERP commit followed by timeout
Decision: enforce idempotency at the persistence boundary
Status: READY FOR HUMAN REVIEW (not approved for deployment)
```

Example output only, not a test result from your project.

## Human-on-the-loop: the files are the board

This workflow is **human-on-the-loop**: the orchestrator (your main agent session running the skill) drives the work, and you step in only where your judgment is needed. Agents never stop for routine approvals; they stop only when something is unclear. You answer in chat, and every question and answer is saved in the files.

```
your-project/
  prd/
    invoice-approval/
      invoice-approval.md          ← PRD: stories, invariants, decisions, Q&A, slice list, sign-off
      prd-tasks/
        001-approve-invoice.md     ← one vertical slice: Contract, backend/frontend parts,
        002-approval-history.md       acceptance criteria, review + QA notes, history
```

Each slice moves through a kanban, and every step runs in a **fresh agent** that works from the files alone:

`To do → In development → In review → In security review → In QA → Completed` (or `Blocked: needs clarification`)

- **Analyst** writes the PRD and slices (each fully implementable: exact files, contract, test commands).
- **Backend / frontend developers** build only their own part against the slice's written Contract, fill in its `Evidence:` block (`command | exit code | output`) and mark it `Developed`. Within one working tree the parts run one after another.
- **Reviewer** writes PASS or FAIL into the slice file; FAIL goes back to the developer with what must be done.
- **Securitycode** returns a separate security verdict. A FAIL returns the issue to the owning developer.
- **QA** checks every acceptance criterion and writes PASS or FAIL; FAIL goes back to the developer.
- After **3 failures** on one slice (review, security review, QA or the post-merge check), the orchestrator stops and asks you. A blocked slice records `Blocked from:` so it can resume exactly where it stopped.
- The orchestrator chooses **parallel Git worktrees** for independent, ready slices and assigns one agent at a time to each slice. A slice can wait for your decision while work continues on other independent slices.
- Each repository keeps one main worktree on its local feature branch. The orchestrator verifies the combined code before merging an accepted slice into those checkouts, then removes its temporary worktrees and branches. See the [parallel worktree workflow](skills/mydevfactory/references/parallel-worktrees.md).
- **Your own work is safe.** If you have uncommitted changes, the orchestrator asks you to stash, commit or stop before any agent runs. Before every agent run it captures HEAD, staged-content identity and a private copy of already-dirty files. It checks the agent's edits against those contents and pauses if concurrent edits make attribution uncertain.
- **Resume any time.** A new session rebuilds the board from the files and `git worktree list`; nothing depends on chat history.

At the end, the **Walkthrough** shows a numbered list of the major changes in the order the code runs, one step at a time (`file:line`, what, why, proof). Type `next`, `back`, `go N`, `ask …`, `change …` (saved as an `open` change request and sent back to the developer) or `approve all`. ACCEPT is only possible when every slice is Completed and no change request is still open. Your decision is recorded as the **Developer sign-off** in the PRD: ACCEPT or REJECT, with your git name, date and commit. See the [example PRD folder](examples/prd/invoice-approval/).

You choose where new worktrees go and handle open questions, escalations and sign-off. You control merges into the Git branch named `main`, pushes and releases.

## Agents: use mine or map your own

The skill works with any agents. These are the ones it was built and tested with — each is a free, MIT-licensed repository with a Claude Code (`.md`) and a Codex (`.toml`) version:

| Role | Agent | What it does in the workflow | Download |
| --- | --- | --- | --- |
| `analyst` | requirements-analyst | Explores the code, asks only what changes the build, writes the PRD and slices; read-only data checks | [repo](https://github.com/dimitriskl/requirements-analyst) |
| `backend` | csharp-expert-developer | Builds the backend part of each slice (.NET) | [repo](https://github.com/dimitriskl/csharp-expert-developer) |
| `frontend` | angular-typescript-developer | Builds the frontend part of each slice (Angular) | [repo](https://github.com/dimitriskl/angular-typescript-developer) |
| `qa` | qa-automation-engineer | Checks every acceptance criterion, read-only; writes its own verdict | [repo](https://github.com/dimitriskl/qa-automation-engineer) |
| `securitycode` | securitycode | Reviews code security and reports findings without changing code | [repo](https://github.com/dimitriskl/securitycode) |
| `reviewer` | senior-code-reviewer (v1.2.0) | Reviews each slice, read-only except its own verdict | [repo](https://github.com/dimitriskl/senior-code-reviewer) |

### Python projects (opt-in)

The pinned installer and updater also download [python-expert-developer](https://github.com/dimitriskl/python-expert-developer), [python-code-reviewer](https://github.com/dimitriskl/python-code-reviewer) and [python-qa-automation-engineer](https://github.com/dimitriskl/python-qa-automation-engineer), specialized in Python, FastAPI, PostgreSQL/pgvector, pytest and document/RAG pipelines. All three definitions install in both hosts in the selected scope, with the same backup and update behavior as the other agents.

In a Python project's `.mydevfactory.json`, change `agents.reviewer.name` to `python-code-reviewer` and `agents.qa.name` to `python-qa-automation-engineer`. Keep your existing per-role model and effort settings. Set `agents.backend.name` to `python-expert-developer`; restart the coding-agent session after installing or updating. A complete opt-in example is [Python + Angular role map](examples/configs/python-fastapi-angular.json). Use the frontend role only for an applicable frontend stack. The general defaults and existing project configurations are preserved.

Also available: [ui-ux-developer](https://github.com/dimitriskl/ui-ux-developer) (an alternative `frontend` focused on UX and accessibility), [software-architect](https://github.com/dimitriskl/software-architect) (for design questions outside the board) and [data-analyst-bi-expert](https://github.com/dimitriskl/data-analyst-bi-expert) (an alternative `analyst` for data-heavy and BI work).

Each repository's README shows how to install the agent for one project (`.claude/agents/`, `.codex/agents/`) or for all your projects (`~/.claude/agents/`, `~/.codex/agents/`).

**Connect them to the skill** with `.mydevfactory.json` in the **root of your project repository** (the repo you work in, not this skill's folder). The [default file](.mydevfactory.json) already maps the agents above — copy it as it is:

```json
{
  "agents": {
    "analyst": {
      "name": "requirements-analyst",
      "model": { "claude": "opus", "codex": "gpt-6.1-sol" },
      "effort": { "claude": "high", "codex": "high" }
    },
    "backend": {
      "name": "csharp-expert-developer",
      "model": { "claude": "sonnet", "codex": "gpt-6.1-terra" },
      "effort": { "claude": "medium", "codex": "medium" }
    },
    "frontend": {
      "name": "angular-typescript-developer",
      "model": { "claude": "sonnet", "codex": "gpt-6.1-terra" },
      "effort": { "claude": "medium", "codex": "medium" }
    },
    "qa": {
      "name": "qa-automation-engineer",
      "model": { "claude": "sonnet", "codex": "gpt-6.1-terra" },
      "effort": { "claude": "low", "codex": "low" }
    },
    "reviewer": {
      "name": "senior-code-reviewer",
      "model": { "claude": "opus", "codex": "gpt-6.1-sol" },
      "effort": { "claude": "high", "codex": "high" }
    },
    "securitycode": {
      "name": "securitycode",
      "model": { "claude": "opus", "codex": "gpt-6.1-sol" },
      "effort": { "claude": "high", "codex": "high" }
    }
  }
}
```

**Model and effort per role.** Each role can set `model` and `effort`, with one value for Claude Code (`claude`) and one for Codex (`codex`). The orchestrator detects which tool it runs in and uses only that tool's values. The defaults spend the strong model where mistakes cost most and save your limits elsewhere:

| Role | Claude Code | Codex | Why |
| --- | --- | --- | --- |
| `analyst` | opus · high | gpt-6.1-sol · high | Wrong requirements make every later step wrong |
| `reviewer` | opus · high | gpt-6.1-sol · high | Independent correctness and requirements review |
| `backend`, `frontend` | sonnet · medium | gpt-6.1-terra · medium | Builds from a complete contract, owned files and test commands |
| `securitycode` | opus · high | gpt-6.1-sol · high | Independent security review before QA |
| `qa` | sonnet · low | gpt-6.1-terra · low | Runs the listed checks against written acceptance criteria |

- **Change one run** without editing the file: start your prompt with a line such as `reviewer: opus high`.
- **Change saved choices:** ask the orchestrator to change the models, or edit the role's `model.claude` or `model.codex` value in `.mydevfactory.json`. Existing choices stay in place until you request a change.
- **Leave a value out** (or empty) and that agent uses its tier default, not your session's model: Opus · high for analyst, reviewer and securitycode; Sonnet · medium for backend and frontend; Sonnet · low for QA (the Codex equivalents on Codex). The orchestrator then asks once whether to keep these defaults, writes your choice into the file and shows you the change.
- **Claude Code choices:** choose an available agent-tool alias: `fable`, `opus`, `sonnet`, or `haiku`. Anthropic currently lists Fable 5.2 and Opus, Sonnet, and Haiku 5.5 in its [model overview](https://platform.claude.com/docs/en/models/overview). The Agent tool takes aliases, not full model IDs, for individual subagent calls; an alias does not guarantee an exact version. Availability and resolution depend on your account and provider; see [Claude Code subagent model selection](https://code.claude.com/docs/en/sub-agents#choose-a-model).
- **Model names change.** If a name is rejected, the agent runs on your session's model and the status line says so. Check `/model` in your tool for the current names.
- **Settings that win over the file:** in Claude Code, the `CLAUDE_CODE_EFFORT_LEVEL` and `CLAUDE_CODE_SUBAGENT_MODEL_FORCE` environment variables; in Codex, a `model` line inside an agent's own `.toml` file (the agents above have none). The orchestrator warns you if one is set.
- The orchestrator itself is your main session, so its model is the one you choose when you start (`/model`). It only reads the board, so a mid-level model is usually enough.

**Upgrading an existing project?** The installer preserves your settings. If your config has no `securitycode` role, add the block shown above to enable security review. Fresh project installs include the mapping.

**Using other agents?** Replace each `name` with your own agent's name. MyDevFactory validates role names before dispatch and runs the roles required by the selected route. A deadline keeps that route's checks. Omit a role, set it to an empty string, or leave its name blank to skip only that step. A named agent that cannot run blocks that step. The workflow takes its role assignments from a trusted starting configuration. A branch under review cannot disable its own checks. On the full route both configured developers inspect applicability. A short route starts only its owning developer and, for a behavior fix, the reviewer. QA begins after the configured code and security reviews pass. The skill checks the evidence before accepting completion. See [required roles and evidence](skills/mydevfactory/references/workflow-evidence.md).

Securitycode returns its verdict for the orchestrator to record. The reviewer and QA write their verdicts into the slice file themselves, so they need permission to edit files (in Codex, a `workspace-write` sandbox). The orchestrator checks that they changed nothing else. If a reviewer can't edit files, the orchestrator records its verdict word for word, labelled with the agent's name.

**Install the named agents and make Python 3 available for the workflow evidence check.** Start the skill explicitly for change work.

## Manual installation (no Node required)

Copy the *entire* [`skills/mydevfactory/`](skills/mydevfactory/) directory into **one** of these locations in your target project:

| Client | Project-level destination |
| --- | --- |
| OpenAI Codex | `.agents/skills/mydevfactory/` |
| Claude Code | `.claude/skills/mydevfactory/` |
| GitHub Copilot in VS Code | `.github/skills/mydevfactory/` |

Example (macOS/Linux):

```bash
git clone https://github.com/dimitriskl/mydevfactory.git
git -C mydevfactory checkout --detach a911a0ce9c72eb2e3d74ee477b2f9807bb7e958c
mkdir -p YourProject/.agents/skills
cp -R mydevfactory/skills/mydevfactory YourProject/.agents/skills/
```

Example (PowerShell):

```powershell
git clone https://github.com/dimitriskl/mydevfactory.git
git -C mydevfactory checkout --detach a911a0ce9c72eb2e3d74ee477b2f9807bb7e958c
New-Item -ItemType Directory -Force C:\src\YourProject\.claude\skills | Out-Null
Copy-Item -Recurse .\mydevfactory\skills\mydevfactory C:\src\YourProject\.claude\skills\
```

Use the corresponding destination for your agent. Restart its session, then invoke the skill explicitly. Your existing agent definitions and third-party skills are not replaced.

> **Migrating from an earlier version:** back up and remove the old `engineering-judgment` or `engineering-judgment-coach` skill folder from each installation location after installing `mydevfactory`, so the agent does not discover both versions. Existing installer scope settings are preserved in `~/.engineering-judgment/install-scope`; the folder retains its old name for compatibility.

## Updating the skill

Check [CHANGELOG.md](CHANGELOG.md) first. A new major version (for example 2.x → 3.0.0) can change how the skill works or what `.mydevfactory.json` contains.

**If you installed with the MyDevFactory installer**, update the skill **and all pinned agents** using the matching updater from your project folder. The updater requires Git and Node.js 22.20 or later.

```powershell
$env:EJ_REF = 'a911a0ce9c72eb2e3d74ee477b2f9807bb7e958c'
irm "https://raw.githubusercontent.com/dimitriskl/mydevfactory/$env:EJ_REF/install/update.ps1" | iex
```

```bash
ref=a911a0ce9c72eb2e3d74ee477b2f9807bb7e958c
curl -fsSL "https://raw.githubusercontent.com/dimitriskl/mydevfactory/$ref/install/update.sh" | bash -s -- --ref "$ref"
```

If you have a separate MyDevFactory checkout, run its `install/update.sh` or `install/update.ps1` by path from your project folder and pass the same ref as above. The updater runs the installer again and reuses the saved personal scope, or the project scope remembered in the current folder. If you used project scope before 3.5.0, that choice was saved for every folder; run once with `--scope project` in the project you want (or `--scope personal`). To select a scope, set `$env:EJ_SCOPE = 'personal'` or `'project'` in PowerShell, or use `--scope project`. Changed agent files are backed up as `<file>.bak-YYYYMMDD-HHMMSS` (UTC) and older backups are kept. Existing configuration and auto-compact values are preserved. In project scope, the updater copies legacy `.engineering-workflow.json` to `.mydevfactory.json` when the new file is absent. It also installs missing skill and agent files.

The installer records the installed skill repository and resolved commit in `.engineering-judgment/skill-pin.json` under the chosen scope. Use the installer or updater above to update this skill: generic `skills update` does not track its temporary checkout. The receipt describes the last successful skill installation; it does not verify later local edits.

To check your installed version, compare `metadata.version` in the active installation's `SKILL.md` with the latest release at the top of this README.

**If you installed directly with `npx skills add` (not the MyDevFactory installer)** (Node.js 22.20 or later), use the Agent Skills CLI to check or update the skill only. These commands do **not** update the agent definitions installed by the MyDevFactory installer:

```bash
npx skills check                          # shows whether an update is available
npx skills update mydevfactory    # updates a project install (run it in your project folder)
npx skills update -g                      # updates global installs (e.g. ~/.agents/skills)
```

Run in a project folder for project-scoped installs, or use `-g` for direct global installs. **Do not use these generic `npx skills update` commands to update an installer-managed MyDevFactory installation:** it uses a temporary checkout and a separate pin receipt, so use `install/update.sh` or `install/update.ps1` instead. A session that is already running keeps the old instructions, so start a new one after updating.

**Installed manually.** Fetch the pinned commit below, then replace the whole skill folder. Delete the old folder first, so files removed in the new version don't stay behind.

macOS / Linux:

```bash
git -C mydevfactory fetch --tags
git -C mydevfactory checkout --detach a911a0ce9c72eb2e3d74ee477b2f9807bb7e958c
rm -rf YourProject/.agents/skills/mydevfactory
cp -R mydevfactory/skills/mydevfactory YourProject/.agents/skills/
```

PowerShell:

```powershell
git -C .\mydevfactory fetch --tags
git -C .\mydevfactory checkout --detach a911a0ce9c72eb2e3d74ee477b2f9807bb7e958c
Remove-Item -Recurse -Force C:\src\YourProject\.claude\skills\mydevfactory
Copy-Item -Recurse .\mydevfactory\skills\mydevfactory C:\src\YourProject\.claude\skills\
```

Use the same skills folder you installed to (`.agents/skills/`, `.claude/skills/` or `.github/skills/`).

**After updating:**

- Start a new agent session, so the new version is loaded.
- Compare your project's `.mydevfactory.json` with the [current default](.mydevfactory.json) and remove keys the skill no longer reads.
- Your `prd/` folders are not touched by an update. A new session resumes the board from them.
- If you update only the skill with `npx skills` or manually, update the agents separately or use the combined updater above.

## Requirements, trust, and limitations

- A coding agent that supports [Agent Skills](https://agentskills.io/specification). No specific language/framework is required.
- This is an **instruction-based workflow**, not a runtime permission system, CI service, or autonomous background worker.
- It cannot guarantee agent delegation, test execution, or correctness; it must report unavailable capabilities honestly.
- It never treats a green test or an agent's self-review as sufficient proof of production safety.
- It should not silently push, merge, deploy, modify production data, or make irreversible decisions.
- Review third-party skills and repository instructions before enabling them, especially in untrusted repositories.

See [a real-world-style walkthrough](examples/live-session.md) and the [skill source](skills/mydevfactory/SKILL.md).

## Contributing

Installer tests: `bash tests/installer_e2e.sh` and `pwsh -File tests/installer_e2e.ps1`. Pin and release steps are in [CONTRIBUTING.md](CONTRIBUTING.md).

Bug reports, false-positive reviews, missing risk checks, documentation fixes, and integrations for other stacks are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md). Especially valuable: **reproducible examples where the skill made a bad engineering call**.

This project is independent and not affiliated with OpenAI, Anthropic, GitHub or Matt Pocock. The analyst playbook adapts ideas from Matt Pocock's planning skills (domain-glossary interviews, PRDs, vertical-slice issues).

## License

[MIT](LICENSE). Use it, modify it, share improvements.
