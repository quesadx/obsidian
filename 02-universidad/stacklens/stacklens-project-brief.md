# StackLens

## Project Brief

**StackLens** is a local-first desktop cockpit for software engineering projects.

It scans local repositories, detects their technology stack, reads Git state, identifies useful project commands, stores notes and tasks, and generates clean Markdown context packs that can be used with AI coding tools.

The main idea is simple:

> Developers already have many projects, notes, commands, branches, errors, and deadlines scattered across terminals, editors, Git repos, README files, Nix flakes, and task lists. StackLens brings that context into one local workspace.

StackLens is not another AI chatbot. It is not another project-management SaaS. It is not a cloud dashboard.

It is a **local engineering workspace** that helps a developer understand their projects faster and prepare better context for AI-assisted development.

---

## One-Sentence Description

**StackLens is a Rust/Tauri local-first developer cockpit that indexes local repositories, analyzes Git and Nix project state, stores project notes/tasks/runbooks in SQLite, and exports structured AI context packs for coding agents and LLM-assisted development.**

---

## Why This Project Is Worth Building

Modern software engineering is becoming more context-heavy.

A developer often needs to know:

- which projects exist locally
- which branch each project is on
- which files changed recently
- which commands run the project
- whether a project uses Nix, Docker, Node, Python, Go, Rust, or another stack
- what tasks are pending
- what notes or runbooks exist
- what context should be given to an AI coding assistant

AI coding tools are powerful, but they are only as good as the context they receive.

StackLens focuses on that missing layer:

```text
Local projects → structured project understanding → better developer workflow → better AI context
```

The value is not that StackLens generates code. The value is that StackLens helps organize the engineering context needed to write, debug, review, and explain code.

---

## Target User

The target user is a developer or systems engineering student who works across multiple local projects.

Example user profile:

- uses Git heavily
- works with several university/personal projects
- uses Nix or reproducible development environments
- uses AI coding assistants
- switches between frontend, backend, infrastructure, and documentation work
- wants a local tool instead of another cloud service

---

## Core Problem

Local development context is fragmented.

A project may have:

- a README
- a `flake.nix`
- a `package.json`
- a `docker-compose.yml`
- a `.env.example`
- a Git branch with uncommitted changes
- scripts in different files
- TODOs inside code
- notes in a separate app
- commands remembered only in shell history
- instructions pasted into AI tools manually

StackLens turns this scattered information into a structured local profile for each project.

---

## Core Product Idea

StackLens lets the user add one or more local folders, such as:

```text
~/Projects
~/Documents/university
~/dotfiles
~/code
```

Then it scans those folders and detects software projects.

For each project, StackLens builds a local profile containing:

- project name
- path
- detected stack
- Git branch
- Git status
- recent commits
- dirty files
- important config files
- detected commands
- Nix flake information
- Docker Compose presence
- notes
- tasks
- runbooks
- generated AI context packs

Everything is stored locally in SQLite.

---

## What StackLens Is Not

Version 1 should stay focused.

StackLens is **not**:

- a full IDE
- a replacement for VS Code, Zed, Helix, or Neovim
- a Jira clone
- a Git GUI
- an AI agent
- a cloud sync app
- a SaaS product
- a Kubernetes platform
- a full MCP implementation
- a terminal emulator
- a package manager

It should integrate useful project context, not replace existing tools.

---

## Why the Name “StackLens”

The name has two parts:

- **Stack**: the technologies, files, services, commands, and environments that make up a software project.
- **Lens**: a focused way to inspect, understand, and explain that project.

The name fits the purpose:

```text
StackLens = a clear view into your software stack
```

It is short, technical, and suitable for a personal engineering tool.

---

## Recommended Technology Stack

### Desktop Framework

Use **Tauri v2**.

Tauri is a good fit because it allows building a native desktop app with a Rust backend and a web frontend.

### Backend/Core

Use **Rust**.

Rust is justified here because StackLens is a local desktop tool that interacts with:

- the filesystem
- local processes
- Git commands
- SQLite
- structured data
- native app packaging

This is a better Rust use case than a normal CRUD web app.

### Frontend

Use **React + TypeScript**.

The frontend should be simple and practical:

- project sidebar
- project detail page
- tables
- forms
- Markdown preview
- task list
- context pack export

### Database

Use **SQLite**.

SQLite fits because the app is local-first and does not need a server database.

### Reproducibility

Use **Nix**.

The project should include a `flake.nix` for a reproducible development environment.

### Suggested Stack Summary

```text
App framework: Tauri v2
Core/backend: Rust
Frontend: React + TypeScript
Database: SQLite
Styling: simple CSS or Tailwind
Dev environment: Nix flake
Project metadata: Git commands + filesystem scanning
Export format: Markdown
```

---

## Main Features for Version 1

Version 1 should include only the features that make the app useful and realistic in 20 days.

### 1. Folder Scanner

The user selects folders to scan.

StackLens recursively detects projects by looking for files such as:

```text
.git
flake.nix
package.json
pnpm-workspace.yaml
go.mod
Cargo.toml
pyproject.toml
requirements.txt
docker-compose.yml
README.md
.env.example
```

The scanner should create a project entry for each detected repository or software folder.

### 2. Stack Detection

StackLens should detect the project type.

Examples:

```text
package.json        → Node/TypeScript project
pnpm-workspace.yaml → pnpm monorepo
pyproject.toml      → Python project
go.mod              → Go project
Cargo.toml          → Rust project
flake.nix           → Nix project
docker-compose.yml  → Docker Compose project
```

A project can have multiple detected technologies.

Example:

```text
SIPROCU
Detected stack:
- Python
- FastAPI
- React
- Docker Compose
- Nix
```

### 3. Git Snapshot

For Git projects, StackLens should collect read-only Git information.

Safe commands:

```bash
git branch --show-current
git status --porcelain
git log --oneline -n 10
git diff --stat
git remote -v
```

StackLens should show:

- current branch
- dirty file count
- untracked file count
- recent commits
- changed files
- remote URL
- last commit date

No destructive Git commands should be included in version 1.

### 4. Project Detail Page

Each project should have a detail page with:

- project name
- local path
- detected stack
- Git state
- recent commits
- important files
- detected commands
- notes
- tasks
- runbooks
- context pack button

This is the main workspace view.

### 5. Notes, Tasks, and Runbooks

Each project can have local notes.

Examples:

```text
Note:
Firebase login currently uses this auth domain.

Task:
Fix Docker Compose environment variable defaults.

Runbook:
1. nix develop
2. docker compose up --build
3. pnpm dev
```

Keep this simple. No kanban board is needed in version 1.

Minimum task fields:

- title
- status
- optional due date
- created date

Minimum note fields:

- title
- body
- created date

Minimum command/runbook fields:

- label
- command
- working directory
- description

### 6. Nix Project Inspector

If a project contains `flake.nix`, StackLens should mark it as a Nix-enabled project.

Version 1 can show:

- `flake.nix` exists
- project is probably reproducible
- suggested commands:
  - `nix develop`
  - `nix flake show`
  - `nix flake check`

Optional manual command:

```bash
nix flake show
```

This should only run when the user clicks a button.

### 7. AI Context Pack Generator

This is the main differentiating feature.

StackLens should generate a Markdown file that summarizes the project for use with AI coding tools.

The generated file should include:

```markdown
# Project Context Pack

## Project
Name, path, detected stack.

## Current Git State
Branch, dirty files, recent commits.

## Important Files
README, config files, package files, Docker/Nix files.

## Project Commands
Detected commands and user-saved runbooks.

## Notes
User-written notes.

## Current Tasks
Pending tasks.

## Suggested AI Prompt
A clean prompt that can be pasted into ChatGPT, OpenCode, Claude Code, Gemini, etc.
```

This feature turns StackLens into a practical bridge between local development and AI-assisted engineering.

---

## Example AI Context Pack Output

````markdown
# Project Context Pack: SIPROCU

## Summary
SIPROCU is a university laboratory management system with a Python backend and React frontend.

## Detected Stack
- Python
- FastAPI
- React
- Docker Compose
- Nix

## Git State
Current branch: dev
Dirty files: 7
Recent commits:
- fix docker compose env defaults
- add auth middleware
- update sidebar layout

## Important Files
- flake.nix
- docker-compose.yml
- apps/api/pyproject.toml
- apps/web/package.json
- README.md

## Useful Commands
```bash
nix develop
docker compose up --build
pnpm dev
```

## Current Tasks
- Fix backend environment variable loading
- Review Docker Compose volumes
- Validate login redirect flow

## Suggested AI Prompt
You are working on this project. Use the stack, commands, Git state, and tasks below to understand the current context before making changes. Prefer simple, maintainable code and avoid unnecessary dependencies.
````

---

## User Interface Structure

The UI should be clean and minimal.

### Sidebar

Shows detected projects.

Each item can show:

- project name
- stack icon/text
- dirty status
- last scanned time

### Main Project View

Sections:

```text
Overview
Git
Files
Commands
Notes
Tasks
Context Pack
```

### Context Pack View

Shows:

- generated Markdown preview
- copy button
- export `.md` button

### Search

A simple search bar should filter projects by:

- name
- path
- detected stack
- notes
- tasks

---

## Data Model

Use SQLite with a small schema.

### projects

```sql
CREATE TABLE projects (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  path TEXT NOT NULL UNIQUE,
  detected_stack TEXT NOT NULL,
  has_git INTEGER NOT NULL DEFAULT 0,
  has_nix INTEGER NOT NULL DEFAULT 0,
  has_docker INTEGER NOT NULL DEFAULT 0,
  last_scanned_at TEXT
);
```

### git_snapshots

```sql
CREATE TABLE git_snapshots (
  id TEXT PRIMARY KEY,
  project_id TEXT NOT NULL,
  branch TEXT,
  dirty_count INTEGER NOT NULL DEFAULT 0,
  untracked_count INTEGER NOT NULL DEFAULT 0,
  latest_commit TEXT,
  latest_commit_date TEXT,
  diff_stat TEXT,
  created_at TEXT NOT NULL,
  FOREIGN KEY(project_id) REFERENCES projects(id)
);
```

### notes

```sql
CREATE TABLE notes (
  id TEXT PRIMARY KEY,
  project_id TEXT NOT NULL,
  title TEXT NOT NULL,
  body TEXT NOT NULL,
  created_at TEXT NOT NULL,
  updated_at TEXT NOT NULL,
  FOREIGN KEY(project_id) REFERENCES projects(id)
);
```

### tasks

```sql
CREATE TABLE tasks (
  id TEXT PRIMARY KEY,
  project_id TEXT NOT NULL,
  title TEXT NOT NULL,
  status TEXT NOT NULL,
  due_date TEXT,
  created_at TEXT NOT NULL,
  updated_at TEXT NOT NULL,
  FOREIGN KEY(project_id) REFERENCES projects(id)
);
```

### commands

```sql
CREATE TABLE commands (
  id TEXT PRIMARY KEY,
  project_id TEXT NOT NULL,
  label TEXT NOT NULL,
  command TEXT NOT NULL,
  working_dir TEXT,
  description TEXT,
  created_at TEXT NOT NULL,
  FOREIGN KEY(project_id) REFERENCES projects(id)
);
```

### context_packs

```sql
CREATE TABLE context_packs (
  id TEXT PRIMARY KEY,
  project_id TEXT NOT NULL,
  content TEXT NOT NULL,
  created_at TEXT NOT NULL,
  FOREIGN KEY(project_id) REFERENCES projects(id)
);
```

---

## Suggested Repository Structure

```text
stacklens/
  src-tauri/
    src/
      main.rs
      commands/
        scan.rs
        git.rs
        projects.rs
        notes.rs
        tasks.rs
        context_pack.rs
      core/
        scanner.rs
        stack_detector.rs
        git_snapshot.rs
        context_builder.rs
      db/
        mod.rs
        migrations/
      models/
        project.rs
        note.rs
        task.rs
        command.rs
  src/
    app/
    components/
    pages/
      ProjectsPage.tsx
      ProjectDetailPage.tsx
      ContextPackPage.tsx
    lib/
      api.ts
      types.ts
  docs/
    architecture.md
    local-first-design.md
    ai-context-packs.md
    adr/
      0001-use-rust-tauri-sqlite.md
      0002-local-first-no-cloud.md
  flake.nix
  package.json
  README.md
```

---

## 20-Day Build Plan

### Days 1-2: Project Setup and Rust/Tauri Basics

Goals:

- create Tauri app
- add React + TypeScript frontend
- add SQLite library
- create Nix flake
- create initial README

Learn only what is needed:

- Rust structs
- `Result`
- error handling
- `serde`
- Tauri commands
- filesystem reads
- running safe subprocesses

Deliverable:

```text
App opens successfully.
Frontend can call one Rust command.
SQLite connection works.
```

### Days 3-5: Folder Scanner and Stack Detection

Goals:

- scan selected folder
- detect projects
- detect stack files
- store projects in SQLite
- show detected projects in sidebar

Deliverable:

```text
User selects a folder.
StackLens detects projects and displays them.
```

### Days 6-8: Git Integration

Goals:

- read current branch
- count dirty files
- list recent commits
- collect diff stat
- store Git snapshots
- show Git state in project detail page

Deliverable:

```text
Project page shows branch, dirty file count, recent commits, and changed files.
```

### Days 9-10: Project Detail Page

Goals:

- build project overview UI
- show detected stack
- show important files
- show Git state
- add rescan button

Deliverable:

```text
Each project has a useful detail page.
```

### Days 11-12: Notes, Tasks, and Commands

Goals:

- add project notes
- add project tasks
- add saved commands/runbooks
- persist everything in SQLite

Deliverable:

```text
User can store project-specific notes, tasks, and commands.
```

### Days 13-15: AI Context Pack Generator

Goals:

- generate Markdown context pack
- include project metadata
- include Git state
- include notes/tasks/commands
- include detected stack
- include suggested AI prompt
- copy/export context pack

Deliverable:

```text
User can generate and export a useful Markdown context pack.
```

### Days 16-17: Nix Inspector

Goals:

- detect `flake.nix`
- mark Nix-enabled projects
- show suggested Nix commands
- optionally run `nix flake show` manually

Deliverable:

```text
StackLens recognizes Nix projects and gives useful Nix project context.
```

### Days 18-19: Polish

Goals:

- search/filter projects
- improve empty states
- improve error handling
- add keyboard shortcuts
- refine UI
- test on real repos

Deliverable:

```text
The app feels usable on real local projects.
```

### Day 20: Portfolio Finish

Goals:

- write final README
- add screenshots
- add demo GIF/video
- write architecture docs
- add CV description
- clean repo history

Deliverable:

```text
Project is ready to publish on GitHub and mention on CV.
```

---

## Minimum Viable Version

The minimum acceptable version must include:

```text
- Tauri desktop app
- Rust backend commands
- React + TypeScript UI
- SQLite storage
- local folder scanner
- project stack detection
- Git status snapshot
- project notes/tasks
- AI context pack generator
- Markdown export
- Nix flake for development
- README with screenshots
```

If those exist, the project is complete enough for version 1.

---

## Optional Version 2 Features

Only after version 1 is complete:

- MCP server integration
- shell history import
- file watcher
- calendar/deadline integration
- GitHub issue sync
- Azure DevOps work item sync
- local embeddings for semantic search
- project health score
- command runner with safety prompts
- encrypted notes
- cross-device sync
- plugin system

---

## Technical Risks

### Risk: Rust takes too long

Mitigation:

- keep Rust code simple
- use Tauri commands as the backend API
- avoid complex async unless necessary
- avoid building a plugin system in v1

### Risk: UI takes too much time

Mitigation:

- use plain layouts
- use tables and cards
- avoid animations
- avoid complex design systems

### Risk: scanner becomes too complex

Mitigation:

- detect only common files
- do not parse every language deeply
- do not index full code contents in v1

### Risk: context packs become too large

Mitigation:

- summarize metadata
- include selected files only
- limit recent commits
- limit directory tree depth

---

## What This Project Teaches

StackLens teaches useful engineering skills.

### Rust

- filesystem access
- command execution
- error handling
- data modeling
- serialization
- SQLite integration
- desktop backend design

### Frontend

- React state management
- TypeScript types
- table/detail UI
- Markdown preview
- desktop app UX

### Systems Engineering

- local-first design
- project indexing
- Git integration
- Nix integration
- safe command boundaries
- reproducible development
- structured technical documentation

### AI-Adjacent Engineering

- context engineering
- prompt packaging
- AI workflow support
- tool-assisted development
- human-in-the-loop automation

---

## Why This Works as a CV Project

StackLens is stronger than a normal CRUD app because it combines several practical engineering areas:

- native desktop development
- Rust
- local-first software
- SQLite
- Git integration
- Nix integration
- AI-assisted development workflows
- Markdown generation
- real-world developer tooling

It also solves a problem that is easy to explain:

> I built a desktop tool that scans my local software projects, understands their stack and Git state, lets me track notes/tasks/runbooks, and generates structured context packs for AI coding assistants.

That explanation is clear, useful, and current.

---

## CV Description

Short version:

```text
Built StackLens, a Rust/Tauri local-first desktop workspace that scans local repositories, detects tech stacks and Nix flakes, tracks Git state, stores project notes/tasks in SQLite, and exports structured Markdown context packs for AI-assisted development.
```

Longer version:

```text
Designed and implemented StackLens, a local-first developer cockpit using Rust, Tauri, React, TypeScript, SQLite, and Nix. The app indexes local repositories, detects project stacks, analyzes Git status, recognizes Nix flakes, manages project notes/tasks/runbooks, and generates structured AI context packs to improve LLM-assisted software development workflows.
```

Technical version:

```text
Built a cross-platform local-first desktop application with Rust/Tauri and React/TypeScript, using SQLite for embedded persistence. Implemented filesystem-based project discovery, Git state analysis, Nix flake detection, local task/runbook storage, and Markdown context-pack generation for AI coding workflows.
```

---

## GitHub README Opening

```markdown
# StackLens

StackLens is a local-first desktop cockpit for software engineering projects.

It scans local repositories, detects tech stacks, reads Git state, recognizes Nix flakes, stores project notes/tasks/runbooks, and generates structured Markdown context packs for AI coding assistants.

The goal is to make local development context visible, searchable, and reusable.
```

---

## Final Scope Statement

StackLens version 1 is successful if it lets a developer:

1. scan local folders,
2. discover software projects,
3. inspect each project’s stack and Git state,
4. store project-specific notes, tasks, and commands,
5. detect Nix-enabled projects,
6. generate a clean Markdown AI context pack,
7. export that context pack for use with AI coding tools.

That is realistic in 20 days, useful after the project is finished, and strong enough to add to a CV.
