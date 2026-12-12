---
name: memory-gardening
description: Use when the user says "garden the memories" / "clean up our memories" / "tidy project memory", when session-start cannot find a lesson that current-focus names, when current-focus or a ledger every session loads has outgrown its cap, when a project was renamed, or every ten sessions or so on a long-running project. Periodic reorganization of a project's trivia memories — archive stale state, merge duplicates, slim hot memories, write and refresh habit hubs, add aliases and links — so recall keeps returning the lessons that matter.
---

# Memory Gardening

Reorganize a project's trivia memories so that recall keeps working. A corpus
that grows one retro at a time drifts in predictable ways: old state memories
accumulate recalls and outrank every specific lesson; the same lesson gets
saved four times in different words; hubs fill with one-spoke lines that no
retro clustered or evicted; the focus and the ledgers every session loads
swell past what a session should carry; a project rename leaves half the
mnemonics under the old prefix.
`session-retro` prevents some of this one lesson at a time. Gardening runs
fresh, over the whole corpus, and repairs the rest. The target shape and the
tool semantics this skill leans on are in `../../TAXONOMY.md`, relative to
this `SKILL.md`; read it first.

**Core principle:** read the export, decide on files, then execute a compiled
op list. `trivia export` writes one markdown file per memory with the recall
and rating counters in its frontmatter. Reading files costs no context per
memory and bumps no counters, so the whole corpus can be seen at once. Every
mutation is then compiled into a deterministic list and executed verbatim —
judgment happens once, on disk, where it can be validated; the store only
ever sees the result.

## When to use

- The user asks to garden, tidy, clean up, or reorganize project memory.
- `session-start` could not find a lesson that `current-focus` named.
- A project was renamed; the old slug is still a mnemonic prefix.
- A hub is full and retro reports its lines no longer cluster, or `stats.py`
  reports a theme over forty spokes.
- A retro reports a **hot** memory over the taxonomy's cap: `current-focus`,
  or a ledger every session of a kind loads.
- Roughly every ten sessions on a project that retros regularly.

**Skip if:** the project has fewer than 30 memories, or its last gardening
pass is under seven days old and none of the triggers above fired. Nothing
has had time to drift; a retro's maintenance pass covers it. Step 1 checks
both from the export, so the user does not have to remember when the last
pass ran.

## Steps

### 1. Export and measure

```
export(directory = "<scratch>/export-0")          # full store, no tag filter
python3 <skill-directory>/scripts/stats.py <scratch>/export-0 <slug> [<old-slug> …]
```

Resolve `scripts/stats.py` relative to this `SKILL.md`. `export-0` is the undo
for the whole pass: copy it somewhere durable and
never write into it.

**Gate on the numbers before reading further.** The project's memory count
comes from `stats.py`; the last pass's date is the `Last gardened:` line in
the exported `<slug>/conventions` file. Under 30 memories, or a pass under
seven days old with no trigger fired: report both numbers in one line and
stop. A second pass in the same week reports "gardened earlier today" and
changes nothing, at the cost of a full export and read. Export the **whole store**, not just the project tag —
the project's real working set is usually bigger than its tag. Memories
written during briefings and prep (person facts, calendar identities,
preferences, voice notes) tend to carry topical tags (`calendar`, `meetings`,
`people`, `<user>`) but not `project:<slug>`; on the 2026-08 running-notes
pass the untagged strays (56) outnumbered the tagged corpus (49), and the
project's most-recalled memory was among them. Sweep the export for
project-relevant memories missing the project tag — skip any already homed to
another `project:` tag — and carry the list into triage. Every later step
that needs current state takes a fresh export (`export-1`, `export-2`, …)
and points `stats.py` at the newest one; tags set through MCP never reach an
old export.

The report gives recall concentration, never-recalled share, net-negative
ratings, off-prefix and off-shape mnemonics, tag coverage, hubs present
versus themes in use, alias coverage, weight (seeds, hubs, and spokes over
the cap), load (the seeds, the two largest hubs, and every spoke recalled a
quarter as often as the focus), and lexical near-duplicate pairs. Also
run `trivia automerge --dry-run` once; on a corpus of distinct slugs it finds
nothing, which confirms the duplicates are in the bodies and need step 5.
Before triage, also grep the export bodies for `</content>` and
`<parameter name=`: each hit is a mangled write whose tail landed in the
body and whose tags never applied. Clean the body with a same-mnemonic
`memorize` carrying the tag list the tail names, and expect two benign hits
on a gardened corpus — the spoke that records this pattern and the archive
keeper that absorbed the old ones.

### 2. Triage with the user

Present the numbers and five decisions:

- **The adoption set.** The step-1 stray sweep's list of project-relevant
  memories missing `project:<slug>`. The user says which get adopted (tagged
  into the project and gardened with it) and which stay a shared pool.
  Findings written by the `research` skill are a pool of their own: they
  carry `research/<topic>` tags, sentence mnemonics, and no kind, by that
  skill's contract. Leave them out of the adoption set, keep each root
  memory (`Core memory for <topic> research`) in the project, and offer to
  untag leaves an earlier session tagged in. On the 2026-12 running-notes
  pass 209 such leaves were a third of the project's corpus and competed
  with lessons in every project-scoped recall.
- **The theme list.** Read it from `<slug>/conventions`; propose additions
  for clusters the stats show. Propose a split only for a theme whose hub
  cannot hold its live rules even after clustering and eviction (over forty
  spokes is the smell) — every split adds a hub each session-start loads.
  The user owns this list.
- **The archive set.** Every memory that is *state* rather than a lesson —
  session summaries, "phase complete" reports, gap inventories, anything with
  a date in its mnemonic and a net-negative rating. Merge is irreversible, so
  name them and get a yes. Never propose `<slug>/trivia-bootstrapped`: it
  reads like an empty bootstrap note, but `session-start` and
  `project-trivia-setup` match it by exact mnemonic, and a merged alias on a
  history memory does not match. Before naming any other memory, `rg` the
  trivium skills, the other installed plugins, and the project's
  `.claude/commands/` for its mnemonic; a hit means it is a sentinel, not
  state. The relay plugin matches `<slug>/handoff` by exact name, and a
  project command can match names of its own (`<slug>/portfolio`,
  `<slug>/projects/<name>`); step 4 leaves those names and tags alone too.
- **Which lessons are general.** Candidates are the tooling, orchestration,
  and idiom spokes; the user confirms the `general:<domain>` tags.
- **The slim set.** Every hot memory the weight section reports over the
  cap, with the homes you propose for its content, and the **load** line
  beside it: what a session reads in all. A memory back in the slim set
  within a month of its last slimming is **regrowth**; propose a ledger file
  in the repo for it, and let the user rule. When the slim set is the
  pass's only finding, say so: it is a weight pass, and
  [`SLIMMING.md`](SLIMMING.md) names the steps it runs.

### 3. Archive state by merge

Trivia has no delete. Pick one memory of the set as the keeper and
`edit(new_mnemonic = "<slug>/history/<yyyy-mm>-<arc>")`, then `merge(keep,
discard)` the rest into it in chronological order. Merge unions every
discard's tags and keeps its mnemonic as an alias, so finish with
`edit(keeper, add_tags = ["archive"], remove_tags = <every absorbed tag except
the project tag>, remove_mnemonics = <every absorbed mnemonic>)` — the old
"session retrospective" names must stop attracting recall. Before merging,
lift any lesson the summaries carry that the spokes don't; write those as
spokes in step 6.

Done when a fresh export shows no memory the user chose to archive outside
`history/`, and the keeper carries exactly `project` + `archive`.

### 4. Partition and normalize on disk

No store calls in this step. The corpus is the project-tagged memories plus
the adoption set the user approved in step 2. From `export-0`, build three
files over that corpus:

- **`decisions.tsv`** — one row per memory: mnemonic, kind, theme, action
  (`keep` / `archive` / `seed`). Kind comes from the mnemonic's second
  segment or, for legacy shapes, from the body. Theme comes from the
  memory's single `theme:` tag. For the memories without one, write a
  digest with one line each (index, mnemonic, topical tags, the first 300
  characters of the body) and hand it to a classifier agent with the
  closed theme list, one definition per theme, and a `STATE` bucket for
  memories that are not lessons; about 200 lines per agent. Step 5's
  agents correct what it misfiles. On the 2026-11 pika pass two agents
  themed 434 memories in half a minute each, and the buckets showed two
  clusters the approved list lacked; take new themes back to the user.
- **`renames`** — every on-prefix mnemonic outside the taxonomy table
  (`<slug>/reference/…`, bare `<slug>/<thing>`, sentences with spaces) gets a
  target `<slug>/<kind>/<handle>`; every `<old-slug>/…` becomes `<slug>/…`.
  Renames run first in step 7, before anything merges into the new name.
- **`themes/<theme>.md`** — one file per theme, so each step-5 agent reads
  only its slice: the existing hub's body first, then a block per memory
  with its mnemonic, kind, recall count, rating, existing aliases, and
  body. Frontmatter noise stays out.

Done when every memory in the export appears in `decisions.tsv` exactly
once and every `keep` row has a kind and a theme.

### 5. Dedupe by theme — fan out over the files

One fresh-context agent per theme, reading `themes/<theme>.md` (never the
MCP). Write the brief once as a file beside the slices (the output schema,
the hub-line format, the validation the agent runs on its own output) and
give each agent the brief's path, its theme, and its two file paths; small
themes can share an agent. Each writes `proposals/<theme>.json`:

- **Merge sets**: groups that state one lesson; the survivor's mnemonic
  (prefer the most-recalled; use the *renamed* name if step 4 renamed it); a
  single body that integrates every instance's `Situation` and keeps the
  sharpest `Why` and `What to try instead`.
- **Aliases** for each survivor and each single: one or two questions a
  future session would ask. The export frontmatter lists a memory's
  existing aliases; brief the agent to propose only aliases that ask a
  *different* question, since the op compiler dedupes by exact string and
  a paraphrase of an existing alias lands as a near-duplicate.
- **Generality**: project-only or `general:<domain>`, with a one-line reason.
  Agents are generous here: on the 2026-11 pika pass they proposed a
  general tag for 343 of 598 lessons. Apply a proposal only to a lesson
  recalled three or more times with a net rating of zero or better (79 of
  those 343), and name the domains that have a `general/habits/` hub in the
  brief so the tags land on hubs that exist.
- **Misfiled**: memories that belong in another theme.
- **Links**: related-but-distinct pairs.
- **Stale**: memories a later memory in the slice contradicts or supersedes,
  each with the memory that says so. A partly stale memory keeps its body
  and gains one opening line, `Correction <date>: <what moved> (<the
  mnemonic that says so>)`, which you write after checking the superseded
  phrase is in the body; a wholly stale one joins the next pass's archive
  set. Neither is a merge.
- **Guards**: every `avoid` spoke, and every `learned` spoke about a tool,
  whose trap a program could catch. The test is the **guard** test in
  `../session-retro/SKILL.md` step 3; copy its paragraph into the brief,
  since the agent never sees that file. For each: the spoke, the guard in
  one sentence, where it would fire (a `just` recipe, a hook, a test, a
  lint rule, a wrapper), and its size, small or a session of its own.
  Spokes whose body already says `Guarded by <path>` are listed apart with
  the path, for step 8 to check.
- **Hub lines**: the theme's working set, at most twelve lines, most
  costly-to-forget first, each line one rule citing the 1–4 spokes it
  distills; an `evict` list naming lines *of the proposed set* that are
  cold — every cited spoke's `recall_count` below the theme median and net
  rating ≤ 0, and the rule's violation reversible (irreversibility lessons
  never evict on coldness) — and an `overflow` count if more live rules
  exist than fit. The agent brief carries the taxonomy's hub-line format
  verbatim (numbered lines, ` — ` before the citations, comma-separated
  full mnemonics); fresh-context agents never see `TAXONOMY.md`.
  Tell the agent that a citation on an EXISTING hub line may name a spoke
  outside its slice (the spoke was filed under another theme, or has no
  theme tag yet) and that such citations are kept and listed under
  `out_of_slice`, never dropped: on the 2026-10 oda pass four hubs lost
  real citations this way and the gardener restored them by hand.

Validate the set with a script before reading it: every mnemonic exists in
the export, none is claimed by two themes or two merge sets, every merge set
has a body and aliases, every link endpoint resolves, no proposed alias
repeats an existing one, every hub line parses, every guard names a spoke
in its slice. Normalize shapes first: an
agent will write an alias as a bare string where the schema wants a list.
Then read every merge set and hub line yourself; reject with a reason or
accept. A merge set whose agent notes that the members run different checks
is a link, since a merge cannot be undone. Misfiled memories
go to one follow-up agent for aliases and a theme tag.

Done when every theme's proposal validates and you have read all of it.

### 6. Write the hubs

For each project theme, `memorize` `<slug>/habits/<theme>` with the
accepted working set and tags `["project:<slug>", "habits", "theme:<theme>"]`.
When a theme's live rules exceed twelve lines, apply the taxonomy's moves in
order: cluster sibling lines under one rule, evict the agents' cold-line
candidates (the spokes keep their aliases and links — eviction is reversible
at any pass), and only then split the theme. Compose the general hubs from
the agents' candidates the same way, capped at twelve each:
`general/habits/<domain>[-<facet>]` with tags `["habits", "general:<domain>"]`
and no project tag. Hubs exist before step 7 links anything to them.

Rewrite `<slug>/overview` if it is stale, and `<slug>/current-focus` into the
four-section format if it isn't already, tombstoning any follow-up found
shipped. Slim every memory in the slim set by the steps in
[`SLIMMING.md`](SLIMMING.md): cold memories written and verified first, the
hot one rewritten last. Add the theme list and a `last gardened <date>` line
to `<slug>/conventions`.

Every write in this step lands on an existing mnemonic, so every one can lose
its tag set silently (see the taxonomy's tool semantics). Close the step with
one tag-filtered recall per hub and per seed touched, confirming the `tags:`
line; repair with `edit(mnemonic, add_tags = [...])`. An untagged hub is
invisible to the tag-scoped recalls in step 1 and in `session-start`, which is
the whole point of gardening them.

### 7. Compile the op list and execute it

Renames run first and by hand: MCP `edit` is the only tool that renames.
Take a fresh export after them, so every later file carries final names.

A script then turns the accepted proposals into one JSONL op list per theme,
in this order: `merge` (one per discard) → `memorize` for every surviving
memory (its body, the merged body for a survivor, and its FULL final tag
set: project, kind, theme, the general and topical tags it keeps; legacy
kinds, `retro`, and tags a merge absorbed left out) → `unalias` (each
discard's old name off its survivor) → `alias` → `link` (each related
pair). Spoke → hub links form one last list, run after every theme, once
misfiled spokes carry their final theme. `memorize` replaces the tag set
and keeps aliases, links, and counters, so one write sets a memory's tags.
New hubs are created by `import` from files with fresh UUIDs; existing hubs
are `memorize` ops.

A second script executes a list verbatim through the `trivia` command line
(taxonomy, *Tool semantics*), logging each failure and the index it reached
so a rerun resumes. Detect an auto-merge by the response's exact wording;
a substring test on "merged" fires on mnemonics that contain the word. Run
the smallest theme's list first, then verify it against a tag-filtered
export: every body and tag set equals its op, and UUID, recall count,
aliases, and links survived. Then run the rest. The pika pass ran 1,743
ops this way with no executor agents.

Done when every list has run, a fresh export shows every `memorize` op's
body and tags persisted, and each logged failure is either expected or
resolved by hand.

### 8. Turn lessons into guards and skill patches

A lesson a program can enforce stops being a lesson anyone has to recall.
Two kinds leave memory here.

**Guards.** Gather step 5's `guards` lists into one table, ranked by
`recall_count`: the traps a session keeps looking up are the traps that
keep firing. Show the user the top ten, each with its proposed guard and
size, and let them pick. A pick gets the retro's two markers (session-retro
step 3): the spoke's body ends `Guard wanted: <what would catch it>`,
patched by [Editing an existing memory](../../EDITING.md), and the
follow-ups gain `guard: <what> · stops <trap> · added <date> · open`. A
gardening pass builds no guards: a small one goes to the next working
session, a larger one gets a session of its own. The rest of the table
goes into the close report by count, and comes back at the next pass.

Then check the guards that exist. For each spoke marked `Guarded by
<path>`: the path exists and still names the trap, or the spoke goes back
to `Guard wanted` with a new follow-up line. A guarded spoke whose guard
holds and whose recalls have stopped joins the next pass's archive set.

Done when every pick has both markers and every `Guarded by` path has been
read.

**Skill patches.** Every `avoid` spoke under `theme:memory` is a bug report
against the trivium skills: a recall that used two tags, an `edit` that
tried to change content, a focus pointer nobody verified. For each, patch the skill step it names. A
spoke that is also a general lesson stays (tagged `general:agent-process`,
linked from `general/habits/agent-process`); one that was only a bug report
merges into the history memory.

### 9. Verify with a query that used to fail

Take a fresh export and rerun `stats.py`: kind tags `{1: N}`, every hub and
spoke with a theme, zero off-shape mnemonics, every spoke aliased and
linked, no seed or hub over the cap. Then take a recall that missed in a recent session — `session-start`
names one when it suggests gardening, or the user does — and run it again
exactly. The expected memory comes back in the top three, or the pass isn't
finished: add an alias or fix a tag and rerun. `rate` what came back.

### 10. Close

Report to the user: memories before and after, merges applied, hubs written,
aliases added, skills patched, guards picked and guards left on the table,
and the verification query with its result.
Run `session-retro`; a gardening pass that found a new drift pattern has a
lesson for this skill.

## Anti-patterns

| Don't                                                | Why                                                                                   |
| ---------------------------------------------------- | ------------------------------------------------------------------------------------- |
| Read the corpus through MCP `recall`                 | Every read bumps `recall_count`; the survey itself would distort the ranking.          |
| Merge without `export-0` on disk                     | Merge is the only delete trivia has. The export is the undo.                           |
| Check a done-criterion against an old export         | Tags set through MCP never reach it; take a fresh export first.                        |
| Rely on `automerge`                                  | It compares mnemonics, and retro slugs are built to be distinct. Bodies hold the dupes.|
| Let an agent decide what to merge while it executes  | Judgment on disk, validated; execution verbatim. Irreversible ops get no improvisation.|
| Treat any `limit = 1` hit as the hub                 | Recall returns the nearest neighbour; the mnemonic must match exactly or the hub is absent. |
| Let a hub grow past twelve lines                     | A checklist nobody reads to the end is a list, not a habit. Cluster, evict, then split — in that order. |
| Garden without the user on the archive set           | Merging state into history is irreversible.                                            |
| Slim a hot memory before its cold stores verify      | `memorize` replaces the body. Until the cold copy is recalled intact, the hot one is the only copy in the store. |

## Example

```
User: let's garden the memories; session-start couldn't find the stage-6 lessons last time
You: [export-0 → 448 files; stats.py → 72% never recalled, top 15 carry 68% of recalls,
      two 2026-04 "session retrospective" memories rated -24/-28, 106 off-prefix, 0 hubs]
     Three decisions: themes (tooling, testing, orchestration, review, design,
     transparency, memory, rust-idioms), an archive set of 15 state memories
     (listed), and general tags on the tooling/orchestration/idiom spokes.
User: yes to all three.
You: [rename keeper → history/…; merge ×16; edit tags + remove 16 aliases]
     [decisions.tsv, themes/ staged; 8 theme agents → 59 merge sets, 60 misfiled, 71 hub lines + 11 evict candidates; validator: 0 errors]
     [read every merge set and hub; accepted; two hubs clustered to fit, 9 lines evicted, one theme (installer) split after clustering couldn't hold it]
     [memorize 9 project hubs + 4 general hubs]
     [ops compiled: ~1,400 calls; ran memory (17) first and verified it; the script ran the rest, 2 expected failures]
     [patched session-start step 6; rerun the stage-6 recall with full_text_search="native" → top hit]
     448 → 341 memories, 9 project hubs + 4 general hubs, every spoke aliased and linked.
     The failing recall now returns boltzmann/learned/installer-digests-lock-native-into-generation-id first.
```
