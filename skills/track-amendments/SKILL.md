---
name: track-amendments
description: This skill should be used when the user asks which norms amended an Argentine law or decree, what a norm changed, which reforms a Mexican federal law has had, or which norms amend, repeal or regulate a Brazilian federal norm, for example "what laws amended the Ley de Contrato de Trabajo", "latest reforms to Ley 24.240", "qué leyes modificaron la Ley 20.744", "¿qué modifica la Ley 27.742?", "amendment history of the DNU 70/2023", "reformas a la Ley Federal del Trabajo", "quais normas alteraram a Lei 8.078" or "is article 245 LCT still the original text". It chains the JurisNet search, relations and document tools and checks for amendments newer than the relations data.
version: 0.1.0
---

# Track a law's amendments

Build the amendment history of a norm with the JurisNet tools, and check it for recent amendments the data may not list yet.

Amendment data exists for three kinds of norm:

- **Argentine national norms**: the norms that amend each one, and the ones it amends. Follow the workflow below.
- **Mexican federal laws**: every reform, with its date, the articles it touched and the decree that published it. Follow "Mexican federal laws" below.
- **Brazilian federal norms**: the norms that amend, repeal or regulate each one, and the provisions they touch. Follow "Brazilian federal norms" below.

For any other norm (Chile, Argentine provinces, Brazilian or Mexican states), tell the user that amendment data is not available, then use the find-norm skill to retrieve the norm and a dated keyword search (as in step 3 below) to find later norms that cite it.

## Workflow (Argentine national norms)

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

## Mexican federal laws

### 1. Find the law's id

Call `list_sources(country="MX")` and take the source that holds the federal laws. Search it by the law's name:

```
search(query="ley federal del trabajo", country="MX", source=<federal laws source>, type="legislation")
```

Take the `id` of the result whose title is the law itself.

### 2. List its reforms

```
get_relations(id=<id>)
```

- `relations` is empty for these laws. The history is in `reforms`, newest first.
- Each reform has `published_on` (the date it appeared in the Diario Oficial de la Federación), `operations` (`reformado`, `adicionado`, `derogado`, `recorrido`) and `parts` (the articles it touched).
- `direction` and `tipo_norma` do not apply.
- The reforms are read from the notes in the law's consolidated text (for example "Artículo reformado DOF 15-12-2015"), so they go as far as that text does. Say so, and give the law's official `url` to confirm the current text.

### 3. Read the decree behind a reform

When a reform has `decree_id`, call `get_document(decree_id)` to read the decree as published, and quote the articles that change the law. When it has no `decree_id`, give the date and the articles touched, and say the decree is not linked.

### 4. Report

- A dated table: date, what was done (`operations`), articles touched, and the decree's official `url` when it is linked.
- For the history of one article, keep the reforms whose `parts` name it.
- The validity and attribution rules of step 5 above apply here too.

## Brazilian federal norms

### 1. Find the norm's id

Call `list_sources(country="BR")` and take the source that holds the federal norms. Search it by the norm's kind and number only, with the dot ("Lei 8.078"). Add no subject words: this source is matched by title, and titles carry only the kind, number and date.

```
search(query="Lei 8.078", country="BR", source=<federal norms source>, type="legislation")
```

Take the `id` of the result whose title is the norm itself: the same number repeats across kinds and years (a law, a decree-law and old decrees can share it), so check the kind and the date. Results from a chamber source are bills, not law. If `get_relations` answers that the document has no relations data, the result came from another source: search again in the federal norms source.

### 2. List the related norms

```
get_relations(id=<id>, direction="modificada_por", limit=100)
```

- `modificada_por` lists the later norms that declared something about this one; `modifica_a` lists the norms this one declared something about.
- Each relation has `relation_type`: `amends`, `repeals`, `regulates` or `other`. Report it as given; do not call a `regulates` or `other` entry an amendment.
- The same norm can appear more than once, with a different `relation_type` each time (for example once as `amends` and once as `repeals`). Keep every entry.
- The list comes oldest first, so a repeal is usually near the end: read every page before saying whether the norm was repealed.
- `relation_label` is the official wording (for example "Declaração de Alteração Permanente") and `parts` lists the provisions touched, when the source lists them.
- A related norm with `id` null is not in JurisNet: name it by its `title` and say its text is not available here.
- `tipo_norma` keeps one kind, for example "Lei", "Decreto" or "Medida Provisória". Send it again with each `cursor`, and follow `next_cursor` until it is null.

### 3. Read what changed, and report

- For a related norm with an `id`, call `get_document(id)` and quote the provisions that change the target norm.
- Report a dated table: norm, date, `relation_type`, provisions touched, official `url`.
- The data can miss recent norms: say so, and give the norm's official `url` to confirm the current text. The validity and attribution rules of step 5 above apply here too.

## Core rules for every JurisNet call

- Call `list_sources` once per conversation; use only the countries and sources it returns.
- Always pass `country`.
- Search with 2 to 4 words in the documents' language: Spanish for AR, CL and MX, Portuguese for BR.
- Use operators (`"exact phrase"`, `or`, `-word`) only where `list_sources` shows `search_operators: true`.
- Parliamentary bills are typed as legislation too. A result from a chamber source (for example `AR/Diputados`) is a bill, never an amendment in force.

## Additional resources

- **`references/examples.md`**: two worked cases (Ley 20.744 and Ley 24.240) with the real outcomes.
