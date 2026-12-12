---
name: session-start
description: Use at the start of a working session, when the user says "let's get started" / "what were we working on" / "let's pick this back up", or before beginning a meaningful chunk of work. Recalls the project's current focus, the habit hubs for the session's task, and the few relevant lessons; verifies the focus's forward claims against the code; confirms direction; enters plan mode.
---

# Session Start

Open a working session by consulting what we already know and planning before
we act. This is the reading half of the `session-retro` loop: retro writes
the focus, hubs, and lessons at session end; start reads them back so they
shape the work from the jump. The memory shape is defined in
`../../TAXONOMY.md`, relative to this `SKILL.md`. (Trivia is
[chrisdickinson/trivia](https://github.com/chrisdickinson/trivia) — setup
instructions are Rust-oriented, but it's quite good.)

**Core principle:** load the *few most important* memories, not everything
tagged `project:<slug>`. Walk in reminded of what matters; leave the project
history where it is.

## When to use

- The start of a session, before real work begins.
- Picking work back up after time away ("what were we working on?").
- Before a meaningful chunk of work, when a plan would help.
- When a conversation that began as a question turns into work on a repo:
  the trigger is the first edit, not the first message.

**Skip if:** the ask is a trivial one-off, or the user already knows exactly
what they want and says so.

## Steps

### 1. Derive the project slug

If the user supplied a slug with the skill invocation, use it. Otherwise take
the first of these that resolves:

1. `git config --get trivia.slug` — a per-clone override for a corpus
   bootstrapped under a name the directory does not carry. It lives in the
   clone's shared git config, so every worktree of the clone agrees.
2. `Cargo.toml` `[package].name`.
3. The **repository directory**, not the working directory: the basename of
   the parent of `git rev-parse --path-format=absolute --git-common-dir`,
   lowercased, with non-alphanumerics replaced by hyphens. For an ordinary
   clone that is the checkout directory. For a worktree it is the directory
   the worktrees share — a `.bare` layout or a clone with worktrees beside it
   — where the working-directory basename is a branch name, not a project.
4. Outside git, the working-directory basename, normalised the same way.

```
git config --get trivia.slug 2>/dev/null \
  || basename "$(dirname "$(git rev-parse --path-format=absolute --git-common-dir)")" \
     | tr '[:upper:]' '[:lower:]' | tr -cs 'a-z0-9\n' '-'
```

The tag is `project:<slug>`. If step 2 then finds no sentinel, do not guess
another slug: one untagged `recall("trivia-bootstrapped <repo name>",
limit = 3)` shows whether the corpus exists under another prefix, and the
`<slug>/trivia-bootstrapped` mnemonic it returns is the slug to use — and to
record with `git config trivia.slug <slug>` so the next session derives it.

### 2. Check that trivia is bootstrapped

```
recall(query = "<slug>/trivia-bootstrapped", tags = ["project:<slug>"], limit = 1)
```

A hit counts only if the returned `mnemonic` is exactly
`<slug>/trivia-bootstrapped`; recall always returns the nearest neighbour,
so a different mnemonic means the sentinel is absent.

An absent sentinel is not yet proof of an empty project. A corpus that grew
retro-by-retro before bootstrapping existed has lessons, hubs, and often a
live focus, and the sentinel is the one seed nothing else reconstructs — so
it is the seed most likely to be missing while everything else is present.
Before stopping, run step 3's `current-focus` recall. If it returns an exact
mnemonic match, continue with the seeds you can recall, tell the user the
project is unbootstrapped, and have the closing retro (or
`project-trivia-setup`) write the missing sentinel, `overview`, and
`conventions`. Stop only when the sentinel AND the focus are both absent:
point at `project-trivia-setup`; never fabricate context.

### 3. Recall the seeds — exact mnemonic, one tag

```
recall(query = "<slug>/current-focus", tags = ["project:<slug>"], limit = 1)
recall(query = "<slug>/conventions",   tags = ["project:<slug>"], limit = 1)
```

The exact mnemonic as the query scores far above any near miss, and the
result is the seed only when its `mnemonic` matches exactly. One tag per
call: trivia's tag filter is OR, so a second tag (`focus`, `conventions`)
widens the net to every project using it, and another project's seed can
outrank this one's.

### 4. Recall the lessons — hubs first, then the probes

Name the session's **task**: what the user asked for as they opened the
session, or, when they asked for nothing, the focus's NEXT. Then name the
two or three themes the task works in, from the project's list in
`<slug>/conventions`, by what the session will do as well as what it
changes: merging, releasing, or watching CI is work in the tooling theme,
and touching a test or a red check is work in the testing theme, whatever
the change is about. A session opened to land six pull requests read the
focus as deployment state, loaded that hub alone, and broke two rules of the
tooling hub within the hour. Recall the themes' hubs by mnemonic:

```
recall(query = "<slug>/habits/<theme>", tags = ["project:<slug>"], limit = 1)
```

Hubs are each theme's working set — rule lines citing their spokes; this is
the curated view, not the whole corpus. A result is a hub only if its
`mnemonic` matches exactly; otherwise the theme has no hub yet.

The focus's GROUND TRUTH may carry pointers to **cold** memories, each
written `<mnemonic> — load when <task>`. Recall the ones whose task is
today's, by exact mnemonic with `limit = 1`, and leave the rest cold.

Then a task probe for spokes the hubs may not carry:

```
recall(query = "<the task, in plain words>", tags = ["project:<slug>"],
       full_text_search = "<a distinctive word from the task>",
       limit = 3, truncate = 500, exclude_tags = ["archive"])
```

When the task touches a named **mechanism** — a containment check, a wire
format, a cache header — add one probe keyed on the mechanism itself, not
the task: the spoke that predicts a bug in that code often sits lineless
under another theme, where a task-worded probe never lands.

If `current-focus` names a lesson the probe did not return, probe once more
with `full_text_search` on a word from that lesson's handle before concluding
it is missing. A lesson that stays unfindable is a reason to suggest
`memory-gardening` to the user.

Let the params cap the pull. A tag-wildcard dump (`recall(tags =
["project:<slug>"])`) loads the universe and buries today's lessons.

### 5. Confirm the focus with the user

Summarize the recalled FRONTIER in one or two sentences, and surface the hub
lines or spokes that bear on it ("last time we learned X"). Then list the
**open proposals**: every `proposal: … · open` line in the follow-ups
(`rg -n '^- proposal:' <ledger>/follow-ups.md`, or the focus's FOLLOW-UPS),
oldest first, each in its one sentence with its date. They are waiting on
the user, who may answer one, drop one, or leave them; an answer or a drop
closes the line as the project closes any follow-up. Ask: **is this what
you want to work on this session?** A user who opened with a task has
answered: say where the focus's NEXT differs from it instead of asking.

If the user redirects, re-run step 4 against the new task before planning.

### 6. Verify the NEXT claims before they enter the plan

Every NEXT and FOLLOW-UPS item in `current-focus` is a *claim* written at
ship time from a tiring session's mental model — the one part of the memory
nobody checked against the code. Before an item becomes a plan step, verify
it at its consumption site:

- The host's startup git block is a snapshot taken when the conversation
  began, not the tree: run `git fetch` and `git status -sb` yourself before
  reading branch, HEAD, or cleanliness against the focus, and again before
  any commit later in the session. Three projects committed onto the wrong
  branch, or diffed against a stale fetch, by trusting the block.
- Merged is not shipped: before writing a tombstone, check trunk CI on the
  merge commit — `gh run list --commit <sha>`, or the release PR the merge
  spawned. A squash-merge can land red on main.
- A deferred item may have shipped as a side effect of later work: `git log
  --oneline -S <keyword>`, or grep the generated artifact.
- A named target may sit in the wrong component: read the cited spec section,
  not the paraphrase.
- A type described with a shape may never have had it: grep the type and read
  its real definition.
- A "next spec" pointer more than two weeks old is probably overtaken:
  re-derive the frontier from the specs directory sorted by date, the target
  design doc's implementation-status header, and the roadmap's "last
  refreshed" line — the GROUND TRUTH section says where.
- An item "blocked on an upstream issue" records past state: check the
  upstream's real status, and ask about a local fork or branch (a
  `~/code/forks/` checkout, a sibling worktree) before scoping a workaround.
- An item that depends on a later stage's claim ("stage N will restate X")
  is verified by the test "will this session's own artifacts restate it?"
  — not by whether the later stage exists; a claim nothing this session
  writes will re-derive is unverified, and the plan says so.

A fan-out exploration task over the specs directory and the cited types —
using a subagent when the host provides one — returns an authoritative map in
one shot and keeps this context clean. Done when every item the plan depends
on has been read at its source.

An item found already shipped gets a tombstone now so the next session
doesn't re-plan it. Follow [Editing an existing memory](../../EDITING.md):
export `<slug>/current-focus`, patch `shipped <hash>` onto that line in a
copy of its file, review the diff, and import only the edited file's
directory. Verify the persisted body and metadata against the file, then
repeat step 3's tag-filtered recall. Done when the tombstone is present,
the rest of the focus is intact, and the recall returns the exact mnemonic
with its tags.

### 7. Rate what helped

`rate` the recalled hubs and spokes up if they shaped the direction, down if
they were noise. Ranking learns from this; it is what keeps the caps
meaningful next time.

### 8. Check the between-retros rule

```
rg -n 'Between retros|proposal' AGENTS.md CLAUDE.md
```

The rule governs the `memorize` calls this session makes before its retro
(taxonomy, *Between retros*): three kinds of thing, each written once, a
decision about a document goes into the document, and a proposal the user
passes over goes into a file. It only works from the agent instruction
file, which is in context when no skill is. A project bootstrapped before
the rule existed lacks it, and one bootstrapped before 2026-12 lacks the
sentence on proposals: add the second paragraph of `project-trivia-setup`
step 5's block, or its missing sentence, to the instruction file the
project already uses, and tell the user. Done when the file has the
paragraph, proposals sentence included.

### 9. Plan before editing

Use the host's plan mode when it is available; otherwise present and maintain
a plan before editing. The plan for the confirmed focus must **explicitly
carry the recalled lessons forward** — "we hit Y last time, so the plan avoids
it by doing Z." This is the payoff: the lessons inform the design before any
code is written.

## Anti-patterns

| Don't                                                    | Why                                                                                          |
| -------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `recall` everything tagged `project:<slug>`              | That's the universe. Load the task's hubs, one task probe, and one mechanism probe when the task names one. |
| Pass two tags to `recall`                                | OR semantics: the second tag pulls in other projects, which can outrank this one's seeds.     |
| Plan against a NEXT item without reading its source      | Three sessions of this project's history lost their first hour to a stale pointer.           |
| Plan against a stale focus without confirming            | Step 5 exists to verify direction before investing in a plan.                                |
| Trust the host's startup git snapshot                    | It was taken when the conversation began; branch, HEAD, and cleanliness drift during a session. |
| Start editing files before planning                      | Defeats "plan from the jump." Confirm, verify, plan, then act.                               |
| Write a retro here                                       | That's `session-retro`'s job. This skill reads, rates, and tombstones shipped follow-ups.    |
| Memorize findings or rulings as the session goes         | The retro writes lessons, and a ruling lives in its document. Between retros memory takes a correction, a standing fact, or an outside pointer. |
| Fabricate context when trivia isn't bootstrapped         | No memory means no recall. Point at `project-trivia-setup` and stop.                         |

## Example

```
User: what were we working on?
You: [recall("ratatui-clock/trivia-bootstrapped", tags=["project:ratatui-clock"], limit=1) → hit]
     [recall("ratatui-clock/current-focus", …, limit=1)
        → FRONTIER: flicker-free redraw landed (a1b2c3d, 2026-08-20).
          NEXT: add a second pane without reintroducing flicker.]
     [recall("ratatui-clock/conventions", …, limit=1) → edition 2021, MSRV 1.74; themes: rendering, tooling]
     [recall("ratatui-clock/habits/rendering", …, limit=1)
        → 1. Swap the buffer once per frame — ratatui-clock/worked/single-swap-per-frame …]
     [recall("add a second pane without flicker", …, full_text_search="pane", limit=3, exclude_tags=["archive"])
        → nothing new beyond the hub]
     Last session you landed flicker-free redraw with one buffer swap per frame.
     The rendering hub's first rule is exactly that. NEXT says a second pane —
     still the plan?
User: yes.
You: [git log -S "second_pane" → nothing; confirmed unshipped]
     [rate habits/rendering up]
     [enters the host's plan mode]
     Plan: draw the second pane into the same back buffer and keep the single
     end-of-frame swap (per the hub — no per-pane swap), then verify on resize.
```
