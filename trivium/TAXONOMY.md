# Trivia memory taxonomy

Shared reference for the trivium skills. One namespace, six mnemonic shapes,
four tag rows, and four recall rules. Every skill in this plugin reads and
writes memories in this shape, so a memory written by `session-retro` is one
`session-start` can find and `memory-gardening` can sort.

## Mnemonics

| Shape                            | Kind      | Holds                                                                 |
| -------------------------------- | --------- | --------------------------------------------------------------------- |
| `<slug>/overview`                | `seed`    | What the project is and why. Slow-changing.                           |
| `<slug>/conventions`             | `seed`    | Non-obvious rules, build commands, lint config, the theme list.       |
| `<slug>/current-focus`           | `seed`    | State, in the four-section format below. Changes every session.       |
| `<slug>/habits/<theme>`          | `habits`  | A **hub**: the theme's working set — at most 12 lines, each a rule citing 1–4 spokes. |
| `<slug>/worked/<handle>`         | `worked`  | A **spoke**: an approach that paid off.                               |
| `<slug>/avoid/<handle>`          | `avoid`   | A spoke: an approach that failed, and what to do instead.             |
| `<slug>/learned/<handle>`        | `learned` | A spoke: a durable fact about the domain, a tool, or the codebase.    |
| `<slug>/history/<yyyy-mm>-<arc>` | `archive` | Merged session summaries and retired state. Excluded from recall.     |
| `general/habits/<domain>[-<facet>]` | `habits` | A cross-project hub, keyed by domain (never by a project's theme). |

`<slug>` is, in order of precedence, the clone's `git config trivia.slug`,
the project's `Cargo.toml` `[package].name`, or the **repository** directory's
basename — the parent of `git rev-parse --git-common-dir`, so every worktree
of a clone derives the same slug — lowercased with non-alphanumerics replaced
by hyphens. When a project is renamed, `memory-gardening` renames the prefix
on every memory; `trivia.slug` is the cheaper alternative when the old prefix
should stay. Any other
shape — `<slug>/reference/…`, a bare `<slug>/<thing>`, a sentence with spaces
— is legacy; gardening reshapes it into one of the rows above.

**Spokes stay where they were born.** A lesson that transfers to other
projects keeps its project mnemonic and gains a `general:<domain>` tag; the
matching general hub links to it. Nothing moves between projects.

**Every spoke carries one or two aliases** phrased as the question a future
session asks — "why does cargo check pass but clippy fail on the tests?" The
slug is for humans and hubs. The alias is what recall matches; a slug alone
embeds poorly and loses to older, vaguer memories. Add aliases with
`edit(mnemonic, add_mnemonics = [...])`.

## Tags

| Row     | Values                                                                 | On                                  |
| ------- | ---------------------------------------------------------------------- | ----------------------------------- |
| project | `project:<slug>`                                                       | every project-scoped memory         |
| kind    | `seed` · `habits` · `worked` · `avoid` · `learned` · `archive`         | every memory, exactly one           |
| theme   | `theme:<name>` from the project's declared list                        | every hub and spoke, exactly one    |
| general | `general:<domain>`                                                     | spokes that transfer; general hubs  |

Seeds and archives carry project + kind only. A general hub carries `habits`
+ `general:<domain>` and no project tag.

**Themes** are declared per project in `<slug>/conventions`. Starter list,
trimmed or extended to fit:

- `tooling` — build, lint, test runner, shell, CI gotchas
- `testing` — fixtures, vectors, harnesses, what a test proves
- `orchestration` — subagents, worktrees, fan-out, briefings, Codex
- `review` — spec, plan, and code review rounds
- `design` — design docs, specs, decisions
- `<lang>-idioms` — language idioms, separate from tooling: `rust-idioms`, `scala-idioms`
- `memory` — the memory process itself; `avoid` spokes here are bug reports against these skills
- domain themes as the project needs them (`transparency`, `installer`, `rendering`, …)

**General domains** are the cross-project recall key. Another project recalls
`tags = ["general:rust"]` and gets the lessons without copying them. The
general hubs are fixed across projects, one per domain facet:

| Domain                  | Hubs                                                                                   |
| ----------------------- | -------------------------------------------------------------------------------------- |
| `general:rust`          | `general/habits/rust-toolchain` · `general/habits/rust-idioms` · `general/habits/rust-testing` |
| `general:agent-process` | `general/habits/agent-process` — subagent, Codex, and Claude Code workflow lessons     |
| `general:<lang>`        | `general/habits/<lang>-toolchain` · `-idioms` · `-testing`, added as the language appears |

## Recall rules

1. **One tag per `recall` call.** Trivia's tag filter is OR: two tags widen
   the result set to every project carrying the second tag. Filter on the
   project tag alone.
2. **Specificity goes in the query.** Seeds and hubs: query the exact
   mnemonic, `limit = 1`. Spokes: a natural-phrasing query plus
   `full_text_search` on a distinctive body word.
3. **A hit is exact or it is absent.** Semantic recall always returns the
   nearest neighbour, so `limit = 1` on a missing mnemonic returns some
   *other* memory. A result counts as the seed, hub, or sentinel only when
   its `mnemonic` equals the queried string exactly. Anything else means the
   memory does not exist yet.
4. **`exclude_tags = ["archive"]` on every lessons recall.** Archived state
   is kept for history, never for guidance.

## Body formats

```
worked:   Situation: … | What we did: … | Why it worked: …
avoid:    Situation: … | What we tried: … | Why it failed: … | What to try instead: …
learned:  Fact: … | Where it came from: … | Why it matters: …
```

`Why` is non-negotiable. Without it the lesson cannot survive contact with a
different situation.

A **hub** is the theme's **working set** — the rules most costly to forget
right now — not an index of every spoke. Its body is an ordered list, the
most costly-to-forget rule first. Each line states one rule and cites the
spoke(s) it distills, up to four; spokes that are instances of one rule share
a line:

```
1. Run nightly fmt before declaring CI green; subagents skip it — <slug>/avoid/subagent-acceptance-skips-nightly-fmt
2. Treat every prose sentence about code as a code claim; read the source before writing it — <slug>/avoid/reuse-claims-are-code-claims, <slug>/avoid/design-doc-claims-inherited-by-citation
```

Twelve lines is the cap. Under it, a genuine new rule gets a line at its
priority position; **at the cap, admission is by displacement** — a new line
earns its place by joining an existing rule as a citation, or by being more
costly to forget than the current line 12. A spoke without a hub line is
healthy, not homeless — its aliases and the session-start probes still find
it; it just isn't front of mind. When the cap presses, the moves in order:

1. **Cluster** — combine sibling lines that state one rule into a single line
   citing all their spokes. The test: if the merged rule as written would
   not have prevented each cited spoke's specific mistake, it is two rules.
2. **Evict** — demote the line whose spokes have stopped earning recalls.
   This is a gardening-pass move: only the export's `recall_count` and
   rating counters can say which lines are cold without the survey itself
   bumping them. The spokes keep their aliases and links, so eviction is
   reversible at any pass. Coldness alone never evicts a rule whose
   violation is irreversible; such lines leave only by clustering.
3. **Split the theme** — last resort, only when the surviving lines
   genuinely serve two disciplines; every split adds a hub each
   session-start must load.

**`current-focus`** has four labelled sections, so the parts that go stale
are visibly marked as such:

```
FRONTIER: one sentence, with commit hash and date.
GROUND TRUTH: where to re-derive this — spec directory, roadmap "last refreshed" line, status header;
              then the cold memories, one pointer each: <mnemonic> — load when <task>.
NEXT (claims — verify at the consumption site before planning): …
FOLLOW-UPS: <item> · added YYYY-MM-DD · open | shipped <hash>
```

Follow-ups get a tombstone (`shipped <hash>`) when they land. Silent removal
is how a list rots: the next session re-plans work that already shipped. A
tombstone keeps its line while the focus is under the cap below; at the cap
the oldest shipped lines move to history and one pointer line replaces them.
A project that keeps a retired-follow-ups file in its repo moves a shipped
line there, tombstone intact, at the retro that closes it.

**GROUND TRUTH names at most ten cold memories.** Every retirement adds a
pointer, so an unbudgeted list becomes the weight it was meant to relieve:
on the 2026-11 forsyte pass the pointers were 5.7k of a 12.4k focus, naming
46 memories, 19 of them recalled once or never. Past ten, the list moves
whole to one **index** — a hub line, an index memory, or a README beside the
repo's ledgers — and GROUND TRUTH carries one pointer to that index.

## Between retros

The retro writes the lessons. Before it, a session's memory writes are few
and small: `memorize` takes three kinds of thing.

- **A correction** the user makes to how the agent works: one short spoke in
  the body format above, with its kind and theme tags.
- **A standing fact** the user states that a later session needs: a
  preference, who owns what, a rule of the house.
- **An outside pointer** the user would otherwise restate: an issue URL, a
  commit hash, a document's path.

Each is written once and left alone. The retro gives it its alias and hub
placement and counts it against the retro's budget. Findings, work state, and
lessons wait for the retro, which sorts them into spokes and `current-focus`.

**A ruling lives in the artifact it rules on.** When the user decides
something about a document under work, write the decision into that
document's own decided list in the same turn, or into the ledger file where
the project declares a ledger directory. Memory gets one pointer per
document, written at the retro: its path, what it holds, when to load it. A
running copy of the rulings in memory is re-sent whole on every change and
goes stale between rewrites. In one 2026-11 session two such copies each said
the user had not ruled after she had, one was rewritten six times, and the
retro's budget of three was spent before the retro began.

**An open proposal waits in a file.** A proposal is anything the agent put
to the user that needs an answer: a recommendation, a question, each item of
a numbered list of suggestions. A user answers the part they have attention
for, and the rest scrolls away. When a reply covers some proposals and
passes over others, write the ones passed over into a file in that same
turn: the open list of the document under work, or the project's follow-ups
(the ledger file where the project declares a ledger directory, FOLLOW-UPS
otherwise). One line each: `proposal: <what, in one sentence> · added
<date> · open`. A proposal longer than its line is written whole to a file
beside the work, and the line names the path. Close the reply with one line
naming the proposals still open. A proposal stays `open` until the user
answers it or drops it; silence does neither. In one 2026-12 session a
planning process proposed at the end of a long day was recorded as "given in
chat and in no file", and the proposal itself was never written down.

These rules have to reach a session that never invokes a trivium skill, so
their short form lives in the project's agent instruction file:
`project-trivia-setup` writes it there and `session-start` checks for it.

## Weight: hot and cold

A **hot** memory is one a session loads by default: the seeds, every hub,
and any spoke that `<slug>/conventions` or a hub line tells every session of
a kind to load — a rulings ledger, a name roster. A hot memory is read on
every load and re-sent whole on every rewrite, so its size is paid each
session. A **cold** memory is loaded by task, through a pointer in the
focus's GROUND TRUTH or on a hub line.

**The cap: a hot memory stays under 10,000 characters.** Measure it with the
verify recall you already make: `truncate = 200` prints the remainder as
`(N more chars)`. A seed rewritten whole each session has no natural brake,
and a ledger that keeps its evidence beside each ruling grows with every
ruling; on the 2026-09 forsyte pass the focus had reached 32k and the
rulings ledger 21k while every spoke in the corpus was aliased, linked, and
unduplicated — the weight sat in two memories.

**The cap bounds one memory; the cost is the load.** A session's **load** is
everything its entry step reads before work starts: the seeds, the day's
hubs, and every memory a skill or the conventions tells that kind of session
to read. Weigh the load beside each memory. A split whose parts the same
session reads together meets the cap and leaves the load where it was: on
the 2026-11 forsyte pass a 36k ledger became three memories under the cap
and a read still carried 30k of them, inside a load of 100k across ten
memories, four of them capped.

Sort content by **when it is needed**, not by when it was learned, and by
**reach**, not by size. What every unit of work needs — every chapter, every
module — stays to hand at any size. What has served its purpose moves to
colder storage, however small: a research deep-dive that settled one chapter
is cold the day that chapter passes.

| Content                                                | Home                                                                 |
| ------------------------------------------------------ | -------------------------------------------------------------------- |
| Where the work stands and what is next                 | `current-focus`                                                      |
| A standing decision or ruling                          | ONE line in a `learned` ledger spoke; hot when every session of a kind loads it |
| The evidence and site history behind a ruling          | a `learned` log spoke, cold; the ledger names it                     |
| A working list — debts owed, facts still unverified    | its own `learned` spoke, cold                                        |
| Follow-ups shipped more than a week ago                | `<slug>/history/<yyyy-mm>-<arc>`, verbatim, tombstones intact        |
| A record that grows with the work                      | a **ledger file** in the repo, keyed by unit of work; a pointer memory keeps its aliases |
| Research or history that has served its purpose        | a file in the repo; a pointer memory keeps its aliases               |

**Retiring** is the move from hot to cold, in this order: write the cold
memory, verify it with a tag-filtered recall, then rewrite the hot one with a
pointer in the content's place. Text moves verbatim. Each quoted phrase,
hash, or "still open" claim it carries is checked against its source as it
moves — a claim that rode in the focus for weeks has usually drifted, and
retiring is the one time every line is read.

### A record that grows with the work belongs in the repo

In a code project a decision ends up in the code, a test, or a lint rule,
and memory keeps only the lesson. Some artifacts cannot hold their own
decisions: prose, where a deliberate oddity reads exactly like a slip; a
dataset; a design still on paper. There every session makes **rulings** that
must live beside the artifact, and nothing throttles them — the retro's
budget counts lessons, and a ruling dropped is a ruling re-litigated. A
memory holding such a record outgrows any cap in days: forsyte's two ledgers
grew about 1k characters a day, and its hot memories were back over the cap
one evening after a weight pass.

The sign is **regrowth**: a memory slimmed within the month and over the cap
again. Regrowth means the content is a record, and a record goes to a
**ledger file** in the repo. A ledger was always loaded whole by exact name,
so it gives up nothing semantic recall offered; as a file it is grepped by
unit of work, grows by one-line diffs, keeps its history in git, and can be
read and corrected by the user.

- **Declare the directory** in `<slug>/conventions` and in the project's
  `CLAUDE.md` or `AGENTS.md`, with a README that says what each kind of
  session reads from it and where a new ruling lands.
- **Write a ruling to its file in the session that makes it**: under the
  heading of the unit of work it binds, or in the standing file when it
  binds several. A dictionary of ruled words is consulted by `grep`, one
  lookup per candidate.
- **Move a memory out** by script: copy its body verbatim from an export
  into the file, check that every line arrived, then replace the body with
  a pointer to the file. The memory keeps its mnemonic, aliases, tags, and
  links, so questions and hub citations still route to it.

On the 2026-11 forsyte pass this moved 47 memories into files, took the
corpus from 1,072k to 682k characters, and cut an editing read's load from
about 100k to 44k.

## Tool semantics worth knowing

- `edit` changes mnemonics, aliases, and tags. It cannot change a body.
- For long or multi-section body edits, follow
  [Editing an existing memory](EDITING.md): export, patch the file, and
  import. For a short, fully visible spoke, `memorize` with the **same
  mnemonic** overwrites the content, **replaces the tag set** with the one
  you pass, and keeps the memory's aliases and links. Pass the full tag set.
- **Verify the tags survived.** `memorize` onto an existing mnemonic has been
  observed dropping the tag set entirely *despite* the call passing it —
  three times in one session, on a `current-focus` seed and two hubs. The
  write reports success and the memory still scores ~1.5 on a bare-mnemonic
  query, so nothing looks wrong; only the **tag-filtered** recall misses it,
  and it misses by returning a plausible stale memory rather than nothing.
  After any `memorize` onto an existing mnemonic, re-`recall` it *with the
  tag filter* and read the `tags:` line. Repair with `edit(mnemonic,
  add_tags = [...])`, whose response echoes the resulting tag set. A
  bare-mnemonic recall is not a sufficient check: it succeeds precisely when
  the filtered one fails.
- `memorize` with a *new* mnemonic that lands within distance 0.15 of an
  existing one is auto-merged into it. Read the response: if it reports a
  merge, the memory you meant to create does not exist under your name.
- `merge(keep, discard)` deletes `discard`, appends its body to `keep`,
  unions its tags onto `keep`, and **keeps `discard`'s mnemonic as an alias**
  on `keep`. Follow a merge with `edit(keep, remove_tags = …)` to restore a
  clean tag set, and `remove_mnemonics` when the old name should stop
  attracting recall (archives), or leave it when it should (spokes).
- `edit(new_mnemonic = …)` drops the old name: it does not stay as an alias.
  When the old name should keep attracting recall, add it back with
  `add_mnemonics` in a second call.
- `edit(new_mnemonic = …)` fails with `UNIQUE constraint failed:
  mnemonics.text` when the new name already exists as an alias, on this
  memory or another. Choose a different name, or remove the alias first.
- `import` matches an existing memory by UUID, replaces its body, and adds
  any aliases the file lists. It ignores a changed mnemonic or tag list and
  reports the memory `unchanged` when only those differ. A file with a fresh
  UUID creates a memory carrying the file's tags and skips `memorize`'s
  auto-merge, which makes it the way to create a hub or a history memory
  whose name sits close to its siblings'.
- The `trivia` command line carries `merge`, `link`, `memorize -t <tag>`,
  `add-mnemonic`, `remove-mnemonic`, `export`, and `import`. Renames and
  tag add/remove exist only in MCP `edit`. Command-line `memorize` onto an
  existing mnemonic replaces the tag set and keeps the UUID, aliases, links,
  and recall counters (593 of 593 writes verified on the 2026-11 pika pass),
  so a script can retag a corpus. Put `--` before the positional arguments:
  a body that starts with a dash parses as a flag.
- Ranking counts use. An exact-mnemonic `limit = 1` recall of a hub written
  today can return an older, well-rated sibling hub instead: on the
  2026-12-09 running-notes pass `<slug>/habits/design` scored 1.015 against
  `<slug>/habits/planning` at 1.023. After creating a hub, recall it by exact
  mnemonic with `limit = 1`; if a sibling comes back, `rate` the new hub
  useful and repeat.
- `recall` prints every link a memory has, in both directions, and
  `truncate` shortens only the body. A hub that every spoke of its theme
  links to prints one mnemonic per spoke on each recall.
- There is no delete. Merge is the only removal, and an export is the only
  undo.
