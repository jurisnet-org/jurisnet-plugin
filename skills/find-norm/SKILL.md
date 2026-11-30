---
name: find-norm
description: This skill should be used when the user asks for a specific law, decree or regulation by its number or common name in Argentina, Brazil, Chile or Mexico, for example "find Ley 24.240", "show me the DNU 70/2023", "what does Lei 13.709 say", "texto de la Ley de Contrato de Trabajo", "busca el Decreto 27/2021" or "get the LGPD". It locates the norm itself through the JurisNet tools instead of documents that merely mention it.
version: 0.1.0
---

# Find a norm by its number

Locate one specific norm (law, decree, resolution) in JurisNet and return its text, citation and official link.

## Why a plain search fails

The JurisNet `search` tool matches a norm number as an ordinary keyword. `search(query="Ley 24.240", country="AR")` ranks bills, court decisions and later norms that cite the number above the law itself. Never search with the number alone and no filters. Use one of the routes below.

## Route by country

### Argentina (national norms): exact number filter

The exact number filter covers Argentine national norms only. For provincial norms, use the keyword route below.

Call `search` with `country="AR"`, `tipo_norma` and `numero_norma`, and no `query`:

```
search(country="AR", tipo_norma="Ley", numero_norma="24240")
```

- `tipo_norma` takes the kind of norm as Argentina names it, for example "Ley", "Decreto", "Resolución" or "Disposición" (any letter case).
- `numero_norma` takes the bare number. "24.240" and "24240" are read the same.
- Pass the number only, never "70/2023". For decrees and resolutions, whose numbers restart every year, add the year as a date range: `tipo_norma="Decreto", numero_norma="70", date_from="2023-01-01", date_to="2023-12-31"`.
- The result has `match: "exact_number"`. Zero results with this filter means the number, kind or year is wrong. Check them before concluding the norm is missing.
- Add `versions="all"` to get the original text next to the consolidated (updated) one, when the user asks how the law read when it was enacted.

### Brazil, Chile and Mexico: source and type

Call `search` with the norm's name and number as keywords, plus `type="legislation"` and, when known, the legislation `source` from `list_sources`:

```
search(query="Lei 14.133", country="BR", source="BR/LEXML")
search(query="Lei 13.709", country="BR", type="legislation")
```

- Write the number the way the country writes it ("Lei 13.709", "Ley 19.628", "Ley Federal del Trabajo").
- Parliamentary bills are also typed as legislation. A result titled "PL 1234/2026", "Proyecto de ley" or from a chamber source (for example `BR/CamaraDeputados`, `BR/SenadoFederal`, `AR/Diputados`) is a bill, not an enacted norm. Never present a bill as law. Prefer the official gazette or legislation-database source when `list_sources` shows one.
- Some legislation records hold metadata only (`text` empty). Then cite the record and send the user to `url` for the text.

## After finding it

1. Call `get_document(id)` for the text. Long texts are paginated: follow `text_next_offset` only as far as the user needs (for one article, search the text page by page instead of loading everything).
2. Report the norm with its `citation` (or title), date, issuer and official `url`.
3. Validity: state that a norm is in force only when `version.in_force` is `true`. When `version` is missing or `in_force` is `null`, say the source does not state it and point to the official `url`. When `is_current` is `true`, the text is the consolidated text the source holds; it can still miss very recent amendments.
4. When `attribution` is present, show `attribution.notice` with the text.

## Core rules for every JurisNet call

- Call `list_sources` once per conversation to learn which countries and sources the account has. Use only those codes.
- Always pass `country`.
- Search with 2 to 4 words in the documents' language: Spanish for AR, CL and MX, Portuguese for BR.
- Use operators (`"exact phrase"`, `or`, `-word`) only where `list_sources` shows `search_operators: true` for that country.
- A wrong filter value returns an error that lists the valid values. Read it and retry with a valid one.

## Additional resources

- **`references/examples.md`**: worked calls and real outcomes for Argentina and Brazil.
