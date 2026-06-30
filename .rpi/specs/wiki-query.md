---
domain: wiki-query
feature: wiki-query
last_updated: 2026-06-30T15:47:18+02:00
updated_by: .rpi/designs/2026-06-30-llm-wiki-query-skill-and-plugin.md
---

# wiki-query

## Purpose

Let a Claude Code user ask questions of their Obsidian LLM Wiki and get answers
grounded only in the wiki's own pages, cited with Obsidian `[[wiki-links]]` — read
the vault's markdown directly, never modify it, and stay fully interoperable with
the format produced by the `obsidian-llm-wiki-clean` plugin.

## Scenarios

### Answering a question from relevant wiki pages
Given a configured wiki vault that contains pages relevant to the user's question
When the user asks the wiki a question (e.g. "what does my wiki say about supervised learning?")
Then the answer is drawn only from the content of those pages, is written in the same
language as the question, references the relevant pages as Obsidian `[[wiki-links]]`
that include the wiki-folder prefix, and ends with a `## References` section listing
each cited page with a brief description.

### Citing in the interoperable link format
Given an answer that cites one or more wiki pages
When the response is produced
Then every citation uses Obsidian double-bracket syntax targeting the page's
type-folder and slug (entities/concepts/sources), with no HTML links and no
Markdown `[text](url)` links, so the links resolve in Obsidian exactly as the
plugin's own answers do.

### Finding pages by alias or body content, not just title
Given a relevant page whose title does not contain the user's wording but whose
aliases or body text do
When the user asks about that wording
Then the page is still found and used in the answer.

### Using semantic search when available, degrading gracefully when not
Given the same question asked once in an environment where a hybrid/vector search
tool is available and once where it is not
When the wiki is queried in each environment
Then both produce a grounded, correctly-cited answer (semantic search may surface
additional relevant pages, but its absence never prevents a correct answer).

### Refusing to fabricate when the wiki lacks the answer
Given a configured wiki that contains no information relevant to the question
When the user asks about that topic
Then the response states the wiki does not cover it and suggests ingesting more
sources, and does not invent facts or citations.

### Reporting an empty or unconfigured wiki
Given either no wiki location has been configured, or the configured wiki has no pages
When the user asks a question
Then the response explains the situation and tells the user how to configure the
vault path (or to ingest sources), rather than attempting to answer.

### Leaving the vault unchanged
Given a configured wiki vault
When any number of questions are asked
Then no wiki file is created, modified, deleted, or reformatted as a result of querying.

### Answering follow-up questions in context
Given the user has already asked one question and received an answer
When the user asks a follow-up that depends on the previous turn
Then the follow-up is answered using the conversation context plus freshly retrieved
wiki pages, with the same grounding and citation rules.

## Constraints

- Read-only: querying never writes to the wiki vault.
- Answers are grounded only in loaded wiki content; no fabrication of facts or links.
- Answer language matches the user's question; wiki-link targets are unchanged
  regardless of answer language.
- Links and the `## References` section follow the existing plugin's conventions
  (double brackets, wiki-folder prefix, type-folder/slug targets) so output is
  interoperable.
- The wiki location comes from a config file (with an optional inline override); the
  feature does not silently guess among multiple vaults.
- Works with only Claude Code's built-in capabilities; any semantic-search tool is an
  optional accelerator, never a requirement.
- Retrieval is bounded (a capped number of pages read per query) to stay within
  context limits on large vaults.

## Out of Scope

- Ingesting sources, linting/maintenance, schema editing, index regeneration, or
  saving answers back into the wiki (all writing workflows).
- Running inside Obsidian or invoking the Obsidian plugin's in-app commands.
- Multi-vault / cross-vault federated query.
- Shipping or building the semantic-search tool itself, or providing an MCP server.
