# find-norm: worked examples

Outcomes recorded on 2026-11-30. Ids can change when sources are updated; the routes stay the same.

## Argentina: Ley 27.555 (teletrabajo)

```
search(country="AR", tipo_norma="Ley", numero_norma="27555")
```

One result, `match: "exact_number"`: id 409645, "Ley 27555 - MODALIDAD DE TELETRABAJO", 2020-07-30, `version.kind: consolidated`, `is_current: true`, `in_force: null`.

Answer: cite the law with its official link and say the source does not state whether it is in force.

For comparison, `search(query="Ley 27.555", country="AR")` without filters put the law first but filled the rest of the page with its regulating decree and three bills to amend or repeal it.

## Argentina: DNU 70/2023

```
search(country="AR", tipo_norma="Decreto", numero_norma="70", date_from="2023-12-01", date_to="2023-12-31")
```

One result: id 463989, "Decreto 70 - BASES PARA LA RECONSTRUCCION DE LA ECONOMIA ARGENTINA", 2023-12-20. Passing `numero_norma="70/2023"` returns no results: pass the number and use dates for the year.

## Argentina: original and current text

```
search(country="AR", tipo_norma="Ley", numero_norma="24240", versions="all")
```

Two results: the consolidated text (id 74702, `is_current: true`) and the original text (id 12185167, `kind: original`).

## Brazil: Lei 13.709 (LGPD)

```
search(query="Lei 13.709", country="BR", type="legislation")
```

First result: id 2869959, "Lei nº 13.709, de 14 de Agosto de 2018" from `BR/LEXML`, with the official link. Results 2 to 5 were bills ("PL 3936/2026" and others from `BR/CamaraDeputados`) that amend the law: they are not law. `get_document(2869959)` returned a record with empty `text`: cite it and send the user to `url`.

For article text, a topic search with `type="legislation"` returned the law's articles from `BR/Planalto` (for example "Lei nº 13.709/2018 — Art. 58-B").

## Brazil: Lei 14.133 (public procurement)

```
search(query="Lei 14.133", country="BR", source="BR/LEXML")
```

First result: id 2877402, "Lei nº 14.133, de 1º de Abril de 2021". The next results were unrelated old laws (`match: any_terms`), so stop at the first exact title match.
