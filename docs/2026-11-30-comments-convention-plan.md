# Comments Convention Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a guidance-only comments convention (`references/comments.md`) wired into both author-time skills, released as 2.1.0.

**Architecture:** One new reference file, read by `ui5-conventions` and `cap-conventions` like the existing references. No audit check, hook or config. Tests assert the reference's key rules and that both skills link it.

**Tech Stack:** Markdown, Node `node:test`. Run all tests with `npm test`. To filter, put the flag before the glob: `node --test --test-name-pattern="comments" "test/**/*.test.mjs"` (`npm test -- <flag>` appends after the glob and filters nothing).

**Spec:** `docs/2026-11-30-comments-convention-design.md`

## Global Constraints

- Guidance only: no audit check, no config file, no hook change, no change to `conventions-audit`.
- `references/comments.md` is at most 70 lines, including title and example.
- "No real project data" is stated once and covers every comment kind. It names categories only (system or tenant IDs, people's names, emails, internal hostnames or URLs, customer names). It contains no concrete example data: use `<system-id>`, `<name>`, `<email>`. No real system ids appear anywhere in the repo.
- Every `@tag` in the reference is preceded by a space or a backtick.
- Comments follow the project's existing language, English only when the codebase has none.
- Scope: `.ts`, `.js`, `.cds`, UI5 XML views (`<!-- -->`), tests included.
- `@namespace` applies to classes that extend a UI5 class: `/** @namespace <app>.<folder> */` directly above the class (`Component.ts` -> `<app>`, `controller/Main.controller.ts` -> `<app>.controller`). A TSDoc summary goes in the same block above the tag. Plain helper classes need none.
- Module comment: a `/** */` block of one to three sentences, then a blank line, before the first import or declaration, only when purpose is unclear from name and folder. It says what the module owns and what it deliberately does not do. `PriceView.controller.ts` needs none.
- Existing comments are not rewritten; Claude may mention offenders.
- Version 2.0.0 -> 2.1.0 in `package.json` and `.claude-plugin/plugin.json`; leave `.claude-plugin/marketplace.json` (0.1.0) alone.
- `main` is protected: work on a branch, merge via PR. Commit steps run only when the user has asked for commits.

## Review Focus

- Reference grows past 70 lines: a line-count test pins it. If over, trim the TSDoc section to 6-8 lines and merge the file-comment bullets first.
- Reference embeds real-looking data: a test rejects an email-shaped string and a system-id-shaped token (`D` plus two digits) or `TEST`.
- `@namespace` written as "every class": a test rejects `every class` not followed by `that extends`.
- cap skill still tells Claude to write a header comment: a test rejects `in a header comment`.
- Skill links drift (one skill forgets the reference, or the bullets differ): a test pins both with the identical bullet.

---

### Task 0: Branch

- [ ] **Step 1:** In the repository root run `git switch -c feat/comments-convention`. Expected: on the new branch, based on `main`.

### Task 1: The reference

**Files:**
- Create: `references/comments.md`
- Modify: `test/references.test.mjs` (add to `REQUIRED`, add three tests)

**Interfaces:**
- Produces: `references/comments.md`, relative path used verbatim by Task 2.

- [ ] **Step 1: Write the failing tests**

Add to `REQUIRED` in `test/references.test.mjs` the entry `"references/comments.md"` with needles: `moved to another system`, `investigation`, `commented-out`, `banner`, `licence`, `existing language`, `not rewrite`, `@namespace`, `extends a UI5 class`, `@ts-expect-error`, `@ts-ignore`, `ui5lint-disable`, `@Core.Description`, `TSDoc`, `<!--`, `TODO`, `credentials.path`. Each multi-word needle must sit on one line of the file (no hard wrap inside it).

Append three tests:
- `references/comments.md stays within 70 lines`: line count `<= 70`.
- `references/comments.md contains no real-looking project data`: `assert.doesNotMatch(text, /[\w.-]+@[\w-]+\.[a-z]{2,}\b/i)` and `assert.doesNotMatch(text, /\b(D\d{2}|TEST)\b/)`.
- `references/comments.md scopes @namespace to UI5 subclasses`: `assert.doesNotMatch(text, /every class\b(?! that extends)/)`.

- [ ] **Step 2: Run to verify failure**

Run: `node --test --test-name-pattern="comments" "test/**/*.test.mjs"`
Expected: FAIL (file missing).

- [ ] **Step 3: Write `references/comments.md`**

Title `# Comments`. Order: the one test (a comment must still be true and useful if the project were renamed and moved to another system); rules list per the design (why not what, short, no real data, no investigation output, TODO/FIXME only with a reason, no commented-out code, backend ids in `credentials.path`, project's existing language, existing comments: Do not rewrite them, only mention); then one example block directly after the rules, bad `// <system-id>: found 3 matches in X, ask <name>` against good `// Retries once: the backend drops idle connections.`; then `## File comments`, `## Tooling comments` (`@namespace`, directives with `@ts-expect-error` not `@ts-ignore` and one line or rule only, CDS doc comments becoming `@Core.Description` so treat as public, `//` for internal notes, `@title` for labels), `## Documenting functions (TSDoc)` (write one when the signature does not tell a caller what they need: non-obvious purpose, contract, business rule; summary first, `@param`/`@returns`/`@throws` only when they add something; no `{string}`, no `@public`/`@private`; trivial getters, delegating handlers and private one-liners need none). Scope sentence names `.ts`, `.js`, `.cds`, XML views (`<!--`). Licence header only if the project requires one. Write the file, run `wc -l references/comments.md`, trim to at most 70.

- [ ] **Step 4: Run to verify pass**

Run: `npm test`
Expected: all tests pass.

- [ ] **Step 5: Commit** (if the user asked for commits)

```bash
git add references/comments.md test/references.test.mjs
git commit -m "feat: add comments convention reference"
```

### Task 2: Wire into skills and README

**Files:**
- Modify: `skills/ui5-conventions/SKILL.md` and `skills/cap-conventions/SKILL.md` (append to the "Before creating a file" list; `cap-conventions` line 63)
- Modify: `README.md` (rules list, lines 50-55)
- Test: `test/skills.test.mjs`

**Interfaces:**
- Consumes: `references/comments.md` (Task 1).

- [ ] **Step 1: Write the failing tests** in `test/skills.test.mjs`

- `author-time skills point at the comments reference`: for `ui5-conventions` and `cap-conventions`, SKILL.md text includes the literal line ``- **Any comment or doc comment** — `references/comments.md` ``.
- `no skill or reference asks for a header comment`: every `skills/*/SKILL.md` and `references/*.md` `doesNotMatch /header\s+comment/i` (whitespace tolerant, because the phrase wraps in `naming-cap.md`; the ban is deliberate).
- `the <skill> description covers writing comments` for both skills: the frontmatter parses (one-line description) and the description matches `/comment/`.

- [ ] **Step 2: Run to verify failure**

Run: `node --test --test-name-pattern="comments|header comment" "test/**/*.test.mjs"`
Expected: FAIL on both.

- [ ] **Step 3: Edit**

- Both SKILL.md: append the literal bullet above as the last bullet of "Before creating a file".
- `cap-conventions/SKILL.md:63`: "Keep the backend service id in `credentials.path` and in a header comment." becomes "Keep the backend service id in `credentials.path`."
- `README.md`: add `` - [`references/comments.md`](references/comments.md) `` to the rules list.

- [ ] **Step 4: Run to verify pass**

Run: `npm test`
Expected: all tests pass.

- [ ] **Step 5: Commit** (if the user asked for commits)

```bash
git add skills README.md test/skills.test.mjs
git commit -m "feat: link the comments reference from both skills"
```

### Task 3: Release 2.1.0

**Files:**
- Modify: `package.json`, `.claude-plugin/plugin.json` (`"version"`)

- [ ] **Step 1:** Set both versions to `2.1.0`. Do not touch `marketplace.json`.
- [ ] **Step 2:** Run `npm test`. Expected: all tests pass. No test change is needed: `test/manifest.test.mjs` only checks that the two versions match.
- [ ] **Step 3: Commit** (if the user asked for commits)

```bash
git add package.json .claude-plugin/plugin.json
git commit -m "chore: release 2.1.0"
```
