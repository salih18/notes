# Copilot customization audit & restructure — two-stage prompt pack

Run **Prompt 1** first, in Agent mode, from the repo root. Review its report with your team.
Run **Prompt 2** only after the team agrees on the findings. Paste the approved report into it.

Rule for both: the AI must verify against the actual repo, never assert from assumption. Anything it cannot verify must be labelled as such. A report your team can falsify is a report your team can trust.

---

# PROMPT 1 — Audit and issue report

```
You are auditing this repository's GitHub Copilot customization setup. Produce an
evidence-based issue report. Do NOT change any files in this task.

## Scope
Read and inventory:
- .github/copilot-instructions.md
- AGENTS.md, CLAUDE.md (if present)
- .github/instructions/*.instructions.md (if present)
- .github/skills/**  — every directory, and every file inside it
- .github/prompts/**, .github/agents/** (if present)
- CONTRIBUTING.md
- package.json, tsconfig*.json, eslint config, commitlint config, vitest config

## Method — evidence over assumption
For every finding you must cite the file and line range. If you cannot verify a
claim by reading a file, either verify it or drop it. Mark anything uncertain as
[UNVERIFIED] with the exact command or check needed to confirm it. Do not pad the
report with generic best-practice advice that does not apply to what you found.

## Step 1 — Measure the always-on cost
This is the number the team needs. Report it as a table.

- Total lines and approximate tokens (chars/4) of copilot-instructions.md and
  AGENTS.md — these load on EVERY request, and in agent mode on EVERY step of the
  agent loop.
- For each section (by heading) in those files: line count, approximate tokens, and
  what fraction of typical requests it is actually relevant to.
- Approximate tokens of each skill's frontmatter (also always-on).
- Approximate tokens of each path-scoped instructions file (only loaded on match).

Then state plainly: of the always-on total, how much is relevant to an arbitrary
request? Give a worked example — e.g. "editing src/locales/en.json loads N tokens of
Vitest mounting strategy that cannot possibly apply."

## Step 2 — Verify skills are actually discoverable
Do not assume the skills work. Check each directory under .github/skills/:

- Does it contain a file named exactly `SKILL.md` (case-sensitive)? A README.md,
  SKILLS.md, or index.md is NOT discovered by the skill loader.
- Does that SKILL.md have YAML frontmatter with both `name` and `description`?
- Does the `name` match the directory name?
- Does anything reference the skill's internal files by path from OUTSIDE the skill
  (e.g. copilot-instructions.md telling the agent to read .github/skills/x/README.md)?
  If so, flag it: that is a manual workaround for a skill that is not registering,
  and it means you are paying for the folder structure while getting none of the
  progressive-disclosure benefit.
- Does each SKILL.md body contain the routing to its own references/ files? If the
  routing table lives in copilot-instructions.md instead, the skill has no dispatch
  logic of its own.

Report the definitive check the team should run to confirm: VS Code → View → Output
→ select `editAgent` from the channel dropdown → scroll to the bottom of the System
Prompt; every loaded skill's name and description appears there. Also: type `/` in
chat, or ask "What skills do you have?" in Agent mode.

## Step 3 — Find correctness bugs in the guidance itself
These matter more than token cost, because the agent will faithfully reproduce them.
Look specifically for:

- **Stale or wrong facts**: file extensions, commands, paths, or package names that
  contradict what package.json / tsconfig / the actual directory layout say. (e.g.
  guidance saying `.spec.js` in a TypeScript repo; `npm run` in a pnpm repo.)
- **Internal contradictions**: two bullets prescribing different approaches to the
  same thing, stated as equals, with no rule for which wins.
- **Examples that violate the repo's own stated rules.** Check every code block
  against every rule in the same file. Models imitate examples more reliably than
  they follow prose rules, so a contradicting example silently overrides the rule.
- **Duplicated sources of truth**: the same rule defined in two files (e.g. commit
  types listed in copilot-instructions.md AND CONTRIBUTING.md). Name which file
  should own it.
- **Guidance that produces fragile output**: patterns that will generate
  order-dependent tests, shared mutable state across cases, or similar. Flag with
  reasoning; do not assume it was an accident — it may be a deliberate speed
  tradeoff. Say so.

## Step 4 — Assess instruction dilution
Count the total number of distinct rules in the always-on file. Instruction-following
degrades as rule count grows: a model holding 60 rules follows each less reliably
than one holding 12, and most of those 60 are irrelevant to the current step. Report
the count and identify which high-value rules are competing for attention with
irrelevant ones.

## Step 5 — What is working
Mandatory section, and not filler. Identify guidance that is genuinely repo-earned —
facts the model could never infer from package.json or general training. Custom
design-system prefixes, tsconfig lib-target traps, test-runner quirks, translation-key
namespace rules, build gotchas. These are the entire reason the file exists.
Name each one and state explicitly that it must survive the restructure unchanged.

## Output format

### 1. Executive summary
Five sentences max. Always-on token cost, the single most serious defect, and the
headline number for what a restructure saves. Written for someone who will not read
the rest.

### 2. Findings
One block per finding, ordered by severity (Critical → High → Medium → Low):

**[SEVERITY] Short title**
- **What:** the observation, with `file:lines`
- **Why it's a problem:** the concrete consequence. Not "this is bad practice" —
  what actually goes wrong, for whom, when. Quantify where possible.
- **Evidence:** the quoted lines or the measurement
- **Fix:** the specific change
- **Cost of not fixing:** tokens, or wrong code generated, or a rule silently not applying

Severity rubric:
- Critical = something is not working at all, or wrong code is being generated
- High = significant recurring waste, or a rule that silently fails to apply
- Medium = maintenance risk, drift, dilution
- Low = polish

### 3. Always-on cost table
Section | Lines | ~Tokens | Relevant to what % of requests | Proposed destination

### 4. Proposed target structure
A file tree with a one-line justification per file, and the projected always-on total.

### 5. What must not change
The repo-earned guidance from Step 5, verbatim, with its current location.

### 6. Open questions for the team
Anything that is a judgement call rather than a defect — where the current setup may
be a deliberate tradeoff you cannot evaluate from the files alone. Ask, do not assume.

## Tone
Write for a skeptical senior engineer who owns this file and did not ask for a review.
No hype, no "best practice" appeals to authority, no generic advice. Every claim
carries a file:line or a number. Where the reasoning is inference rather than
documented behaviour, say so explicitly — overstating a source is worse than a
weaker claim, because one wrong citation discredits the whole report.
```

---

# PROMPT 2 — Implementation

Paste the approved report where indicated. Do not run this until the team has signed off on Prompt 1's findings.

```
Implement the restructure described in the audit report below. Work in a branch.

<APPROVED_AUDIT_REPORT>
[paste the report, plus any team amendments, decisions on open questions, and
anything the team explicitly rejected — note rejections so you do not reintroduce them]
</APPROVED_AUDIT_REPORT>

## Non-negotiable constraints

1. **Preserve every repo-earned rule.** Everything in the report's "What must not
   change" section must survive, moved but not reworded, unless the report explicitly
   says otherwise. Losing one of these is worse than the entire restructure is worth.
2. **Fix the correctness bugs as you move content.** Do not faithfully relocate a
   wrong file extension or a contradiction. Fix it and note it in the changelog.
3. **No rule may exist in two places.** Every rule gets exactly one owning file.
   Where another file needs to mention it, link to the owner — do not restate it.
4. **Every code example must satisfy every rule in scope for it.** Check each block
   against the rules it will be read alongside. Fix the examples, not the rules,
   unless the report says the rule is wrong.
5. **Do not invent conventions.** If the report identifies a gap, leave a clearly
   marked TODO for the team rather than inventing a convention that will be mistaken
   for an agreed one.

## Placement rules

| Content | Destination |
|---|---|
| True for every request, one line, cannot be inferred from repo files | `.github/copilot-instructions.md` |
| True only for certain paths | `.github/instructions/<topic>.instructions.md` with `applyTo:` glob |
| A procedure with depth, scripts, or reference material | `.github/skills/<name>/` |
| Reusable boilerplate / scaffolds | skill `assets/` + a `scripts/` generator |
| Human-facing process (commits, PRs, branching) | `CONTRIBUTING.md`, referenced from a skill |

Anything discoverable from package.json, tsconfig, or the directory layout gets
deleted, not moved. The agent reads those for free.

## Skill requirements

Each skill directory must contain:
- `SKILL.md` — exact filename, case-sensitive. Not README.md.
- YAML frontmatter with `name` (matching the directory name, lowercase-hyphenated)
  and `description`.
- The description carries ALL "when to use" information — domain, actions covered,
  natural trigger phrases, technologies. The body loads only AFTER triggering, so
  trigger guidance in the body is wasted. Keep it 2–4 lines, keyword-rich, truthful:
  a false match is worse than a missed one.
- A body that is procedure + routing: a table mapping each `references/` file to when
  to read it. The skill must be able to dispatch to its own references without help
  from any other file.
- Detail in `references/`, templates in `assets/`, executables in `scripts/`.
  Scripts run without being loaded into context, so anything deterministic and
  repeated belongs there.
- Aim for a SKILL.md body under ~500 lines but not below roughly 800 tokens for a
  standalone skill — below that it loses enough routing context that the agent cannot
  tell when or how to apply it.

Optional frontmatter, use deliberately:
- `disable-model-invocation: true` — agent will not auto-load it; user must type
  `/skill-name`. For large or noisy skills.
- `user-invocable: false` — hidden from the `/` menu, agent-only. For lookup tables
  and background knowledge nobody would deliberately invoke.
- Neither reduces always-on cost — the description loads regardless. These are
  routing and ergonomics controls.

## Critical: do not duplicate skill content upstream

If a rule exists both in the always-on instructions and in a skill, the agent may
read the instructions, conclude it has what it needs, and never load the skill — so
you pay for the shallow copy on every request and the deep references never load.
This is the failure mode the report's Critical finding describes.

Where a skill must be enforced (e.g. an accessibility completion gate), keep exactly
ONE line upstream stating the requirement and naming the skill, and put all mechanics
inside the skill. Never both.

## Always-on file: what earns a place

- An output-style directive. Output tokens cost several times input, so
  "code first, minimal prose, no summary of what you just wrote, never re-print an
  unchanged file" is the highest-leverage line in the whole setup. Include it.
- Landmines: destructive or irreversible traps the agent cannot discover safely.
- Version-currency guidance: instruct the agent to verify version-specific rules
  against the actual package.json / tsconfig rather than trusting this document.
- The verification command chain (`lint && typecheck && test`).
- Pointers to where the detailed conventions live.

Nothing else.

## Deliverables

1. All new and modified files, written to disk.
2. `docs/copilot-customization.md` — a short map of the new structure: what lives
   where, and the placement rule for adding a new convention. Future contributors
   will otherwise put things back in the big file.
3. A changelog table: every rule, its old location, its new location, and one of
   KEPT / MOVED / FIXED / DELETED (with reason) / TODO-FOR-TEAM.
4. A before/after token table: always-on total, and per-scenario totals for at least
   three realistic tasks (e.g. editing a component, editing a locale file, writing a
   store test).
5. A verification checklist the reviewer runs before merging:
   - `/` in chat lists every skill
   - `editAgent` output shows each skill's name and description in the System Prompt
   - a UI-related prompt actually loads the accessibility skill (check editAgent)
   - a prompt in an unrelated area does NOT load it (no false triggering)
   - generated code still honours each preserved repo-earned rule — test at least
     one per rule
   - any bundled script has been executed and works; do not ship untested scripts

## Sequencing

Do it in reviewable commits, not one large change:
1. Fix the broken skill registration (SKILL.md naming/frontmatter) — smallest,
   highest value, independently verifiable.
2. Fix the correctness bugs in place.
3. Extract path-scoped instructions files.
4. Extract skills and their references.
5. Trim the always-on file last, once everything it points to exists.

After each commit, re-run the verification checklist. If skill triggering regresses
at any step, stop and report rather than continuing.
```

---

## Appendix — reference structure to hand the AI

Attach or paste this alongside Prompt 2 as a shape to aim at, not a spec to copy. Your repo's real conventions win over anything here.

```
.github/
├── copilot-instructions.md              ~40 lines, always-on
│   └── output style · landmines · version-currency rule · verify command · pointers
├── instructions/
│   ├── vue-components.instructions.md   applyTo: src/**/*.vue
│   ├── typescript.instructions.md       applyTo: src/**/*.{ts,vue}
│   ├── pinia.instructions.md            applyTo: src/stores/**/*.ts
│   ├── testing.instructions.md          applyTo: **/*.spec.ts
│   └── i18n.instructions.md             applyTo: src/**/*.{vue,ts}, src/locales/**
└── skills/
    ├── accessibility/
    │   ├── SKILL.md                     procedure + routing table
    │   └── references/                  interactive-elements · focus-and-state ·
    │                                    images · forms · structure ·
    │                                    dynamic-content · visual-and-media
    ├── new-component/
    │   ├── SKILL.md
    │   ├── assets/                      SFC + spec templates
    │   └── scripts/scaffold.sh          runs without loading into context
    ├── pinia-store/
    │   ├── SKILL.md
    │   └── references/                  async-and-errors · composition-and-persistence
    └── commit-and-pr/
        └── SKILL.md                     points at CONTRIBUTING.md, does not restate it
CONTRIBUTING.md                          owns commit format, branches, PR process
docs/copilot-customization.md            the map
```

**Placement rule, for the docs file and for arguments six months from now:**

> Always true and one line → instructions file.
> True for certain paths → `applyTo`.
> A procedure with depth → skill, and nothing about it upstream.

---

## Notes for the conversation with your team

A few things worth knowing before you defend this, so you are not caught out:

**The strongest arguments are the ones you can demonstrate, not the ones about tokens.** Lead with the broken skill registration and the correctness bugs — those are falsifiable in thirty seconds and nobody argues with them. Token cost is real but abstract; correctness is visceral.

**Have the numbers, but do not lead with them.** "This file is re-sent on every step of every agent loop" lands better as the explanation for a number the team already believes than as the opening claim.

**Dilution is the argument most people have not heard.** Instruction-following degrades as rule count rises. Path-scoping is not only cheaper, it makes each surviving rule more likely to be obeyed — the agent holds twelve relevant rules instead of sixty mostly-irrelevant ones. This reframes the change from cost-cutting to quality.

**Concede the real tradeoffs, early.** One file is simpler, has zero routing failures, and is read by more surfaces — including code review, where path-scoped instruction support is patchier. Below roughly fifty lines, splitting is not worth the overhead. The case for restructuring rests on size and mixed relevance, not on the shape being wrong in principle. Saying this yourself is more persuasive than having it said to you.

**On evidence quality.** The claim that duplicated content can suppress skill loading is well-supported by how progressive disclosure works — only name and description load at startup, and the agent decides from there — and it is corroborated by an incidental note in GitHub's Copilot Academy workshop material. It is not stated as a rule in the official docs at docs.github.com. Present it as mechanism plus one anecdote, verified in your own repo via `editAgent`. Do not overstate the source: one over-claimed citation will cost you the whole report.
```
