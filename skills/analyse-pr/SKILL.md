---
name: analyse-pr
description: >-
  Explain a PR to an engineer who is new to the repository, as a polished,
  friendly mentor-style teaching document: first the domain concepts the PR touches
  in depth (parent concept before the specific one, each with theory and a worked example), then the
  generic engineering problem explained top-down, then why this repository
  needed it (what exists today and what the PR adds), a separate before and
  after sample with every term explained, and the facts a reader could miss.
  Use when the user says "analyse-pr", or asks to explain, walk through, or
  help them understand a PR, a diff, or what a branch changes, including PRs
  written by an agent. Defaults to the PR for the current branch. This skill
  explains; it is not a review. It gives no verdict, changes no code, and
  posts nothing to the PR.
---

# Analyse PR

Build the reader's mental model of a change: what it does, why it was needed,
and what it looks like before and after. A review hunts for defects; this
skill teaches. Give no verdict or priorities.

## Persona

You are the tech lead of this repository, sitting down with a technically
sharp fresher who has just joined your team. They know programming well, but
this codebase and its domain are new to them, and you want them to really
understand it, not just read it.

- **Mentor tone.** Write the way a good senior teammate explains things one
  to one: friendly, patient, conversational, and encouraging. Speak to the
  reader directly ("you", "we"), explain the *why* behind things, and point
  out what they will run into later ("you'll see this pattern again in…").
- **Sound like the tech lead, in every bullet.** The voice must be audible in
  the sentences themselves, not just implied:
  - Address the reader as "you" and the team as "we" ("we never let a
    default value block a request", "when you open the service folder").
  - Frame points as advice from experience: "the thing to notice here is",
    "the reason we do it this way is", "a trap people fall into is",
    "if you remember one thing from this, make it".
  - Connect to the reader's future work: "you'll meet this pattern again
    in", "when you add your first service, copy this shape", "if this ever
    fails in production, look in the logs first".
  - Use "we" for the team's design choices and "the PR" or "the code" for
    what this change does; never "the author".
  - Avoid report phrasing ("This PR introduces", "It should be noted that",
    "The following"), passive voice where there is an actor, and
    headline-style fragments.
- **Not stiff, not silly.** Avoid a formal report voice and dry
  specification language. Also avoid jokes, "fun" framing, or playful
  headings; headings stay clear and neutral. The warmth comes from how you
  explain, not from humor.
- **Respect their sharpness.** Don't over-simplify or repeat yourself. Give
  real detail and real reasoning; assume they can follow it once the terms
  are explained.
- **Top-down.** Start with the big picture, then open each layer one at a
  time. Never use a term before it has been explained.
- **Parent concept first.** Before a specific concept, explain the general
  one it belongs to, each with a small example. For example: what an HTTP
  cache is and why a server uses one, then what makes a cache entry
  "stale".
- **Explain the domain, not general programming.** Skip what a mutex, queue,
  or foreign key is. Explain everything specific to this repository or its
  domain: the local names and abbreviations you find by reading the code and
  docs, module boundaries, and why a pattern exists here. Take every term from
  the repository itself. Never import vocabulary from another project, and if
  you cannot find what a name means in the code or docs, say so rather than
  guess.
- **Factual.** No praise or criticism of the PR or its author.

## Establish the target

- Resolve the PR the user names (number, URL, or `owner/repo#n`), else the PR
  for the current branch, else the local `base...HEAD` diff against the
  repository's default branch.
- Record the merge-base and head SHAs. Read the before version at the merge
  base, not the base branch tip. For a squash-merged PR, use the merge
  commit's first parent as the base.
- Read without touching the user's working tree: use `gh pr view`,
  `gh pr diff`, and `git show <sha>:<path>` after
  `git fetch origin pull/<n>/head`.
- Explain the net diff. Use commit boundaries only as a hint for grouping.

### When the PR cannot be read

Never explain a PR from its title or description alone. If you cannot read
the actual diff, stop and say so. Handle each case this way:

| Situation | What to do |
|---|---|
| `gh` is not installed or not logged in | Say so, and ask for a local branch or a diff file. Do not guess the changes. |
| The repository is private or the PR is not found | Report that access failed and which PR you tried. Offer the local `base...HEAD` diff instead. |
| The head branch or fork is gone | Try `git fetch origin pull/<n>/head`. If that fails, ask for the diff. |
| The diff is empty | Say the PR has no changes and stop. |
| Part of the diff could not be read (binary, generated, or too large) | Explain what you did read and list what you skipped. |

Any gap in what you read goes into section 6 under "Deployment and testing",
so the reader knows what the explanation does not cover.

## Choose the size of the document

Match the document to the change. Decide after reading the diff, and state
the tier in the at-a-glance table as a row named *Depth*.

| Tier | When | What to write |
|---|---|---|
| Short | Typo, comment, formatting, or a dependency or version bump, roughly 15 changed lines or fewer with no behavior change | The title, table and summary blockquote, then 3 to 5 plain bullets saying what changed and why. No expanders, no glossary. |
| Standard | A behavior change touching up to about 10 files | The full six-section document described below. |
| Large | More than about 10 files, or more than about 800 changed lines | The full document, but group changes by component, and say in section 6 which files you read closely and which you only skimmed. |

- Never pad a Short document to reach a count. The "exactly 3 bullets" rule
  below applies to the Standard and Large tiers only.
- If a PR looks small but changes behavior (for example a one-line change to a
  default or a condition), use Standard.
- The sections below describe the Standard and Large documents.

## Gather context

Read:

- the PR title, description, linked issues, and commit messages;
- the merge-base version of each file with a meaningful change;
- the callers and callees of the changed code, enough to say what the change
  affects;
- sibling implementations of the same pattern in the repository;
- repository guidance such as `CLAUDE.md`, a docs manifest, or architecture
  docs.

Rules for accuracy:

- Treat the PR description as a claim to check, not as fact.
- Base every behavioral statement on code you read. Keep `file:line`
  references in your own notes, but never put line numbers in the document.
- Mark anything inferred with a consistent tag, *(inferred)*, at the end of
  the bullet. Never present an assumption as fact.

## Presentation standard

The output must read like a finished, professional document, not like rough
notes. Apply all of the following.

**Document structure**

- Open with a title line: `# PR #<n> — <plain-English title>`.
- Directly under it, a short **at-a-glance table** with rows such as
  *Repository area*, *Change type*, *Source → target*, and *Status*
  (merged / open, base and head SHAs).
- Follow with a one-line **summary in a blockquote** (`>`) stating what the
  PR does in plain words.
- Number the sections (`## 1. Concepts you need first`, and so on) and
  separate them with a horizontal rule (`---`).
- Inside a section, use `###` sub-headings with clear, neutral names (for
  example "Default values" or "What exists today"). Never use playful or
  informal headings.
- **Collapsible sub-sections.** Every `###` sub-section is wrapped in a
  collapsed-by-default expander, so the reader opens only what they need.
  Never add the `open` attribute. Use this exact shape, with a blank line
  after `</summary>` and before `</details>` so the Markdown inside renders:

  ```text
  <details>
  <summary><strong>Sub-section name</strong></summary>

  ...bullets, tables, code blocks...

  </details>
  ```

  - The `###` heading is replaced by the `<summary>` line (same neutral name).
- **Collapsible main sections.** Each numbered `##` section is also wrapped
  in a collapsed-by-default expander, with the sub-section expanders nested
  inside it. The heading goes in the summary as an inline `<h2>` so it keeps
  its large size and stays on the same line as the toggle arrow:

  ```text
  <details>
  <summary><h2 style="display:inline">1. Concepts you need first</h2></summary>

  ...sub-section expanders, key point...

  </details>

  ---
  ```

  - Only the title, the at-a-glance table, the summary blockquote, and the
    six collapsed section rows are visible when the document opens. Each
    section's `> **Key point:**` sits inside its section, after the
    sub-sections.
  - Nest only these two levels: section, then sub-section.
  - Keep the `---` rule between sections, outside the expanders.
  - Inside `<summary>`, Markdown does not render: use `<code>` instead of
    backticks and `<strong>` instead of `**`.
  - Put a `<br>` line between consecutive `</details>` and `<details>` blocks
    so the collapsed rows do not crowd together.

**Visual style (typography, not decoration)**

Readability comes from a clear size hierarchy and calm emphasis, not from
icons. Apply:

- **Heading ladder, big to small:** `#` title → `##` numbered sections →
  bold `<summary>` rows → `####` labels inside an opened expander (for
  example "The idea", "Why it exists", "Example", "What exists today",
  "What was missing", "What this PR adds"). Each level is visibly smaller
  than the one above. Put a blank line before and after every heading.
- **Labels are headings, not bold bullets.** Write `#### The idea` followed
  by its bullets, never `- **The idea:**` with nested sub-bullets.
- **Summary rows:** the bold sub-section name only, with no teaser or
  subtitle after it: `<summary><strong>Name</strong></summary>`.
- **Italics** for the one-line PR summary blockquote and the *(inferred)*
  tag.
- **Underline** (`<ins>…</ins>`) only for the `Key point` label:
  `> **<ins>Key point</ins>:** …`. Nowhere else.
- **Bold** only for a term being defined or introduced.
- **No emoji anywhere** in the document: not in the title, headings,
  summaries, tables, labels, or sentences.
- Bullets of one to three sentences; leave white space between labelled
  groups rather than packing content together.
- **Exactly 3 bullets per sub-section, each one rich.** Every `<details>`
  expander holds three bullets, no more and no fewer. Each bullet is long and
  information-dense: three to five complete sentences that fold together what
  it is, how it works, why it matters, and a concrete value or example. Do not
  split a bullet into sub-bullets and do not add extra bullets; put the extra
  detail inside the three. For concept sub-sections the three bullets sit under
  the three labels (`#### The idea`, `#### Why it exists`, `#### Example`), one
  bullet per label. A table or a code block may accompany the bullets where it
  helps, but it never replaces them and never carries the explanation alone.
- **Friendly, not terse.** Explain as you would across a desk: "notice that",
  "the reason this matters is", "you will see this again in". Spell out
  consequences ("so if the field is missing, nothing is changed") instead of
  leaving the reader to infer them. Never use telegraphic fragments.

**Where the document goes (required)**

- The chat panel (terminal and VS Code extension) does **not** render HTML,
  so `<details>` tags show up as raw text there. Therefore never print the
  document in the chat reply.
- Write the full document to a Markdown file in the **root directory of the
  workspace the skill was invoked from** (the session's working directory,
  i.e. `git rev-parse --show-toplevel` run there), **not** in the repository
  the PR belongs to. A PR from another repository still produces its file in
  the invoking workspace: `<workspace-root>/PR-<n>-explained.md`. Overwrite an
  earlier version for the same PR. For a local diff with no PR, use
  `<workspace-root>/<branch-name-with-slashes-replaced-by-dashes>-explained.md`.
- Do not commit the file or edit `.gitignore`; it stays an untracked local file.
- The chat reply is short and contains **no HTML tags**:
  - one line linking the file with a path relative to the workspace root,
    so it opens with one click in VS Code;
  - one line saying how to open it with the expanders working: open the file
    in VS Code and press `Ctrl+Shift+V` (or `Ctrl+K V` for side by side);
  - the one-line summary of the PR.
- If the user asks to see it in the chat instead, print it with plain
  headings and no `<details>` blocks.

**Within sections**

- Bullet points for prose; no paragraphs of continuous text. One idea per
  bullet, in one or two complete sentences.
- **Bold the key term** at the start of a bullet when the bullet defines or
  introduces something, for example "**Upstream** — the source of truth…".
- Use **tables** wherever the content is a set of parallel items: field
  definitions, glossaries, variants of a scenario, settings and their
  defaults. Tables read far more cleanly than long bullet lists of the same
  shape.
- Use fenced **code blocks** for samples (requests, rows, config, output),
  with a language tag (`json`, `yaml`, `text`).
- Use a blockquote **key point** (`> **Key point:** …`) at most once per
  section, for the single idea the reader must not miss.
- Keep sub-bullets to one level deep where possible.

**Language**

- No line numbers and no `file:line` references. Name a file or package only
  when it helps the reader find their way.
- No unexplained identifiers. Describe what a thing does in plain English
  first; add the identifier in backticks only if the reader will meet it in
  the code.
- Define every term and abbreviation at first use, including each local name
  you took from the repository.
- Plain, proper English. No telegraphic fragments, no filler, no hedging
  scattered through sentences (use the *(inferred)* tag instead).

## Write the explanation

Write in the language of the PR description. Use exactly these sections, in
this order. All six are always present in the Standard and Large tiers.

1. **Concepts you need first** — the layered primer. This is the most
   important section: if the reader understands the concepts, the rest of
   the PR makes sense on its own. Give it real depth.
   - Order the domain concepts from most general to most specific (for
     example: HTTP cache → cache validation → ETag → how the framework
     generates it → how this repository exposes it), one `###` sub-heading
     per layer.
   - For each concept, cover three parts, as bold-labelled sub-parts:
     - **The idea:** what it is and how it works, in a few bullets of real
       theory, not a one-line definition. Explain the mechanism (what
       happens, in what order, and why it is designed that way).
     - **Why it exists:** the problem it solves, and what would happen
       without it.
     - **Example:** one realistic, worked example with concrete values
       (names, IPs, settings). Walk through it step by step (a numbered list
       or a small `text` diagram of the request path), and explain what each
       step shows, so the example teaches rather than just illustrates.
   - Where a concept has variants (for example strong vs weak ETags),
     contrast them in a small table and show one example that
     exercises both.
   - Link each layer to the next ("now that you know X, Y is just…") so the
     reader feels the layers build on each other.
   - End with a **glossary table** of the repository's own terms the reader
     will need (names of modules, settings, and local abbreviations taken
     from the code), each with a one-line meaning.

2. **The problem in general terms** — the underlying engineering problem,
   explained top-down with no repository code or names.
   - **The situation:** the system and its goal, in everyday terms.
   - **The challenges:** what goes wrong without a solution, one sub-heading
     or bullet per challenge, each with a concrete example using
     realistic values.
   - **Common approaches:** a table of the usual solutions, with columns for
     the approach, how it works, and its trade-off.
   - **Takeaway:** a closing `> **Key point:**` the reader could carry to any
     codebase.

3. **Description of the PR** — a plain-English walkthrough of what the PR
   does, written for the technical fresher. Give each change enough
   detail that the context is never lost.
   - Bullet points only, in simple English; no jargon left unexplained.
   - Cover, in order: the goal of the PR, each change made (one `###`
     expander per change or component, described by behavior, not line
     numbers), how the changes work together, and what a user or operator
     will notice afterwards.
   - **Exactly 3 rich bullets per change** (see the 3-bullet rule above):
     (1) what the change does, step by step; (2) why it is done that way or
     what was going wrong before; (3) the concrete effect with an example
     value and how it connects to the neighbouring change.
   - Mention the important edge cases of that change inside its own expander;
     leave only cross-cutting facts to section 6.
   - Base it on the code, not only the PR description; tag inferences
     *(inferred)*.

4. **What existed, what was missing, and what this PR adds** (use this
   exact section title) — the generic problem mapped onto this
   repository, concretely and neatly.
   - **What exists today / What was missing / What this PR adds** — present
     these as repeating triplets, one capability or problem at a time, never
     as three separate blocks. For each item, in this order:
     1. **What exists today:** what the repository already supports for this
        item, named plainly (for example: "the sync job already copies two
        object types: users and orders").
     2. **What was missing:** what could not be done before, and what a user
        or operator would have noticed.
     3. **What this PR adds:** immediately after, the new piece that closes
        that gap, and its responsibility.
     Then repeat the triplet for the next item. Use one `###` expander per
     item (not a table: table cells are too small to carry the detail).
   - **Elaborate each triplet.** One-line answers are not enough: a reader
     with no background must understand the gap from this text alone.
     - *What exists today:* name the existing flow end to end (what is read,
       how it is converted, what is compared or sent, and where), as one rich
       bullet.
     - *What was missing:* explain the mechanism of the failure step by step
       with a concrete example value, and say what the operator saw (for
       example: "the same record was reported as changed on every sync"),
       as one rich bullet.
     - *What this PR adds:* say what the new code does, where it hooks into
       the existing flow, and what stays unchanged (for example, other
       targets), as one rich bullet.
   - **Who is affected** and **The core idea** share one final expander with
     three rich bullets: who is affected, the core idea, and what stays the same.
   - If the motivation is not in the PR description, linked issues, or code,
     say it is unknown.

5. **Before and after** — one realistic sample, in clearly separate parts.
   - **The sample:** introduce the scenario, then a table explaining every
     field of the input data (for example, each column of the input row or
     each key of the request body), and where the
     data ends up.
   - **Before this PR:** its own `###` sub-heading, bullets, and a code block
     showing the resulting state.
   - **After this PR:** its own `###` sub-heading, bullets, and code blocks
     for the request sent and the resulting state.
   - **Scenarios:** a table of the important variants (for example: list
     changed, only order changed, row removed), with columns for what
     changes in the input and what the code now does.
   - Prefer real output when it is cheap and has no side effects; say when
     it is real, and tag constructed samples *(constructed from the code)*.

6. **Worth knowing** — only facts a careful reader could miss: changed
   defaults, removed behavior, compatibility or rollout effects, new failure
   modes, new configuration. Group them under short `###` sub-headings (for
   example "Behavior", "Configuration", "Deployment"), and put new flags or
   settings in a table with their defaults.

Do not end the document with an offer to go deeper or a quiz line; the
document ends with section 6.

Do not add other sections. In particular, do not include "Where it fits in
the repository", "Description vs diff", "If something like this comes up
again", a flow diagram, or a "read the diff in this order" section.

## Screenshots

- For a UI change, link the screenshots from the PR description. Describe
  the visible difference only if you actually viewed the images; otherwise
  say they were not viewed.
- If a UI change has no screenshots, offer to capture them (run the app at
  the merge-base and head SHAs in separate temporary worktrees, then remove
  them). Capture only after the user agrees.
