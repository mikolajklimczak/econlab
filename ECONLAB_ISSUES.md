# EconLab — Lista wykrytych niespójności i problemów (`ECONLAB_ISSUES`)

Poniższe zestawienie zawiera wyłącznie aktualnie wykryte błędy, niespójności i rozbieżności w repozytorium **EconLab** (stan na dzień audytu), podzielone według priorytetu naprawy.

---

## Priorytet niski

### ISS-011 — Niespójny element i obsługa kliknięcia logo w nagłówku
- **Pliki / moduły**: Wszystkie 7 plików HTML
- **Opis rozbieżności**: Logo w nagłówku jest zaimplementowane na 4 różne sposoby: `<a href="#">` (`index.html`), `<a href="javascript:void(0)" onclick="switchTab('intro')">` (`direct-network-effect`), `<a href="#" onclick="switchTab('intro'); return false;">` (`market-mechanism`, `price-elasticity-of-demand`, `relevant-market`), `<button type="button" onclick="switchTab('intro')">` (`short-run-costs`) oraz `<button onclick="switchTab('intro')">` bez `type="button"` (`substitution-and-income-effects`).
- **Propozycja ujednolicenia**: Ujednolicić element logo w modułach jako `<button type="button" onclick="switchTab('intro')">` (nawigację powrotną do Hubu realizuje już osobny link `../index.html` w nagłówku).

### ISS-012 — Niespójność stopki (`<footer>`) i brak tłumaczenia stopki w `short-run-costs`
- **Pliki / moduły**: `short-run-costs/index.html` (linie 807–812) w porównaniu do pozostałych 5 modułów
- **Opis rozbieżności**: Pięć modułów ma wyśrodkowaną stopkę z `<span data-i18n="footer_text">`. W `short-run-costs/index.html` stopka ma układ dwukolumnowy, przy czym główny napis po lewej stronie (`EconLab — Interactive Economics Simulator for Students. All rights reserved.`) nie posiada atrybutu `data-i18n` i nie zmienia się po przełączeniu języka na polski.
- **Propozycja ujednolicenia**: Dodać `data-i18n="footer_text"` i wpisy w `translations` w `short-run-costs/index.html` oraz ujednolicić strukturę stopki we wszystkich modułach.

### ISS-013 — Różnice w strukturze nagłówka, ikonie ORCID i podtytule modułu
- **Pliki / moduły**: Wszystkie 6 modułów
- **Opis rozbieżności**:
  - Dwa różne warianty SVG ikony ORCID (`viewBox="0 0 24 24"` vs `viewBox="0 0 256 256"`).
  - Różne kolory hover przy nazwisku autora (`hover:text-emerald-700`, `hover:text-indigo-800`, `hover:text-indigo-600`).
  - Różny separator przed „AI implementation support: Gemini” (`•` w 5 modułach vs `|` w `short-run-costs`).
  - Różne atrybuty `data-i18n` dla tego samego pola (`subtitle` vs `app_title`, `author_lbl` vs `author_label` vs `author_prefix` vs `authorLabel`, `ai_collab` vs `ai_support` vs `aiSupport`).
- **Propozycja ujednolicenia**: Ujednolicić szablon `<header>` (wspólny SVG ikony ORCID, spójne klasy kolorów i jednolite klucze `data-i18n`) we wszystkich modułach.

### ISS-014 — Przewodniki `.md` obecne tylko w jednym module i niepodpięte w UI
- **Pliki / moduły**: `market-mechanism/instructors_guide.md`, `market-mechanism/students_guide.md`
- **Opis rozbieżności**: Tylko moduł `market-mechanism` posiada pliki przewodników dla wykładowcy i studentów. Nie są one podlinkowane z poziomu `market-mechanism/index.html` ani z głównego Hubu `index.html`, a wewnątrz zawierają twardy link `https://mikolajklimczak.github.io/econlab/market-mechanism/`.
- **Propozycja ujednolicenia**: Zdecydować, czy przewodniki `.md` są elementem standardu modułów (wówczas dodać linki względne np. `./students_guide.md` / repozytorium w UI lub w `README.md`), czy stanowią materiał pomocniczy wyłącznie dla `market-mechanism`.
