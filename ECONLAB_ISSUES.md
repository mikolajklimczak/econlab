# EconLab — Lista wykrytych niespójności i problemów (`ECONLAB_ISSUES`)

Poniższe zestawienie służy do rejestrowania wykrytych błędów, niespójności i rozbieżności w repozytorium **EconLab**, podzielonych według priorytetu naprawy.

---

## Status bieżący

Wprowadzenie w `ECONLAB_MANIFEST.md` (stan na `2026-12-12`) kanonicznej kolejności zakładek oraz rozróżnienia między `Laboratory` a `Tasks` otworzyło poniższe zadania migracyjne dla starszych modułów. Wcześniejsze zgłoszenia `ISS-001`–`ISS-014` pozostają zamknięte.

---

### Priorytet średni

- **`ISS-015` — Migracja kolejności zakładek w starszych modułach do sekwencji kanonicznej**
  - **Dotyczy:** `market-mechanism/index.html`, `price-elasticity-of-demand/index.html`, `relevant-market/index.html`, `substitution-and-income-effects/index.html`.
  - **Opis:** Zakładki teoretyczne i rozwinięcia (`Shift vs movement`, `Slope vs elasticity`, `Concepts`, `Formulas & logic`) występują obecnie po `Laboratory` (lub po `Tasks`), zamiast przed `Laboratory` zgodnie z sekcją 2.6 `ECONLAB_MANIFEST.md`.
- **`ISS-016` — Weryfikacja rozróżnienia `Laboratory` vs `Tasks` w starszych modułach**
  - **Dotyczy:** `relevant-market/index.html` (oraz przegląd spójności przełącznika wielozadaniowego w `Tasks` pozostałych modułów).
  - **Opis:** Moduł zawierający wyłącznie kierowane zadania z weryfikacją powinien używać zakładki `Tasks / Zadania` zamiast `Laboratory / Laboratorium`, a moduły z wieloma zadaniami w `Tasks` powinny stosować ujednoliconą kartę nagłówkową z przełącznikiem segmentowym z `monopoly-and-market-power/index.html`.

---

*Nowe pozycje z kolejnych audytów lub wdrożeń modułów należy dopisywać poniżej w sekcjach `Priorytet wysoki` / `Priorytet średni` / `Priorytet niski`.*
