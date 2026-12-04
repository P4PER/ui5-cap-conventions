# Comments

Applies to `.ts`, `.js`, `.cds` and UI5 XML views (`<!-- -->`), tests included.

Tooling comments follow SAP and tool documentation. The remaining rules are a
team convention, not an SAP standard. A project's own comment conventions
override them.

The one test: a comment must still be true and useful if the project were
renamed and moved to another system.

- Say why, not what. The code already says what.
- Keep it short. One line beats a paragraph.
- No real data: system or tenant IDs, people's names, emails, internal
  hostnames or URLs, customer names. Use a placeholder or leave it out.
  Public documentation links are fine.
- No investigation output: findings, match counts, who was asked. That
  belongs in the ticket or the commit message.
- No ticket numbers or issue links (`JIRA-123`, `#45`). Git history and the
  PR link the code to its ticket.
- `TODO` and `FIXME` only with a reason, never just a ticket number.
- No commented-out code. Version control remembers it.
- Backend service ids live in `credentials.path` (CAP), never in a comment.
- Write in the project's existing language; English only when it has none.
- Existing comments: do not rewrite them, only mention offenders.

```ts
// <system-id>: found 3 matches in X, ask <name>      // bad
// Retries once: the backend drops idle connections.  // good
```

## File comments

- Module comment: a `/** */` block of one to three sentences, then a blank
  line, before the first import or declaration. Write it only when purpose is
  unclear from name and folder. Say what the module owns and what it
  deliberately does not do. `PriceView.controller.ts` needs none.
- No banner, author, date or change log, and no repeated file name. Git
  records history.
- A licence header only if the project requires one; never invent one.

## Tooling comments

Tooling comments are instructions to a tool, so the no-banner and
no-commented-out-code rules do not apply to them.

- `@namespace`: a class that extends a UI5 class carries
  `/** @namespace <app>.<folder> */` directly above it (`Component.ts` gives
  `<app>`, `controller/Main.controller.ts` gives `<app>.controller`). Put a
  TSDoc summary in the same block above the tag. It must match the app id
  plus folder path; never drop or invent one. Plain helper classes need none.
- Directives: `@ts-expect-error`, not `@ts-ignore`; also `ui5lint-disable`
  and `eslint-disable`. One line or one rule only, no file-wide disables, with
  a short reason after the directive (for `eslint-disable`, ` -- reason`).
- CDS doc comments (`/** */`) can become `@Core.Description`, so treat
  them as public text. Use `//` for internal notes and `@title` for labels.

## Documenting functions (TSDoc)

Write one when the signature does not tell a caller what they need: a
non-obvious purpose, a contract, a business rule.

- Summary first. `@param`, `@returns` and `@throws` only when they add
  something the name and type do not.
- Do not restate the name. Good: `/** Price in cents; null means no list price. */`
- Contract examples: units, allowed ranges, what null or undefined mean, side
  effects, thrown errors. For a business rule, state the rule and why it exists.
- No `{string}` types, no `@public` or `@private`.
- Trivial getters, delegating handlers and private one-liners need none.
