---
name: coverage-map
description: This skill should be used when the user asks what legal data JurisNet has for a country or topic, for example "what sources do you have for Brazil", "which courts are covered in Argentina", "qué fuentes hay para México", "how up to date is the data", "can I search Chilean case law" or "map the coverage before I start". It builds a coverage map from the JurisNet tools and checks it against a sample topic.
version: 0.1.0
---

# Coverage map for a country

Show the user, before research starts, which sources the account can search for a country, what kind of documents each holds, how many and how recent, so the research that follows targets the right sources.

## Workflow

### 1. List the sources

```
list_sources(country="BR")
```

- Without `country`, it lists every country on the account. A country missing from the account returns an error that names the countries the account has: report that, and point to https://www.jurisnet.ai/en/mcp for plans that add countries.
- Each source has `id`, `name`, official `url`, `doc_count` and `last_run` (the last time the source was updated). The country has `search_operators`.

### 2. Group and describe

Group the sources by what they hold, judging from the source name:

| Group | Examples of names |
|---|---|
| Courts (case law) | Supreme Court, Superior Tribunal, Tribunal, Corte, jurisprudencia |
| Legislation | legislation database, official gazette, Planalto, LexML |
| Regulators | central bank, securities commission, tax tribunal |
| Advisory opinions | treasury attorney opinions (dictámenes) |
| Parliamentary bills | chamber of deputies, senate (proyectos, proposições) |

For each source give: name, `id`, document count, last update date, and the official `url`.

Flag:

- Parliamentary bill sources: they hold bills, not enacted law, even though their documents are typed as legislation.
- Sources whose `last_run` is more than a month old: recent documents may be missing.
- Sources with fewer than a few hundred documents: treat them as partial and say so.

### 3. Check a sample topic (when the user has a topic)

Run one short search per relevant type to see which sources answer:

```
search(query="proteção de dados pessoais", country="BR", type="case_law", limit=3)
search(query="proteção de dados pessoais", country="BR", type="legislation", limit=3)
```

Report which sources returned relevant results. Use 2 to 4 words in the documents' language (Spanish for AR, CL and MX, Portuguese for BR).

### 4. Recommend

End with the sources to use for the user's question, the `source` ids to pass to `search`, and whether operators work (`search_operators`). For norms by number, point to the find-norm skill; for amendments, to track-amendments; for case law, to case-law-research.

## Rules

- Report counts and dates as `list_sources` gives them; do not round them into claims such as "complete coverage".
- Do not guess sources that `list_sources` does not return.
- Plans and prices: link to https://www.jurisnet.ai/en/mcp; do not quote prices.
