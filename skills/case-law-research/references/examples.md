# case-law-research: worked examples

Outcomes recorded on 2026-11-30.

## Buenos Aires Province Supreme Court: discriminatory dismissal

```
search(query="despido discriminatorio reinstalacion", country="AR", source="AR/SCBA", date_from="2023-01-01", limit=5)
```

3 of 5 results clearly on topic: *López Paunero c/ Omar Barrera SRL* (2025-12-15), *Arce c/ Compañía Superglass S.A.* (2023-09-20) and *Labrea Wallace c/ OCSA S.A.* (2026-05-26). The other two are dismissal cases whose snippet does not mention discrimination: read them before citing.

`get_document(4202299)` returned a header with the data a citation needs: "Causa: L. 131166", "Fecha: 26/5/2026", "Tipo de fallo: Sentencia Definitiva", "Magistrados votantes: Torres-Soria-Kogan-Budiño-Kohan-Mancini", and the decision itself (79,480 characters, paginated). `citation` repeated the case name, so the citation was assembled from the header:

> SCBA, L. 131.166, *Labrea Wallace, Carlos Luciano c/ OCSA S.A. y otro s/ reinstalación*, 26/5/2026 — https://juba.scba.gov.ar/VerTextoCompleto.aspx?idFallo=197430

## Brazil's STJ: damages for flight delay

```
search(query="atraso voo dano moral", country="BR", source="BR/STJDadosAbertos", date_from="2023-01-01", limit=5)
```

5 of 5 results on topic, all stating the same rule: for flight delay, moral damage is not presumed and must be proven.

`get_document(4317226)` returned the whole headnote and decision (2,444 characters) plus `attribution` (CC BY, STJ open data). The title was cut, so the citation was assembled from the text:

> STJ, 3ª Turma, AREsp 3.038.979, rel. Min. Moura Ribeiro, j. 09/12/2025 — https://scon.stj.jus.br/SCON/GetInteiroTeorDoAcordao?num_registro=202503200875&dt_publicacao=17/12/2025

Attribution shown: "Superior Tribunal de Justiça — espelhos de acórdãos. Creative Commons Atribuição (CC BY) — Dados abertos do STJ".

## Argentine Supreme Court: personal data

```
search(query="proteccion datos personales", country="AR", type="case_law", limit=1)
```

Result from `AR/CSJN-Fallos`: *Torres Abad, Carmen c/ EN-JGM s/ habeas data*, 2026-04-30, `citation: "349:407"` → cite as "Fallos 349:407".
