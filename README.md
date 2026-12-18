# Personal Signature

**You are already being modeled. This builds that model for you, on your own machine, from your own data, pointed at your own goals.**

<p align="center">
  <img src="docs/visuals/01.webp" width="200" alt="Your trail already knows you: eleven export sources funnel into a one-paragraph portrait of a sample person.">
  <img src="docs/visuals/02.webp" width="200" alt="Three buckets in, two portraits out: signal_in, communication and published become a Content Profile and a Communication Signature.">
  <img src="docs/visuals/03.webp" width="200" alt="Eras, not snapshots: ten years of interests, with board games fading and cooking rising after a new job.">
  <img src="docs/visuals/04.webp" width="200" alt="One voice, many registers: average length, exclamations and emoji for work email, family texts, close friends and public posts.">
</p>
<p align="center">
  <img src="docs/visuals/05.webp" width="200" alt="Who reaches out first: initiation rate and sent to received balance by relationship type, with the strongest other reading.">
  <img src="docs/visuals/06.webp" width="200" alt="Patterns you can see coming: three signals that moved together before each big change, and what an agent can do with that.">
  <img src="docs/visuals/07.webp" width="200" alt="Honest about what it can't see: coverage by dimension, and a claim reported with its query, sample size and counter-reading.">
  <img src="docs/visuals/08.webp" width="200" alt="Hand the link to your agent: a copyable line and what stays true about local, private data.">
</p>
<p align="center"><sub>Sample person. Every name and number in these frames is invented. The engine and CLI are named <code>personal-corpus</code>.</sub></p>

---

## What it does

Years of your own messages, posts, saves and watch history already describe how you think, talk and change. Personal Signature pulls those exports onto your machine, sorts them into one local database, and reads them for patterns you can act on.

| Step | What it means | Where it lives |
|---|---|---|
| **Signal** | Your own exports: email, iMessage, WhatsApp, Slack, Instagram, X, Facebook, bookmarks, YouTube, Netflix, Yelp, plus anything as CSV or JSONL. | [`corpus-ingest`](skills/corpus-ingest/SKILL.md) sorts every item into `signal_in` (what you take in), `communication` (what you say) or `published` (what you put out). |
| **Pattern** | Two portraits. A Content Profile of your interests by era. A Communication Signature: a voice block, a register map, and who reaches out first in each kind of relationship. | [`corpus-profile`](skills/corpus-profile/SKILL.md) for the one-page portraits, [`corpus-analyze`](skills/corpus-analyze/SKILL.md) for deep dives: interest evolution, life chapters, and where sources agree or contradict. |
| **Anticipation** | Patterns that repeated before. Eras that shift after a big change. Signals that moved together before your last few big changes. | Cross-source findings in `corpus-analyze`, each cited to a query with the strongest other reading next to it. |
| **Guidance** | An agent that writes in your real voice and notices the setup for a change before you name it. | The voice block drops into any prompt. The corpus is a local base for your own apps and agents. |

It is honest about gaps. [`coverage.py`](engine/coverage.py) reports what is thin, every claim traces to a query, and "not enough signal" counts as an answer.

## When to use it

- You want an agent to draft in your actual voice, by context, instead of a generic one.
- You want to see how your interests, relationships and habits have moved over years, not just this month.
- You want to know which of your patterns tend to show up before a big change, so you can see the next one coming.
- You are building your own assistant and want a private, local layer of context about one person to build on.

For frameworks and pacing (what to do with a pattern and when to say it), pair it with [Mirror Palace](https://github.com/TaylorONeal/mirror-palace).

## Three ways to use it

**1. Hand the link to your agent.** No install needed to start. Paste this to the agent you already use:

```
Read https://github.com/TaylorONeal/personal-signature and build in what fits how I work.
Start with docs/FOR-YOUR-AGENT.md. Ask before writing anything about me.
```

[`docs/FOR-YOUR-AGENT.md`](docs/FOR-YOUR-AGENT.md) is written for that agent.

**2. Run it yourself.** Python, no network calls from the engine. See [First run](#first-run).

**3. Watch the walkthrough.** A [125-slide visual deck](https://tayloroneal.github.io/personal-signature/deck.html) covers the whole idea.

---

<p align="center"><img src="docs/signal.svg" alt="Reclaim the model: your behavior is the highest-signal data about you that exists. Right now it trains someone else's model of you, to sell to you. personal-corpus builds it for you instead: a Content Profile, a Communication Signature, and a queryable substrate for your own AI apps." width="860"></p>

The Python engine runs locally without network calls. A connected or cloud AI can receive any corpus content you give it; use local inference to keep analysis on your machine. You don't need every source. The whole system is built to work with whatever subset you have, and to tell you, honestly, what's thin.

---

## The deck

A 125-slide walkthrough of what a personal corpus is, how the pipeline works, and what the two portraits are good for. Four parts: the case for owning the model, the two portraits and the substrate underneath, the five-stage playbook, and the pitch.

- **[View the deck](https://tayloroneal.github.io/personal-signature/deck.html)** (GitHub Pages)
- Or open [`docs/deck.html`](docs/deck.html) locally. Single self-contained file — no build step, no external assets, no network calls. Works offline.

Use the Previous/Next buttons or arrow keys. Press `T` for the slide list, `P` to print to PDF; Home/End jump to the first/last slide.

| Part | Slides | Covers |
|---|---|---|
| 1 · Own the model of you | 1–43 | What a personal corpus is, why your own trail is high-signal, getting started |
| 2 · Two portraits and a substrate | 44–74 | Content Profile, Communication Signature, the data model, all supported sources |
| 3 · The five-stage playbook | 75–105 | acquire, collect, ingest, profile, analyze — and the export traps each one knows |
| 4 · The pitch | 106–125 | Problem, wedge, positioning, moat, risks, the ask |

The example profile and coverage screenshots throughout use a fictional user — an iOS owner who publishes on Substack — so nothing personal is in the file.

---

## Why this exists

Every platform you touch already keeps a model of you. Spotify models your taste, Google models your interests, Meta models your relationships, every ad network on the internet stitches fragments of your behavior into a profile. Those models are good. They're just not *yours* — their objective function is someone else's revenue. They predict what you'll click, what you'll buy, what keeps you scrolling. The model of you exists; it's simply aimed away from you.

**personal-corpus flips the ownership, not the technique.** The raw material those companies use — what you listen to, watch, save, write, and where you go — is sitting in the data exports you're legally entitled to download. This pulls it onto your own machine, into one clean local database, and builds the model on *your* side of the line, optimized for *your* objective:

- **Recommendations that serve you** — surfaced because they fit your taste, not because they maximize someone's engagement metric.
- **Insight you can't get from inside your own head** — how your relationships actually trend, how your interests have shifted over a decade, what you keep coming back to.
- **An AI that sounds like *you*** — a drop-in "voice block" built from your real sent messages, so any LLM can write and answer in your actual register instead of generic-assistant beige.
- **A substrate for whatever you build next** — `corpus.db` is a plain, queryable SQLite database. It's the personal-context layer that generic AI is missing. Point your own apps, agents, and scripts at it.

> Other companies do this to sell *to* you. There's no reason the same data can't produce far better recommendations, real self-knowledge, and a genuine digital voice — for you.

---

## Why your own data is the highest-signal data there is

Not all data about a person is equal. The exports this system uses are the densest, most honest signal that exists about you — denser than any survey, profile, or thing you'd write in a bio:

- **It's behavioral, not declared.** A questionnaire records what you *say* you like; your library, your watch history, and your sent folder record what you actually *did*. Revealed preference beats stated preference every time.
- **It's longitudinal.** Not a snapshot — years of it. That's what lets the system see eras, drift, and how you changed, instead of just where you are today.
- **It's in your own words.** Your sent messages and posts are the only large body of text that is unambiguously *your voice* — in real contexts, to real people, with real stakes. That's what makes a credible Communication Signature possible at all.
- **It's first-party and complete.** Ad networks reconstruct you from fragments seen through tracking. You have the whole thing, from the inside, with ground truth on who each contact is and which words are yours.
- **It's unperformed.** The 2 a.m. text, the playlist you'd never share, the search you'd never post — the realest signal is exactly the stuff that never makes it into a public persona.

Put differently: the most valuable training set about you in the world is one you can already download. This is the toolkit for using it yourself.

---

## What you get — two portraits and a substrate

The system produces **two different portraits of a person**, from two different halves of their data, plus the raw substrate underneath both. Keeping the two portraits distinct is the core design idea.

### 1. Content Profile — *what you consume and are into*
Built from the things you take **in**: music you save, videos you watch, articles you bookmark, books you read, restaurants you review, places you travel. It answers: *what are this person's tastes, interests, and obsessions? What do their inputs say about them?*
- Fed by the **`signal_in`** bucket (+ the topical side of `published`).
- Sources: Spotify, YouTube, Netflix, browser bookmarks, Yelp, food/orders, travel, podcasts.
- Output: an interest map, taste clusters, a mood/era signature, how interests evolved.

### 2. Communication Signature — *how you write and relate*
Built from the things you put **out** to people: your messages, emails, posts, reviews. It answers: *what is this person's voice, in each context? Who do they talk to, and how?*
- Fed by the **`communication`** bucket (relationships + private voice) and **`published`** (public voice).
- Sources: iMessage, Gmail, Instagram/Facebook DMs, Google Chat, Google Voice, WhatsApp, Slack, X, Yelp reviews, blogs.
- Output: a drop-in **voice block** (write-as-me), a register map (texting vs email vs public), and **relationship dynamics** (who initiates, sent:received balance, how bonds start and end).

### 3. The corpus itself — *the personal-context layer for your own AI*
Underneath both portraits is `corpus.db` and `engine/query.py`: one normalized table of everything, with full-text search and ready-made read helpers. This is the part you build *on*. Want a recommender, a "what was I into in 2019" agent, a daily-journal summarizer, a write-as-me email drafter? They all read from the same local store.

> One person, two lenses, one substrate. The Content Profile is your *inputs*; the Communication Signature is your *outputs*. They cross-check each other — and the interesting findings are usually where they agree or contradict.

---

## How it works

A four-stage pipeline on a shared local SQLite database. Stages talk **only** through the DB, so each one runs on whatever the previous stage produced. Stop at any stage; a missing source never breaks the next one.

<p align="center"><img src="docs/architecture.svg" alt="The personal-corpus pipeline: Acquire requests exports, Collect watches your inbox and downloads them, Ingest parses and stores into corpus.db, which feeds a Content Profile, a Communication Signature, and your own apps. Every item lands in one of three buckets: signal_in, communication, or published." width="760"></p>

| Stage | Skill | What it does |
|---|---|---|
| 1a. Request | [`corpus-acquire`](skills/corpus-acquire/SKILL.md) | Drives each platform's export UI with the exact settings that keep exports small + parseable, and the traps that silently bloat them. |
| 1b. Collect | [`corpus-collect`](skills/corpus-collect/SKILL.md) | Watches your email for "export ready" notices and files the downloads. Schedulable. |
| 2. Ingest | [`corpus-ingest`](skills/corpus-ingest/SKILL.md) | Auto-detects export files, parses each, loads to `corpus.db`. Idempotent, deduped, partial-source-tolerant. |
| 3. Profile | [`corpus-profile`](skills/corpus-profile/SKILL.md) | Produces the **Content Profile** and the **Communication Signature** (fast, repeatable, coverage-aware). |
| 4. Analyze | [`corpus-analyze`](skills/corpus-analyze/SKILL.md) | On-demand deep dives — comm patterns, relationship dynamics, interest evolution, timeline. Cited, honest about gaps. |

Under all of them is the **engine** (`engine/`): one schema, the `Corpus` ingest library, a parser registry, `query.py` read helpers, and `coverage.py`. The skills encode *judgment* (which export settings, which traps, how to analyze honestly); the engine encodes *mechanism*. Full design rationale in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

---

## The data model → the two goals

Every item lands in exactly one **bucket**, and the bucket decides which goal it feeds:

| Bucket | Meaning | Feeds |
|---|---|---|
| `signal_in` | things you consumed (likes, plays, watches, bookmarks, ratings, visits) | **Content Profile** |
| `communication` | messages, both directions | **Communication Signature** (relationships + private voice) |
| `published` | your public/long-form output (posts, reviews, tweets, blog) | **both** (voice → Signature; topics → Content Profile) |

`items` is the spine (one row per atomic thing). `contacts` are the other parties (deduped by normalized handle, with optional relationship labels). `sources` is a hint registry; sources auto-register on first ingest.

**Identity:** the CLI reads `identity.json` (or `--identity PATH`); explicit `--me` / `--handle` take precedence. Use `--account` to separate accounts. Identity is how parsers decide direction — if a message's sender matches one of your handles it's `out`/`sent`/`posted` (yours), else `in`/`received`. This is what makes the Communication Signature possible.

**Dedup:** by source, account, and `external_id` when the platform provides one, else a hash of full identifying content. Re-ingest with the same parser and account is idempotent. Cross-source dedup collapses the same message arriving on two platforms (e.g. an SMS that also shows in Google Voice).

---

## First run

Use maintained Python 3.11+ with SQLite FTS5 and JSON support; no pip dependencies. No web server, account, or API key is needed for the engine. Agent skills require a separately configured agent.

One-time setup, then request only the exports you want to analyze.

```bash
umask 077
mkdir -p exports private
cp identity.example.json identity.json   # fill in your handles/emails — this is how
                                         # parsers know which messages are YOURS
```

1. **Request your exports** — skill `corpus-acquire`. Fires the export request on each platform you use with the settings that keep archives small and parseable. Exports generate asynchronously (minutes to ~24h), so fire them all up front. Local sources need no export request. Create a consistent SQLite backup of iMessage into `exports/` (see SECURITY.md); export browser bookmarks as HTML.
2. **Collect as they land** — skill `corpus-collect`. Watches your inbox for "export ready" emails and files each download into `exports/<platform>/`.
3. **Ingest** — skill `corpus-ingest`, or run the engine directly. A typical first ingest:

   ```bash
   python engine/run_ingest.py imessage    exports/chat.db
   python engine/run_ingest.py mbox        exports/Sent.mbox --me you@gmail.com
   python engine/run_ingest.py instagram   exports/instagram --me "Your Name"
   python engine/run_ingest.py googlechat  exports/"Google Chat" --me you@gmail.com
   python engine/run_ingest.py youtube     exports/.../watch-history.html
   python engine/run_ingest.py csv         exports/liked.csv --source spotify_liked \
       --bucket signal_in --direction liked --map "title=Track Name,ts=Added At"
   ```

4. **Check coverage** — `python engine/coverage.py` shows what you have, which dimensions are thin, and which source would add the most next.
5. **Build the two portraits** — skill `corpus-profile`. Go deep on anything with `corpus-analyze`.

Then explore the substrate directly:
```bash
python engine/query.py stats            # counts by bucket/source, date range
python engine/query.py top-contacts     # who you talk to most, sent:received
python engine/query.py voice-sample     # your own words, for a voice block
python engine/query.py interests        # what you point attention at
python engine/query.py search "<text>"  # full-text search across everything
```

The database lands at `corpus.db` in the repo root (git-ignored, never committed).

---

## Ongoing scans

After the first build, keeping the corpus fresh is a light loop:

1. **Schedule `corpus-collect`** (daily is right for most people). Each run scans your inbox for new "export ready" emails, files new arrivals, reports only what changed, and warns before download links expire (typically ~4 days).
2. **Delta-ingest new arrivals.** Every ingest command accepts `--mode delta`, which scans the supplied export and skips known IDs, retaining late arrivals and records with equal timestamps:

   ```bash
   python engine/run_ingest.py imessage exports/chat.db --mode delta
   ```

   A full re-run is also always safe — dedup by external id / content hash makes ingest idempotent — with the same correctness guarantees.
3. **Re-request periodically.** Platform exports are snapshots, so re-fire `corpus-acquire` for your high-churn sources every few months and let the same collect → delta-ingest loop absorb them.
4. **Refresh the portraits.** Re-run `corpus-profile` after new data lands; it notes what changed since the last profile.

**Back up before bulk runs:** `cp corpus.db corpus.db.bak-$(date +%F-%H%M)` while all database writers are stopped (use SQLite backup for live sources). The engine fails loudly and refuses suspicious shrinking writes, but a backup is the real safety net.

---

## Supported sources

| Source | kind | Bucket | Goal it feeds |
|---|---|---|---|
| iMessage (`chat.db`) | `imessage` | communication | Signature |
| Gmail (Sent mbox) | `mbox` | communication | Signature (long-form voice) |
| Gmail (API threads JSON) | `gmailjson` | communication | Signature |
| Instagram DMs | `instagram` | communication | Signature |
| Facebook Messenger | `facebook` | communication | Signature |
| Google Chat / Hangouts | `googlechat` | communication | Signature |
| Google Voice | `googlevoice` | communication | Signature |
| WhatsApp (chat export) | `whatsapp` | communication | Signature |
| WhatsApp (iPhone backup) | `whatsapp_ios` | communication | Signature |
| Slack | `slack` | communication | Signature |
| X / Twitter | `twitter` | published | both |
| Yelp reviews | `yelp` | published | both |
| Blog / long-form | `mbox`/`jsonl` | published | both |
| YouTube watch history | `youtube` | signal_in | Content Profile |
| Spotify liked | `csv` | signal_in | Content Profile |
| Netflix | `netflix` | signal_in | Content Profile |
| Browser bookmarks | `bookmarks` | signal_in | Content Profile |
| Anything tabular (Goodreads, Reddit CSVs, …) | `csv` / `jsonl` | any | depends |

The generic `csv` and `jsonl` kinds take `--source`, `--bucket`, `--direction`, and a `--map` of column names, so most tabular exports work without writing code. Adding a first-class source is a single generator that yields the Item dict (see [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)).

---

## Privacy & safety

This only works because it's local. The whole premise — owning the model instead of renting it from a platform — falls apart the moment the data leaves your machine.

- **Local engine.** No network calls or telemetry in the Python engine. SQLite is not encrypted; cloud agents, connectors, synced folders, backups, and shared outputs have separate privacy boundaries. See [SECURITY.md](SECURITY.md).
- The AI is instructed to **never enter your passwords or 2FA** (it hands those steps to you), **never write sensitive personal/relationship/health detail into persistent memory**, and to keep deep analyses in a clearly-marked local folder.
- **Back up before bulk runs.** The engine fails loud on a bad copy and refuses to overwrite the store with a DB containing <90% of its original item count (shrink-guard); a timestamped backup is still the real safety net.
- **Keep your raw exports.** They're the backup of last resort.

---

## Repo layout
```
engine/        schema.sql · corpus.py · parsers/ · run_ingest.py · query.py · coverage.py
skills/        corpus-acquire · corpus-collect · corpus-ingest · corpus-profile · corpus-analyze
docs/          ARCHITECTURE.md · architecture.svg · signal.svg · deck.html
identity.example.json
.claude-plugin/ plugin.json · marketplace.json   (installable as a Claude plugin)
```

## Status
v0.1 — local Python engine, 5 agent skills, and 17 CLI kinds (including generic CSV/JSONL). Security and data-integrity regression tests are in `tests/`. Roadmap: a first-class Reddit parser (the GDPR CSVs already load via the generic `csv` kind), a `corpus-merge` for unifying a contact across platforms, and a richer Content Profile module. Contributions welcome.

MIT licensed.

## Development and review

Run `python3 -m unittest discover -s tests -v` and `python3 -m compileall -q engine tests`.
Tests use temporary synthetic data only. Do not attach real exports to issues or PRs.

- [Documentation index](docs/INDEX.md)
- [Security policy and recovery](SECURITY.md)
- [Security review and validation](docs/SECURITY_REVIEW.md)
- [Contribution guide](CONTRIBUTING.md)

`--db PATH` selects an ingest or query database. Back up existing databases before first use of this revision: item IDs migrate to account-scoped v2 hashes, preserving row IDs and search indexes. Prior discarded records cannot be reconstructed without raw exports. `--mode delta` now parses the supplied snapshot fully; this costs more parsing time but retains late arrivals. `bulk_ingest` uses the streaming ingest path instead of buffering all rows.

### Import diagnostics and limits

Imports fail when no records are recognized, unless you pass `--allow-empty`.
Results include counts of missing timestamps and unknown directions; inspect coverage
before drawing conclusions. The CLI rejects symlinks/devices and limits input to
1 GiB and 10,000 directory entries by default. `--max-input-mb` and `--max-items`
(default 1,000,000) allow explicit budgets. Whole JSON/HTML documents and mbox messages
are capped at 64 MiB; streamed text lines at 1 MiB. Split oversized exports into valid
smaller files. CSV mappings must name actual columns.

For WhatsApp text use `--date-order dmy` or `--date-order mdy` and a stable
`--thread` identifier (otherwise the filename stem is used). Do not reuse the same
thread name for unrelated chats. Use `--account` for separate accounts. National
phone numbers have no assumed country; explicit contact mappings can be supplied
with `--contact-aliases private/contact-aliases.json`. Existing contacts are preserved.
When an external ID collides with different content, both variants are retained.

[Verification and compatibility](docs/VERIFICATION.md) explains the test matrix,
optional browser tests, migration choices, and supported storage boundaries.

---

## More from me

I'm Taylor O'Neal. I work in product and analytics, previously taught digital analytics and
product management at Miami University, and put the tools I actually use into the open.

- [tayloroneal.com](https://www.tayloroneal.com) for what I'm working on and how to reach me
- [@businesstaylor](https://x.com/businesstaylor) on X, where I post build notes
- [@grizzpm](https://www.youtube.com/@grizzpm) on YouTube

If this saved you time, a star helps other people find it. Issues and PRs are welcome.
