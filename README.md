# llm-wiki

A Claude Code **plugin** with a single **skill, `wiki-query`**, that answers
questions directly against an Obsidian **LLM Wiki** vault on disk.

It is **read-only** and **fully interoperable** with the on-disk format produced by
the [`obsidian-llm-wiki-clean`](https://github.com/A-NGJ) plugin: it reads the
vault's markdown, retrieves the most relevant pages, and replies grounded **only**
in wiki content with Obsidian `[[wiki-link]]` citations and a `## References`
section — in the exact conventions the Obsidian plugin emits, so you can run both
against the same vault interchangeably.

## What it does

- **Grounded answers only.** Replies are drawn solely from your wiki's pages. If the
  wiki doesn't cover a topic, the skill says so and suggests ingesting more sources
  — it never fabricates facts or citations.
- **Interoperable citations.** Cited pages are linked as
  `[[<wikiFolder>/<type>/<slug>]]` (with the wiki-folder prefix; no HTML, no
  `[text](url)`), and every answer ends with a `## References` section.
- **Answers in your language.** The reply matches the language of your question;
  link targets are never translated.
- **Tiered retrieval.** Uses [`qmd`](https://github.com/qmd) hybrid (FTS5 + vector)
  search when it's installed, and **always** falls back to the `index.md` keyword
  map plus a body grep. `qmd` is an optional accelerator — its absence never
  prevents a correct answer.
- **Read-only.** Querying never creates, edits, deletes, or reformats any wiki file.

## Install

```text
/plugin marketplace add /path/to/claude-llm-wiki
/plugin install llm-wiki
```

(Replace `/path/to/claude-llm-wiki` with this repository's path. Once published you
can point `/plugin marketplace add` at the GitHub repo instead.)

After installing, the skill appears as `llm-wiki:wiki-query`.

## Configure your vault

Create a `.llm-wiki.json` at your project root telling the skill where your vault
lives:

```json
{
  "vaultPath": "/path/to/your/vault",
  "wikiFolder": "wiki"
}
```

- `vaultPath` — path to the vault (absolute, or relative to the project root).
- `wikiFolder` — optional, defaults to `"wiki"`. The wiki lives at
  `<vaultPath>/<wikiFolder>/` with `index.md` and `entities/`, `concepts/`,
  `sources/` subfolders.

Alternatively, document the location with a line in your `CLAUDE.md`:

```text
LLM Wiki vault: /path/to/your/vault (wikiFolder: wiki)
```

### Try it against the bundled sample vault

This repo ships a tiny sample vault at `examples/sample-wiki/`. Copy the example
config to use it:

```bash
cp .llm-wiki.json.example .llm-wiki.json
```

`.llm-wiki.json.example` contains:

```json
{
  "vaultPath": "examples/sample-wiki",
  "wikiFolder": "wiki"
}
```

(`.llm-wiki.json` is machine-specific and git-ignored; the committed artifact is
`.llm-wiki.json.example`.)

## Usage

Invoke the skill explicitly:

```text
/llm-wiki:wiki-query what does my wiki say about supervised learning?
```

…or just ask in natural language and the skill triggers on its own:

- "ask my wiki about supervised learning"
- "what does my wiki say about LLMs?"
- "query the wiki about backpropagation"

A typical answer is grounded in your pages and ends with citations:

```text
Your wiki describes supervised learning as … using [[wiki/concepts/supervised-learning]] …

## References
- [[wiki/concepts/supervised-learning|Supervised Learning]] — labeled data, classification vs. regression.
```

## Optional: faster semantic search with `qmd`

If [`qmd`](https://github.com/qmd) is on your `PATH`, the skill uses its hybrid
search. The **first** query against a new vault triggers a one-time index build
(`qmd collection add` + `qmd embed`), which may download embedding models (~2 GB)
and take a few minutes; the skill prints a notice before doing so. qmd's index is
stored **outside** your vault (`~/.cache/qmd`), so indexing never modifies wiki
files. If `qmd` is absent or errors, the skill silently falls back to the keyword
map + body grep — you still get a correct, cited answer.

## Guarantees

- **Read-only**: no writes to your vault, ever.
- **Grounded**: answers come only from loaded wiki content; gaps are reported
  honestly.
- **Interoperable**: links and the `## References` section match the
  `obsidian-llm-wiki-clean` conventions.

## Scope

Query only. Ingesting sources, linting/maintenance, schema editing, index
regeneration, saving answers back into the wiki, multi-vault federation, and running
inside Obsidian are all out of scope.

## License

MIT
