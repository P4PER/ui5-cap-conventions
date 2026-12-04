# Comments convention — design

## Intent and why
Claude writes real project data into code comments: system names and ids (such as a dev or test system),
people's names and email addresses, and results it found while searching. Those
comments go stale, leak data into the repo, and add noise. The plugin has no
rule about comments. Add one that keeps comments simple and still follows
best practice.

## Goals
- A short `references/comments.md` (hard limit: 70 lines) that both skills
  point to.
- One test for every comment: *it must still be true and useful if the project
  were renamed and moved to another system.*
- Say each rule once. "No real data" appears in one place and covers every
  kind of comment, including file, doc and CDS comments.

## Non-goals
- Guidance only: no audit check, no config file, no forbidden-terms list, no
  hook change, no change to `conventions-audit`.
- No rules for CDS annotations. No requirement to document every function.
- Existing comments are not rewritten. When editing a file Claude may mention
  offending comments, as the skills already do for naming drift.

## Anti-goals
- A long style guide.
- Doc comments that only repeat names or types, or blanket "document
  everything".

## Scope
Comments in `.ts`, `.js`, `.cds` and UI5 XML views (`<!-- -->`), tests
included. Comments are written in the project's existing language: match the
language of the comments already in the codebase, and use English only when
there are none.

## Rules (content of `references/comments.md`)
Tooling comments follow SAP and tool documentation; the remaining rules are a
team convention, not an SAP standard, and a project's own comment conventions
override them (tooling comments stay fixed).

- Comment *why*, not *what*. Skip what the code already says.
- Short, plain language.
- **No real project data:** system or tenant IDs, people's names, emails,
  internal hostnames or URLs, customer names. Public documentation links are
  fine.
- **No investigation output** ("found 3 matches in X", "API currently
  returns Y"). Findings belong in the commit or PR, not the code.
- No ticket numbers or issue links (`JIRA-123`, `#45`): git history and the
  PR link code to its ticket.
- `TODO`/`FIXME` only with a reason, never just a ticket number. No
  commented-out code.
- Backend service ids live in config (`credentials.path`), not in comments.
- One example block of a bad and a good comment, instead of more prose.

### File comments
- No banners: author, date, "created by", change logs, or the file name
  repeated. Git records history.
- A module comment (a `/** */` block, one to three sentences, followed by a
  blank line, before the first import or declaration) only when the file's
  purpose or boundary is not clear from its name and folder: what the module
  owns and what it deliberately does not do. `PriceView.controller.ts` needs
  none.
- A licence header only if the project requires one, kept as the project
  defines it. Never invent one.

### Tooling comments (never treat as noise)
These are instructions to a tool, so the "no commented-out code" and "no
banner" rules do not apply to them.
- **`@namespace` (UI5 TypeScript):** `/** @namespace <app>.<folder> */`
  directly above every class that extends a UI5 class (`Component.ts` ->
  `<app>`, `controller/Main.controller.ts` -> `<app>.controller`). The
  transpiler builds the UI5 class name from it, which is also what lets a
  controller extension be referenced by its full name. It must match the app
  id plus folder path. Never drop it or invent another. A TSDoc summary goes
  in the same block, above the tag. Plain helper classes need none.
- **Directives:** `@ts-expect-error` (not `@ts-ignore`), `eslint-disable` and
  `ui5lint-disable` only for one line or one rule, with a short reason. No
  file-wide disables.
- **CDS doc comments:** a `/** */` before a definition in a `.cds` file is
  stored as the CSN `doc` and can become `@Core.Description` in OData, so
  treat it as public: write it for API consumers. Use `//` for internal
  notes. For a short human-readable label use `@title`, not a doc comment.

### Documenting functions (TSDoc)
Write a doc comment when the signature alone does not tell a caller what they
need to know:
- an exported function, class or service method whose purpose is not obvious
  from its name and types;
- a non-obvious contract: units, allowed ranges, what `undefined` or `null`
  means, side effects, thrown errors, ordering requirements;
- a business rule, stating the rule and why it exists.

Format: a one-sentence summary first, then `@param` / `@returns` / `@throws`
only where they add something. Do not repeat TypeScript types (no `{string}`,
no `@public` / `@private`) and do not restate the name ("Gets the price" on
`getPrice`). Trivial getters, handlers that only delegate and private
one-liners need no doc.

## Touch points
- New `references/comments.md`.
- `skills/ui5-conventions/SKILL.md` and `skills/cap-conventions/SKILL.md`:
  add the reference to "Before creating a file" for any code file.
- `skills/cap-conventions/SKILL.md` line 63: "Keep the backend service id in
  `credentials.path` and in a header comment" becomes "... in
  `credentials.path`". The phrase also appears in
  `references/naming-cap.md` (lines 72-74, wrapped across two lines); both
  change.
- `README.md`: add the reference to the rules list.
- Tests, written first:
  - add `references/comments.md` to the `REQUIRED` map in
    `test/references.test.mjs` with rule keywords as needles (`why`,
    `@namespace`, `@ts-expect-error`, `TODO`, `credentials.path`). The
    reference has no check ids, so the check-id test is unaffected;
  - new test in `test/skills.test.mjs` that both SKILL.md files contain
    `references/comments.md`. No existing test constrains SKILL.md body text.
- Version 2.0.0 -> 2.1.0 (new guidance, minor) in `package.json` and
  `.claude-plugin/plugin.json`. Leave `.claude-plugin/marketplace.json`
  (0.1.0) alone, as in earlier releases.

## Approaches
1. Email-only audit check: reliable but misses system IDs and findings.
2. Email + patterns + per-project forbidden-terms list: catches system-id-style
   names but needs config and adds false positives.
3. Patterns only: no setup, system IDs slip through.
4. **Guidance only (chosen by the user):** one reference linked from both
   skills. Simplest. Cannot be enforced by the audit.

## Left to the builder
Exact wording, the good/bad example, and the test needles.
