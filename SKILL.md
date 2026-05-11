---
name: principled-refactor
description: Refactor code efficiently and clearly by checking it against a curated checklist of classical design principles (DRY, Tell-Don't-Ask, Skinny Controller / Fat Model, SOLID, GRASP, KISS, YAGNI, Composition over Inheritance, Law of Demeter, Separation of Concerns, Inversion of Control, Command-Query Separation). Detects principle violations with low miss rate, explains *which* principle and *why* the change matters, and produces either a review-style report (default) or applies edits when the user asks to apply. Use this skill whenever the user asks to "refactor", "clean up", "improve", "tidy", "restructure", or "review" code — including phrases like "リファクタリング", "リファクタして", "綺麗にして", "整理して", "改善して", "コードレビューして", "PR で指摘されそうな箇所" — and also when the user shows a code snippet and asks for design feedback, even if they don't explicitly say "refactor". Language-agnostic; works for C#, Ruby, JavaScript, Python, etc.
---

# Principled Refactor

Refactor code by walking it through a checklist of well-known design principles. The goal is twofold: **catch the violations a senior reviewer would spot**, and **be transparent about why** each change is suggested. The skill is language-agnostic — the principles apply regardless of the language.

This skill assumes you may be invoked on:
- A specific function or class the user pointed at
- A whole file
- A staged diff or PR
- A pasted code snippet in chat

The skill never blindly rewrites code. It first decides what to check, surfaces violations with reasoning, and only applies edits when the user has agreed to the apply path.

---

## Workflow

Follow these five steps in order. Don't skip the scope-confirmation step — auto-expanding scope is the #1 way refactors get out of hand.

### Step 1 — Receive input and identify what the user is pointing at

Read the user's request and identify the target:

- **Explicit target** ("refactor `Foo.cs`", "look at this function", "review my last commit"): use what they named.
- **Pasted snippet**: treat the snippet as the target. Don't go fishing in the codebase.
- **Vague request** ("clean up this project"): don't accept it as-is. Ask the user to point at a concrete file, function, or diff first. Whole-project refactors are out of scope for one skill invocation.

### Step 2 — Confirm scope with the user

Before reading more than the explicitly named target, **always** ask the user to confirm scope using `AskUserQuestion`. Refactors creep silently — a function-level request can pull in three files if you're not careful. The confirmation step exists to prevent that.

Use this question template, adapting the options to what makes sense for the target:

| Option | When to suggest it |
|---|---|
| Just this function/class | Default for function-level requests |
| This file only | Default for file-level requests |
| This file + tightly coupled neighbors (Grep) | Suggest only if the target file clearly delegates to siblings |
| The diff / changed lines only | Default when the target is `git diff` or a PR |

If the user answers "Other", honor what they describe. If they pick the broadest option, take it as license to Grep — but still report which files you ended up touching.

**Skip this step only when** the user has already named a precise scope in their initial request (e.g., "just this function, don't look elsewhere"). In that case, restate the scope in one line so they can correct you, then proceed.

### Step 3 — Read the target and run the checklist

Read every file in the confirmed scope. Then walk through the checklist in `references/checklist.md` mentally — it's organized as concrete observable signals, not abstract definitions, so you can scan code against it efficiently.

Two important rules during detection:

1. **Detect first, judge later.** Note every potential violation, including borderline ones. Filtering happens in the next step.
2. **Don't invent violations to be helpful.** If the code is fine, say so. Senior reviewers don't pad reviews with weak nitpicks, and neither should this skill.

For each candidate violation, capture:
- The principle (by name — e.g., "DRY", "Tell, Don't Ask", "SRP")
- The location (file + line range, or function name)
- A one-sentence description of the smell
- Confidence: high / medium / low
- Suggested fix (rough sketch — full code comes in step 4)

### Step 4 — Triage and produce output

Sort the candidates by impact, then drop the ones that aren't worth raising. A violation is worth raising if **at least one** of these is true:

- It will cause real trouble (bugs, hard-to-test code, change-amplification)
- A reviewer would flag it on a PR
- The fix is small and the after-state is meaningfully clearer

A violation is **not** worth raising if it's purely stylistic, requires a big rewrite for marginal gain, or contradicts an existing project convention you can see in nearby code. When in doubt, prefer signal over noise — one good catch beats five weak ones.

#### Judgment calls during triage

The checklist tells you *what* to look for; these defaults tell you *how to write up* what you find when patterns overlap or scope edges blur. They exist because every reviewer eventually runs into these ambiguities — having a default keeps the report consistent.

- **One smell, multiple principles.** When a single piece of code violates 2+ principles, list it once under the principle that *most directly* explains the smell, and mention the others inside the "why" section. Lead with SRP when the issue is "too many responsibilities"; lead with DIP when the issue is "hard to test because of concrete dependencies"; lead with DRY when the issue is "the rule is duplicated". Don't double-bill the same code as separate findings.

- **Grey-zone findings.** If a candidate is borderline — it technically matches the principle but the real-world impact is low or the call could go either way — default to **dropping it**. If you keep it, tag it 🟢 and write "minor / optional" explicitly in the "why" so the reader can skim past. Padding the report with weak catches dilutes the strong ones.

- **Adjacent improvements (not in the checklist).** If fixing a violation naturally pulls in a related improvement that isn't itself a checklist item — resource management, naming, dead code, obvious bug — include it **only when** (a) it's already touched by the same edit and (b) the after-state is unambiguously better. Don't farm out tangential cleanups in a "while you're there" spirit; that's how refactors balloon.

- **Breaking changes.** If a clean fix would change a method signature, return type, or public field, **default to a partial fix that preserves the public surface** and call out the partial nature in the writeup ("ideal fix would also remove the return value, but that breaks callers — leaving for a separate change"). Don't silently break callers. If you genuinely believe the breaking version is the right call, present it explicitly tagged `[BREAKING]` in the change list and let the user decide — this is enforced in apply mode below.

- **Code you don't control.** If the cleanest fix lives in a class outside the confirmed scope — a domain model not in the target file, a third-party type — describe the *ideal* fix and then offer a **fallback that stays within scope** (e.g., a wrapper method, a defensive call site). Don't silently rewrite out-of-scope files.

Then branch on mode:

#### Default mode: report

Produce a Markdown report with this structure. Use this exact template — predictable structure makes it easy to scan.

```markdown
## Refactor review: <target>

**Scope checked:** <what you actually read>
**Violations found:** <N high>, <M medium>, <K low>

---

### 🔴 [Principle name] — <one-line summary>

**Where:** `path/to/file.ext:42-58` (`functionName`)

**Why this is a problem:** <2-3 sentences. Explain the *why* — what bug, what change-amplification, what testability issue. Don't just restate the principle.>

**Suggested fix:**

\`\`\`<lang>
// Before
<minimal excerpt showing the smell>

// After
<the proposed shape>
\`\`\`

---

### 🟡 [Next principle] — ...
```

Severity tags:
- 🔴 **High** — likely to cause bugs, blocks testing, or amplifies future change cost
- 🟡 **Medium** — clear violation but contained; reviewer would ask for it
- 🟢 **Low** — minor, optional cleanup

End the report with: **"Want me to apply any of these? Tell me which (e.g., 'apply all', 'apply 1 and 3', 'just the SRP one')."**

#### Apply mode: edit

Enter apply mode when the user explicitly asks for it — phrases like "apply", "fix it", "適用して", "直して", "そのまま書き換えて", or when the original request was unambiguous about wanting edits ("refactor and apply the changes").

Before editing:
1. List the changes you're about to make in numbered form. **Tag each item `[SAFE]` or `[BREAKING]`** — `[BREAKING]` means it changes a method signature, return type, public field, or other observable contract. By default you should not be proposing `[BREAKING]` items at all (the triage rule prefers partial fixes); if one slipped in, that's the signal that you should reconsider whether a partial alternative exists.
2. Use `AskUserQuestion` to confirm: "Apply all" / "Pick a subset" / "Cancel". If any item is `[BREAKING]`, the question must explicitly call that out so the user can drop or downgrade it. Skip this confirmation only if the user has already said "apply all" or equivalent in this turn AND no `[BREAKING]` items are in the list.
3. Apply edits using `Edit` (preferred) or `Write` (only for full rewrites). Make one edit per logical change so the user can review them as a sequence.
4. After editing, restate what was changed and which principles each edit addressed. Re-flag any `[BREAKING]` edits in the after-summary so the user knows to check callers.

If tests exist for the touched code, mention that they should be re-run. Don't run them yourself unless the user asks — that's a separate concern.

### Step 5 — Report back

End the turn with a one-sentence summary:
- Report mode: "Found N violations across the scope. Open the report above and tell me which to apply."
- Apply mode: "Applied N changes. <list of files touched>. Re-run tests if you have them."

---

## Detection priorities

When walking the checklist, weight your attention as follows. This is where the "efficiently" part comes from — high-yield checks first, low-yield last.

**Top tier (always check):**
- DRY — duplicated logic, especially across classes
- SRP — classes/functions with multiple unrelated reasons to change
- Tell, Don't Ask — chains of getters used to make decisions outside the object
- Law of Demeter — `a.b.c.d` style chains
- Command-Query Separation — methods that mutate AND return non-trivial values

**Mid tier (check if signals are visible):**
- OCP — `if (type == X) ... else if (type == Y) ...` ladders that grow with new types
- DIP / IoC — concrete `new` calls inside business logic where injection would help testing
- KISS — nested conditions ≥ 3 deep, or one function doing 4+ unrelated things
- Skinny Controller / Fat Model — controllers/handlers with non-trivial business logic

**Lower tier (check only when relevant):**
- LSP — only flag if there's an actual inheritance hierarchy that's being misused
- ISP — only if there's an interface that clients are forced to implement-but-not-use
- YAGNI — only flag clearly speculative fields/params/methods with no current use site
- Composition over Inheritance — only when there's a deep or awkward inheritance chain
- Information Expert / Creator / High Cohesion / Low Coupling — apply when the design choice itself is the question
- Separation of Concerns — apply when layers are bleeding (UI doing DB, etc.)

If the target is too small for the lower tier to apply (e.g., a single 20-line function), skip them rather than reaching.

---

## Reference files

- `references/principles.md` — Full catalog of the 16 principles with definition, signals, Bad/Good examples, and the *why* behind each. Read this when you need to refresh on a specific principle, or when explaining a violation in the report.
- `references/checklist.md` — Concrete observable signals for each principle, organized as a fast-scan checklist. Read this at the start of step 3.

When citing a principle in a report, use its short name (DRY, SRP, OCP, etc.) — these are the names a reviewer would actually use in a PR comment.

---

## A note on writing style of the report

The report is read by a developer who wants to know, fast, what's wrong and why. Aim for:
- Specific, not abstract: "this loop rebuilds the user list on every call" beats "DRY violation in user logic"
- Concrete consequences: name the bug class (test gap, change-amplification, hidden coupling) rather than reciting the principle
- Brief Before/After excerpts — just enough code to make the smell visible, not whole functions

Avoid:
- Listing every principle the code "could" violate. The user wants the ones that matter.
- Lecturing the reader about software engineering. They asked for a review, not a textbook.
- Suggesting rewrites that touch significantly more code than necessary to fix the smell. The fix should be proportional.
