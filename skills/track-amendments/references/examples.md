# track-amendments: worked examples

Outcomes recorded on 2026-11-30. Ids can change when sources are updated; the workflow stays the same.

## Ley 20.744 (Ley de Contrato de Trabajo): relations miss a 2026 amendment

1. `search(country="AR", tipo_norma="Ley", numero_norma="20744")` → id 97274 (consolidated text).
2. `get_relations(id=97274, direction="modificada_por", tipo_norma="Ley", limit=100)` → 60 laws, not in date order. Sorted by date, the latest is Ley 27.742 (Ley Bases, 2024-06-27).
3. `search(query="modificacion ley 20.744", country="AR", source="AR/InfoLEG", date_from="2025-01-01")` → first result: Ley 27.802, "LEY DE MODERNIZACION LABORAL" (id 11041804, 2026-02-27), whose text opens with "Modificaciones a la Ley de Contrato de Trabajo Ley N° 20.744". The other results only cite the law (collective agreements, tax resolutions).

Correct answer: the latest amending law is Ley 27.802 (2026), found by the date search; the relations data stops at Ley 27.742. An answer built only on step 2 would have been wrong.

## Ley 24.240 (Defensa del Consumidor): relations complete

1. `search(country="AR", tipo_norma="Ley", numero_norma="24240")` → id 74702.
2. `get_relations(id=74702, direction="modificada_por", tipo_norma="Ley", limit=100)` → 18 laws; the latest by date is Ley 27.701 (budget law, 2022-11-16). With `tipo_norma="Decreto"`: 13 decrees, including the regulating Decreto 1798/1994. The official source lists norms that modify *or complement* the law, so not every entry is an amendment: Decreto 55/2025 dissolves a body the law created, and Decreto 731/2024 (on tips under the labour law) is linked by the source itself although its title is unrelated. Confirm with `get_document` before calling either an amendment.
3. `search(query="modificacion ley 24.240", country="AR", source="AR/InfoLEG", date_from="2022-11-16")` → no law amending 24.240 after 2022. Results include Decreto 377/2026, which amends the regulating decree (Decreto 1798/1995), not the law.
4. The consolidated text's latest note is "(Artículo sustituido por art. 119 de la Ley N° 27.701 B.O. 1/12/2022.)" on article 47 — consistent with step 2.

Correct answer: last legislative change Ley 27.701 (2022, art. 47 sanctions); the regulation was amended by Decreto 377/2026.
