# Planning LLM Wiki Scaffold Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Create a folder-based planning workspace with a separate LLM Wiki layer and clear agent operating rules.

**Architecture:** Root files explain the repository and agent behavior. `planning/` holds human-facing planning artifacts. `llm-wiki/` holds raw sources and LLM-maintained synthesis.

**Tech Stack:** Markdown, Mermaid, Git.

---

## File Structure

- Create: `AGENTS.md` for repository-level LLM rules and index.
- Modify: `README.md` to point users to the workspace entry points.
- Create: `planning/index.md` for planning artifact navigation.
- Create: `planning/user-flows/index.md` and `planning/user-flows/_template.md`.
- Create: `planning/requirements/index.md`.
- Create: `planning/screens/index.md`.
- Create: `planning/decisions/index.md`.
- Create: `llm-wiki/index.md`, `llm-wiki/log.md`, `llm-wiki/raw/README.md`, and `llm-wiki/wiki/index.md`.
- Create: `llm-wiki/wiki/concepts/README.md`, `llm-wiki/wiki/entities/README.md`, `llm-wiki/wiki/decisions/README.md`, and `llm-wiki/wiki/open-questions.md`.
- Create: `llm-wiki/templates/source-note.md`, `llm-wiki/templates/wiki-page.md`, and `llm-wiki/templates/decision-note.md`.

### Task 1: Root Guidance

**Files:**
- Create: `AGENTS.md`
- Modify: `README.md`

- [ ] **Step 1: Add root repository guidance**

Write `AGENTS.md` with the repository map, Karpathy 4 principles, planning workflow, LLM Wiki workflow, Mermaid rules, naming rules, and update checklist.

- [ ] **Step 2: Update root README**

Point to `AGENTS.md`, `planning/index.md`, and `llm-wiki/index.md`. Include a Mermaid diagram showing raw sources flowing into the LLM Wiki and then into planning artifacts.

- [ ] **Step 3: Verify root guidance**

Run: `rg -n "Karpathy|llm-wiki|planning/user-flows|mermaid" README.md AGENTS.md`

Expected: matches show all core entry points and rules.

### Task 2: Planning Workspace

**Files:**
- Create: `planning/index.md`
- Create: `planning/user-flows/index.md`
- Create: `planning/user-flows/_template.md`
- Create: `planning/requirements/index.md`
- Create: `planning/screens/index.md`
- Create: `planning/decisions/index.md`

- [ ] **Step 1: Create planning index**

Document where user flows, requirements, screens, and decisions live. Include a Mermaid map of artifact relationships.

- [ ] **Step 2: Create user-flow template**

Provide sections for objective, actors, entry points, preconditions, main flow, alternate flows, edge cases, Mermaid flowchart, sequence diagram, and completion criteria.

- [ ] **Step 3: Create supporting indexes**

Add focused index files for requirements, screens, and decisions.

- [ ] **Step 4: Verify planning links**

Run: `rg -n "user-flows|requirements|screens|decisions|flowchart|sequenceDiagram" planning`

Expected: matches show the planning structure and Mermaid examples.

### Task 3: LLM Wiki Workspace

**Files:**
- Create: `llm-wiki/index.md`
- Create: `llm-wiki/log.md`
- Create: `llm-wiki/raw/README.md`
- Create: `llm-wiki/wiki/index.md`
- Create: `llm-wiki/wiki/concepts/README.md`
- Create: `llm-wiki/wiki/entities/README.md`
- Create: `llm-wiki/wiki/decisions/README.md`
- Create: `llm-wiki/wiki/open-questions.md`
- Create: `llm-wiki/templates/source-note.md`
- Create: `llm-wiki/templates/wiki-page.md`
- Create: `llm-wiki/templates/decision-note.md`

- [ ] **Step 1: Create LLM Wiki index and log**

Explain that LLM Wiki is a support layer, not a final planning artifact. Add an initial setup log entry for 2026-06-04.

- [ ] **Step 2: Create raw and wiki guidance**

Document that raw sources are immutable and wiki pages are maintained synthesis.

- [ ] **Step 3: Create reusable templates**

Add templates for source notes, wiki pages, and decision notes.

- [ ] **Step 4: Verify LLM Wiki structure**

Run: `rg -n "raw|wiki|log|source|open questions|decision" llm-wiki`

Expected: matches show raw/source guidance, wiki maintenance rules, and templates.

### Task 4: Final Verification

**Files:**
- Inspect all created Markdown files.

- [ ] **Step 1: List tracked workspace files**

Run: `find . -path './.git' -prune -o -type f -print | sort`

Expected: output includes root guidance, planning indexes, LLM Wiki indexes, templates, design doc, and this plan.

- [ ] **Step 2: Check for incomplete placeholder language**

Run: `rg -n "T[B]D|T[O]DO|f[i]ll in|작성\\s*예정" . --glob '!.git/**'`

Expected: no accidental placeholders.

- [ ] **Step 3: Check git status**

Run: `git status --short`

Expected: new Markdown files and README modification are visible.
