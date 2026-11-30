---
name: case-law-research
description: This skill should be used when the user asks for court decisions on a legal topic in Argentina, Brazil, Chile or Mexico, for example "find case law on discriminatory dismissal in Buenos Aires", "jurisprudencia de la Corte sobre prepagas", "what does the STJ say about flight delay damages", "precedentes del TST sobre gestante" or "cite recent rulings on habeas data". It searches the right court with the JurisNet tools, reads the decisions and returns them with proper citations and official links.
version: 0.1.0
---

# Case law on a topic, with citations

Find court decisions on a topic, read them, and present them with a citation and the official link for each.

## Workflow

### 1. Pick the court

Call `list_sources(country=<code>)` and choose the source of the court that matters for the question. Source names say which court each one covers (for example the Argentine Supreme Court, the Buenos Aires Province Supreme Court, Brazil's STJ, STF or TST). A search limited to the right `source` is far more precise than one across the whole country.

When the user does not name a court, run one search per relevant court rather than one country-wide search.

### 2. Search

```
search(query="despido discriminatorio reinstalacion", country="AR", source="AR/SCBA", date_from="2023-01-01")
search(query="atraso voo dano moral", country="BR", source="BR/STJDadosAbertos", date_from="2023-01-01")
```

- Always pass `country`, and `source` when known.
- Use 2 to 4 specific words in the documents' language: Spanish for AR, CL and MX, Portuguese for BR. Translate the user's topic; do not search in English.
- Add `date_from` for "recent" or "current" case law.
- Add `type="case_law"` when searching a source that mixes types.
- When `match` comes back as `any_terms`, few documents had every word: drop or change one word and search again.
- Use operators (`"exact phrase"`, `or`, `-word`) only where `list_sources` shows `search_operators: true`.

### 3. Read before citing

Call `get_document(id)` on each decision to be cited. Never cite from the snippet alone.

- Long decisions are paginated: read the first page (it usually carries the header and summary) and follow `text_next_offset` only to reach the holding.
- Some records hold only a summary or a heading. Say so, and send the user to the official `url` for the full decision.

### 4. Cite

Build each citation from the document's fields and header:

- Use `citation` when it adds something to the title. Some sources give only a volume and page (for example "349:407" from the Argentine Supreme Court's official collection): write it as "Fallos 349:407".
- When `citation` just repeats the title, assemble one from the header in `text`: court, chamber, case name or number, case file number, date and, when given, the reporting judge. Example: "SCBA, L. 131.166, *Labrea Wallace c/ OCSA S.A.*, 26/5/2026"; "STJ, 3ª Turma, AREsp 3.038.979, rel. Min. Moura Ribeiro, j. 09/12/2025".
- Titles can be cut at 200 characters in search results; take the whole title from `get_document`.
- Add the official `url` for every decision.
- When `attribution` is present, show `attribution.notice` once per source used.

### 5. Answer

- Lead with the rule or trend the decisions support, then list each decision with its citation, a one-line holding in the user's language, and a short quote in the original language.
- Keep the original language in quotes; translate only the summary.
- Say which courts and dates were searched, so the user knows the scope. Absence of results is not proof that no case law exists.
- Do not state that a norm applied in a decision is in force unless a document's `version.in_force` is `true`.

## Additional resources

- **`references/examples.md`**: two worked cases (Buenos Aires Province and Brazil's STJ) with real outcomes.
