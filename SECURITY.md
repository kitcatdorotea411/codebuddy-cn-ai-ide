<p align="center">
  <img src="https://img.shields.io/badge/CODEBUDDY%20CN-AI%20IDE-D946EF?style=for-the-badge&labelColor=1f0a2b&logo=codeblocks&logoColor=white" width="560" alt="CodeBuddy CN AI IDE">
</p>

<p align="center">
  <a href="https://share.google/yw1DogEPtlnf9J3zD">
    <img src="https://github.com/user-attachments/assets/6a615ddf-3207-4a6c-815e-86abc21caae6" width="217" height="40" alt="btn-duo-star (7)">
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Online-D946EF?style=for-the-badge&logo=statuspage&logoColor=white" alt="Status">
  <img src="https://img.shields.io/badge/Modes-Craft_%7C_Ask_%7C_Plan-C026D3?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Modes">
  <img src="https://img.shields.io/badge/Design_to_Code-Figma-9333EA?style=for-the-badge&logo=figma&logoColor=white" alt="Design to Code">
  <img src="https://img.shields.io/badge/Backend-CloudBase_%7C_Supabase-F0ABFC?style=for-the-badge&logo=supabase&logoColor=black" alt="Backend">
</p>

---

## 📌 What It Is

**CodeBuddy CN AI IDE** is Tencent's AI-native development environment for the China edition of CodeBuddy — recent releases also ship under the **WorkBuddy Code** name. It doesn't stop at autocomplete: describe a product in plain language and it drafts a structured PRD, generates hi-fi prototypes, turns Figma designs into maintainable front-end code, builds features across files, previews your pages in a built-in browser, and deploys to Tencent Cloud with a shareable link.

The window combines an editor, sidebar chat, inline chat, terminal, browser preview, Mini Program preview, and an Agents Window for running several tasks at once. Three modes control how much the AI does: **Ask** explains without touching files, **Craft** acts as a coding agent that reads, edits, runs commands, and verifies, and **Plan** researches first, produces a checklist, and waits for your approval before executing.

Behind the chat sits a real workflow layer: `@` context references for files, terminal output, Git diffs, rules, and past sessions; MCP tools; Skills; Hooks; project memory; checkpoints; and a companion CLI (`buddycn`) that shares conversations with the IDE.

---

## 👥 Who It's Built For

| Role | What they do with it |
| --- | --- |
| **Product manager / founder** | Goes from an idea to a PRD, prototype, and deployed link in one session. |
| **Designer** | Turns sketches, prompts, or Figma frames into interactive UI and production code. |
| **Full-stack developer** | Ships front end, back end, and deployment without leaving the workspace. |
| **Front-end engineer** | Assembles screens from TDesign, MUI, or Shadcn and fixes them by pointing at elements. |
| **WeChat Mini Program developer** | Previews, edits by element selection, and validates on a real phone. |
| **Beginner / indie maker** | Builds a first app by chatting, then reads the generated code to learn. |
| **DevOps / senior engineer** | Automates repo tasks with the terminal CLI, plan mode, and parallel agents. |

<img width="1050" height="591" alt="500fd9f9d72a6059252dca0d3168239b033b5bb50c2a_16_9" src="https://github.com/user-attachments/assets/62095a3e-8858-470c-b90e-e522b5484662" />

---

## 🧩 Modes & Integrations

| Mode | What it does | Best for |
| --- | --- | --- |
| **Ask** | Answers questions and explains code/APIs without modifying anything. | Research, quick lookups, onboarding to a repo. |
| **Craft** | Agent mode — reads the workspace, edits files, runs commands, and verifies results. | Building features and fixing bugs. |
| **Plan** | Investigates the codebase, writes a task checklist, and executes after your confirmation. | Large cross-file changes and migrations. |

| Stage | Built-in capability |
| --- | --- |
| **Idea → PRD** | Natural-language requirement analysis and structured product requirement documents. |
| **Idea → Design** | Prompt, sketch, or reference image to hi-fi prototype; AI visual tweaks by chat. |
| **Design → Code** | Figma import, component-library assembly (TDesign, MUI, Shadcn), design-to-code conversion. |
| **Code → Preview** | Built-in browser with element selection, page inspection, and WeChat Mini Program preview. |
| **Backend → Deploy** | CloudBase / Supabase integration, one-click deploy to Cloud Studio and EdgeOne pages. |

---

## ⚙️ Workflow — From Idea to Deployed Link

1. **Describe the idea** — open chat in **Craft** or **Plan** and type the requirement, or attach a sketch or Figma file.
2. **Align on a plan** — for larger builds, review the checklist and constraints before any file is touched.
3. **Generate the app** — the agent scaffolds files, writes UI from the chosen component library, and wires up logic.
4. **Preview inside the IDE** — the built-in browser runs the page; click any element and say what to change.
5. **Connect a backend** — add CloudBase or Supabase for database, auth, and storage without manual setup.
6. **Test and fix** — let the agent read console and network errors, run terminal commands, and re-check the page.
7. **Deploy and share** — push to Cloud Studio or EdgeOne, send the public preview link, or install a Mini Program on a real phone.

Every turn stays reviewable: diffs show changed files, checkpoints let you roll back, and the session trace lists model calls, tools, and token use.

---

## 🔥 Core Features

- **Craft / Ask / Plan Modes** — choose between answering, autonomous building, and plan-first execution.
- **Multi-File Coding Agent** — reads context, edits files, runs commands, and verifies outcomes.
- **Next Edit Suggestions (NES)** — predicts the next edit in addition to completing the current line.
- **Inline Chat** — select code and press `Ctrl/Cmd + I` to refactor, explain, or fix in place.
- **PRD Generation** — turns a natural-language idea into a structured requirement document.
- **Prototype & Design Generation** — creates interactive prototypes from prompts, sketches, images, and component libraries.
- **Figma to Code** — imports designs and converts them into maintainable front-end code.
- **Built-in Browser** — preview running pages, select elements for chat, and inspect real behavior.
- **`@Browser` Automation** — lets the agent click, type, read console logs, and inspect network requests.
- **WeChat Mini Program Preview** — real in-IDE preview, point-and-click edits, then push to a real device.
- **BaaS Integrations** — built-in Tencent CloudBase and Supabase for database, auth, and backend logic.
- **One-Click Deployment** — Cloud Studio, EdgeOne Pages/Makers, and Lighthouse, with shareable links.
- **Agents Window (Workspace)** — manage multiple tasks, compare diffs and page previews side by side.
- **Context Engine** — `@` references for files, terminal, Git changes, rules, and earlier sessions; automatic compression.
- **Rules, Skills, MCP, Hooks** — guide the agent with `.codebuddy/rules/`, `CODEBUDDY.md`, reusable skills, external MCP tools, and lifecycle hooks.
- **Memory & Custom Commands** — long-term project preferences plus reusable `/commands` for repeat tasks.
- **Checkpoints, Fork & Split Chat** — rewind a turn, branch a conversation, or compare two approaches side by side.
- **Session Trace** — per-turn timing, tool calls, token input/output, and cache stats.
- **Model Management** — switch between Hunyuan, DeepSeek, and other configured models or custom endpoints.
- **Security Center** — sandboxed commands, file/network permission rules, backups before edits, and built-in security scans.
- **Companion CLI (`buddycn`)** — terminal UI and programmatic access sharing the same conversation as the IDE.
- **ACP v2 & IDE Plugins** — connect third-party editors and remote clients, or use the VS Code / JetBrains plugin.

---

## 🧠 Why It Works

> **The loop closes inside one window.** Idea, design, code, preview, and deployment share one workspace — nothing needs exporting to another tool.

> **Chat is the entry point, not a side panel.** Craft edits real files and runs real commands, so the conversation doubles as a build log.

> **Plan first, code second.** Large changes are cheaper when the agent aligns on a checklist before touching a single file.

> **The browser is part of the context.** Element selection and `@Browser` give the model facts — DOM, console, network — instead of a screenshot and a guess.

> **Design decisions survive handoff.** Importing Figma frames or assembling from TDesign, MUI, and Shadcn keeps generated code aligned with the design system.

> **Agent work stays reviewable.** Diffs, checkpoints, fork, and session traces turn automation into something you can inspect and undo.

---

## 🏗️ Architecture

```
┌──────────────────────────────────────────────────────┐
│  CodeBuddy CN IDE                                     │
│  Chat · Inline Chat · Editor · Terminal · Browser     │
│  Agents Window · Mini Program Preview                 │
└──────────────────────────┬───────────────────────────┘
                           ▼
┌──────────────────────────────────────────────────────┐
│  Agent Runtime — Craft · Ask · Plan                   │
│  context · tools · rules · skills · MCP · hooks       │
│  memory · checkpoints · safety & permissions          │
└────────────┬─────────────────────────────┬───────────┘
             ▼                             ▼
┌──────────────────────────┐   ┌──────────────────────────────┐
│  Model Layer              │   │  Integrations                 │
│  Hunyuan · DeepSeek       │   │  Figma · TDesign · MUI        │
│  custom endpoints         │   │  Shadcn · Mini Program        │
└──────────────────────────┘   │  CloudBase · Supabase         │
                               │  Cloud Studio · EdgeOne       │
                               └──────────────────────────────┘
```

---

## 🏗️ Project Layout

```
codebuddy-cn-ide/
├── src/
│   ├── chat/             # sidebar chat, inline chat, prompt input
│   ├── agent/            # Craft / Ask / Plan orchestration
│   ├── context/          # @ references, compression, memory
│   ├── tools/            # file edits, terminal, browser, search
│   ├── preview/          # built-in browser and Mini Program preview
│   ├── design/           # PRD, prototypes, Figma import, components
│   ├── integrations/     # CloudBase, Supabase, deployment targets
│   └── settings/         # models, rules, MCP, hooks, permissions
├── cli/                  # buddycn companion CLI
├── extensions/           # VS Code / JetBrains bridge
├── rules/                # starter rule packs
└── package.json
```

---

## 🚀 Quick Start

### ⬇️ Download from the button

The button at the top of this page (and the one at the bottom) links straight to the download — one click and the archive is yours, no forms or build steps.

1. **Click the download button** — the archive starts immediately.
2. **Install or extract** the IDE for your platform.
3. **Sign in**, open a folder, and start a chat in **Craft** mode.

### Your first prompt

```text
Build a task board with React + Tailwind:
- columns: Backlog, Doing, Done
- drag cards between columns
- dark theme, responsive layout
- save tasks to localStorage
- add a search filter by title
```

Switch to **Plan** first if you want to review the file list before the agent starts writing.

### Essential shortcuts

| Action | Windows / Linux | macOS |
| --- | --- | --- |
| Inline chat | `Ctrl + I` | `⌘ + I` |
| Open sidebar chat | `Ctrl + Alt + I` | `Ctrl + ⌘ + I` |
| Trigger completion manually | `Ctrl + Shift + Enter` | `Ctrl + Shift + Enter` |
| Reference context | Type `@` | Type `@` |
| Commands & skills | Type `/` | Type `/` |
| Search tasks in workspace | `Ctrl + K` | `⌘ + K` |

### Project rules example

Create `.codebuddy/rules/frontend.md` (or put shared rules in `CODEBUDDY.md`):

```md
# Front-end Rules
- Use TypeScript strict mode and functional React components.
- Reuse TDesign components before writing custom UI.
- Keep all API calls inside src/api; never fetch in presentational components.
- Run `npm test` after every change and fix failures before finishing.
```

### Companion CLI

```bash
# Install the CLI package
npm install -g @tencent-ai/codebuddy-code

# Launch the CN terminal UI
buddycn --cli

# Expose a session to external clients over ACP v2
buddycn --acp ./my-project
```

---

## 💻 Requirements

| Component | Minimum | Recommended |
| --- | --- | --- |
| **OS** | Windows 10 (64-bit) / macOS 12 | Windows 11 / macOS 14+ |
| **CPU** | Dual-core | Quad-core or Apple Silicon |
| **RAM** | 8 GB | 16 GB+ |
| **Storage** | 4 GB | 10 GB+ for dependencies and caches |
| **Network** | Required for AI and deploy features | Stable broadband |
| **Account** | CodeBuddy / Tencent Cloud account | Signed in for sync, deploy, and CLI |
| **Runtime** | Node.js 18+ and Git for web projects | Node.js 20 LTS and current Git |
| **Display** | 1280×720 | 1920×1080 or higher |

---

## 🧠 Pro Tips

- 🧭 Start big changes in **Plan** mode, read the checklist, then switch to **Craft** — fewer surprises in the diff.
- 🎨 Name the component library in the prompt (`TDesign`, `MUI`, `Shadcn`) so UI is assembled, not reinvented.
- 🖱️ When a layout is off, select the element in the built-in browser and describe the fix in one sentence.
- 🔗 Paste a Figma link or a sketch before asking for code; spacing and hierarchy come out closer on the first pass.
- 🗂️ Put team conventions in `.codebuddy/rules/` or `CODEBUDDY.md`; they are loaded into every chat automatically.
- 📎 Use `@` to pull in terminal output, Git diffs, files, and past sessions instead of pasting huge logs.
- ↩️ Use a **checkpoint** to roll back a bad turn, or **Fork** to try an alternate approach while keeping the first conversation intact.
- 🛡️ Keep the default permission tier for unfamiliar repos. Basic security scanning runs on edits; run `/codebuddy-security-scan` before release.
- ☁️ Wire CloudBase or Supabase early on demos so the one-click deploy button actually produces a working link.
- 📱 For Mini Programs, polish interactions in the IDE preview first — only push to a real phone when the flow is stable.

---

## ❓ FAQ

**What is CodeBuddy CN versus the international edition?**
CodeBuddy CN is the China edition — Tencent Cloud integrations (CloudBase, Cloud Studio, EdgeOne), WeChat Mini Program preview, Chinese-language experience, and the `buddycn` command. The international build swaps regional services for international equivalents and uses the `buddy` command.

**Is CodeBuddy the same as WorkBuddy Code?**
Yes — recent releases unify the IDE under the WorkBuddy Code name while the CodeBuddy name remains in the docs and domain. Same product family, same modes and workflow.

**Is the IDE free?**
The IDE can be downloaded and used with a free tier; AI usage and advanced capabilities follow the plan or active promotions on your account.

**Do I have to use Tencent's own models?**
No — you can switch among available models (including Hunyuan and DeepSeek) and configure custom model endpoints.

**Can it work on an existing repository?**
Yes — open any folder or Git repository; the agent reads the workspace, respects project rules, edits files, runs tests, and shows diffs for review.

**Does it only build web apps?**
No — the editor and agent handle general development in Python, Java, Go, Rust, C++, TypeScript, PHP, C#, Kotlin, Shell, and more. The design, preview, and deploy integrations are strongest for web and mini-program stacks.

**Where does my code run?**
Your project stays local unless you choose to deploy it or connect a cloud service. Model requests go to the selected provider, and permission rules decide what the agent may read, modify, or execute.

**Can I use it from VS Code or JetBrains?**
Yes — the companion plugin brings chat and agent features to VS Code and JetBrains IDEs and shares login, models, MCP configuration, and permissions across forms.

**Does the CLI share conversations with the IDE?**
Yes — `buddycn --cli` opens the same conversation in a terminal UI, and ACP v2 allows third-party clients to attach to an active session.

---

## 🗺️ Roadmap

- [ ] Smarter multi-agent team templates with built-in QA handoff
- [ ] Local/offline model routing and response caching
- [ ] Shared team rule and skill packs across workspaces
- [ ] More Mini Program and cross-platform build targets
- [ ] Expanded security scan rules and one-click compliance reports
- [ ] Community marketplace for Skills and component libraries

---

<p align="center">
  <a href="https://share.google/yw1DogEPtlnf9J3zD">
    <img src="https://github.com/user-attachments/assets/6a615ddf-3207-4a6c-815e-86abc21caae6" width="217" height="40" alt="btn-duo-star (7)">
  </a>
</p>

<p align="center">
  <b>⭐ Describe it. Build it. Preview it. Ship it.</b><br>
  <i>Idea. Design. Code. Deploy.</i>
</p>