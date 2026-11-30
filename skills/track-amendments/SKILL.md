---
name: track-amendments
description: This skill should be used when the user asks which norms amended an Argentine law or decree, or what a norm changed, for example "what laws amended the Ley de Contrato de Trabajo", "latest reforms to Ley 24.240", "qué leyes modificaron la Ley 20.744", "¿qué modifica la Ley 27.742?", "amendment history of the DNU 70/2023" or "is article 245 LCT still the original text". It chains the JurisNet search, relations and document tools and checks for amendments newer than the relations data.
version: 0.1.0
---

# Track a law's amendments

Build the amendment history of an Argentine national norm with the JurisNet tools, and check it for recent amendments the relations data may not list yet.

Relations data exists only for Argentine national norms. For Brazil, Chile or Mexico, tell the user that amendment links are not available, then use the find-norm skill to retrieve the norm and a dated keyword search (step 4 below) to find later norms that cite it.

## Workflow

### 1. Find the norm's id

Use the exact number filter, never a plain keyword search:

```
search(country="AR", tipo_norma="Ley", numero_norma="20744")
```

Take the `id` of the result whose `version.kind` is `consolidated` (the updated text) when there are several. For decrees, add the year as `date_from`/`date_to` (see the find-norm skill).

### 2. List the amending norms

```
get_relations(id=<id>, direction="modificada_por", tipo_norma="Ley", limit=100)
```

- `direction`: `modificada_por` lists norms that modify or complement this one (the official source's own definition: regulations, related decrees and dissolutions of bodies the law created appear too); `modifica_a` lists norms this one modifies or complements; `both` lists both.
- Always pass `tipo_norma` for well-known laws. Without it the list can run to hundreds of entries, mostly resolutions that touch the norm in passing. Run "Ley" first, then "Decreto" if the user asks about executive changes.
- Follow `next_cursor` with the same `tipo_norma` until it is null.
- The list is not in date order. Sort it by `date` before presenting it.
- Some entries amend in passing (budget laws, broad omnibus laws). Present them as recorded amendments, and say which ones the title suggests are central (titles such as "LEY 20.744 - MODIFICACION").

### 3. Check for amendments newer than the relations data (required)

The relations data is a snapshot and can miss recent amendments. Never answer "the last amendment is X" from step 2 alone. Run a dated keyword search over the same source, starting from the date of the most recent relation found:

```
search(query="modificacion ley 20.744", country="AR", source="AR/InfoLEG", date_from="<date of the last relation>")
```

- Use "modificacion" plus the law's number with its dot ("20.744"), or the law's common name.
- Results also include norms that only cite the law (collective agreements, regulations). Keep only laws and decrees whose title or snippet says they modify the norm (for example "Modificaciones a la Ley de Contrato de Trabajo Ley N° 20.744"). Confirm each with `get_document` and quote the passage.
- When the date search is inconclusive, or the user wants the history of one article, read the consolidated text: each changed article carries a note such as "(Artículo sustituido por art. 2° de la Ley N° 26.361 B.O. 7/4/2008)". A law cited in those notes and missing from step 2 is an amendment the relations data does not list yet. Reading a long law takes one call per 20,000 characters, so read only the articles needed when the text is long.
- Treat each relation as a lead, not proof: the list mirrors the official source's links, which include complementing norms and occasionally an odd link. Before calling an entry an amendment, confirm with `get_document` that its text modifies the norm; otherwise list it as "related (complements)".

### 4. Read what changed

For each amendment the user cares about, call `get_document(id)` on the amending norm and quote the articles that modify the target norm. Long texts are paginated: follow `text_next_offset` as needed.

### 5. Report

- A dated table: norm, date, short description, official `url`.
- Mark amendments found in step 3 as "found by date search; not yet in the relations data".
- State that the list reflects the source's data as of its last update (shown by `list_sources`) and that the official `url` is the place to confirm the current text.
- Validity: state that a norm is in force only when `version.in_force` is `true`. Otherwise say the source does not state it.
- When `attribution` is present, show `attribution.notice`.

## Core rules for every JurisNet call

- Call `list_sources` once per conversation; use only the countries and sources it returns.
- Always pass `country`.
- Search with 2 to 4 words in the documents' language: Spanish for AR, CL and MX, Portuguese for BR.
- Use operators (`"exact phrase"`, `or`, `-word`) only where `list_sources` shows `search_operators: true`.
- Parliamentary bills are typed as legislation too. A result from a chamber source (for example `AR/Diputados`) is a bill, never an amendment in force.

## Additional resources

- **`references/examples.md`**: two worked cases (Ley 20.744 and Ley 24.240) with the real outcomes.
