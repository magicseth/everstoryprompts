# EverStory

Two things live in this repo:

1. **CLI entry generator** (`src/`) — batch-generate kid-friendly Wikipedia
   entries to TSV. Documented below.
2. **Prompt Studio** (`convex/` + `web/`) — a Convex web app for iterating on
   the description prompt and catching regressions. See
   [Prompt Studio](#prompt-studio-convex-app).

---

# EverStory entry generator (CLI)

Generates kid-friendly (curious four-year-old) encyclopedia entries from
Wikipedia, in the EverStory tone and column format.

For each item it:

1. Fetches **Simple English Wikipedia** first, falling back to / supplementing
   with **English Wikipedia** (with a search step if the exact title misses).
2. Uses the **Claude API** to rewrite the article into the EverStory voice and
   to extract the structured fields (origin date, "years ago", origin place,
   GPS, Next_12, Tags).
3. Emits a tab-separated row matching the spreadsheet columns.

The audio and image columns (`*_Audio_File_Link`, `Item_Image_File_Link`,
`Image_Source_Link`, `Image Credit`) are produced by other pipelines and are
left blank.

## Setup

```bash
npm install
export ANTHROPIC_API_KEY=sk-ant-...
```

## Usage

Single item, printed to stdout (with header):

```bash
npm run gen -- "Octopus"
# or
npx tsx src/index.ts "Octopus"
```

Several items at once:

```bash
npx tsx src/index.ts "Octopus" "Telescope" "Origami"
```

Batch from a file (one name per line; `#` comments allowed) to a TSV file:

```bash
npx tsx src/index.ts --batch items.txt --out entries.tsv
```

Append more rows to an existing TSV (no second header):

```bash
npx tsx src/index.ts "Volcano" --out entries.tsv --no-header
```

## Options

| Flag | Meaning |
| --- | --- |
| `-b, --batch <file>` | Read one item name per line from `<file>`. |
| `-o, --out <file>` | Write TSV to `<file>` (refuses to overwrite unless `--no-header` appends). |
| `-m, --model <id>` | Claude model. Default: `$CLAUDE_MODEL` or `claude-sonnet-4-6`. |
| `--no-header` | Omit the header row (for appending). |
| `-h, --help` | Help. |

For the warmest tone matching, try a stronger model:

```bash
npx tsx src/index.ts "Octopus" --model claude-opus-4-8
```

## Columns produced

`Item_Name`, `Item_Description_Text`, `Date_Of_Origin_Calendar`,
`Date_Of_Origin_Years_Ago`, `Location_Of_Origin_Place_Name`,
`Location_Of_Origin_GPS`, `Next_12`, `Tags`, `Sources` — in the full column
order from the source spreadsheet. Empty cells are intentional (unknown facts
or pipeline-owned audio/image fields).

## Notes

- The tone/editorial rules live in `src/generate.ts` (`TONE_GUIDE`). Edit there
  to tune voice, length, or which facts to include.
- The model is instructed to leave a field empty rather than invent unsupported
  facts, so animals/objects without a clear origin in the article may have blank
  date/location cells.
- Output goes to stdout/file; progress (`✓`/`✗` per item) goes to stderr, so you
  can pipe a clean TSV: `npx tsx src/index.ts "Cat" > cat.tsv`.

---

# Prompt Studio (Convex app)

A web app for tuning the EverStory description prompt and spotting regressions.

**The loop it supports**

1. **Type a topic** → it fetches Wikipedia and generates a kid-friendly entry
   using the *active* prompt version.
2. **Give feedback** on any description ("too long", "always name the inventor").
3. **Improve prompt & re-run all** → an LLM rewrites the full prompt from your
   feedback, creates a new version, and re-generates **every** topic.
4. **Regression tab** → diff any two versions across all topics, with changed
   topics flagged and word-level highlighting, so you can confirm a fix didn't
   quietly break other entries.

Wikipedia text is fetched once per topic and cached, so cross-version diffs
reflect prompt changes — not Wikipedia variance.

## Architecture

- `convex/` — backend. `schema.ts` (prompts / topics / generations / feedback),
  `generate.ts` (Wikipedia fetch + Claude structured generation),
  `promptEngine.ts` (feedback → new prompt → re-run all), `generations.ts`
  (incl. `compare` for regressions). Served as a static site via the
  `@convex-dev/static-hosting` component (`http.ts`, `staticHosting.ts`).
- `web/` — Vite + React + Tailwind SPA (Studio / Versions / Regression tabs).

## Run it locally

```bash
npm install

# 1. Start the Convex backend (writes .env.local with VITE_CONVEX_URL)
npx convex dev          # leave running

# 2. Set the API key on the deployment (required for real generations)
npx convex env set ANTHROPIC_API_KEY sk-ant-...
# optional: npx convex env set CLAUDE_MODEL claude-opus-4-8

# 3a. Dev frontend with hot reload:
npm run dev:web
# 3b. …or serve the built SPA from Convex static hosting:
npm run build && npx @convex-dev/static-hosting upload
#     then open the VITE_CONVEX_SITE_URL printed in .env.local
```

`npm run dev` runs the Convex backend and the Vite dev server together.

## Deploy to the cloud

```bash
npx convex deploy                 # backend → *.convex.cloud
npm run deploy                    # builds + uploads SPA → *.convex.site
```
Set `ANTHROPIC_API_KEY` on the prod deployment too:
`npx convex env set --prod ANTHROPIC_API_KEY sk-ant-...`.

## Deployment env vars

| Var | Required | Default | Purpose |
| --- | --- | --- | --- |
| `ANTHROPIC_API_KEY` | yes | — | Generation + prompt-rewrite calls. Without it, generations land as `status: error`. |
| `CLAUDE_MODEL` | no | `claude-sonnet-4-6` | Model for descriptions. |
| `PROMPT_MODEL` | no | falls back to `CLAUDE_MODEL` | Model for the prompt-rewrite step. |
