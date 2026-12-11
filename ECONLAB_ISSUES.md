# EconLab — Lista wykrytych niespójności i problemów (`ECONLAB_ISSUES`)

Poniższe zestawienie zawiera wyłącznie aktualnie wykryte błędy, niespójności i rozbieżności w repozytorium **EconLab** (stan na dzień audytu), podzielone według priorytetu naprawy.

---

## Priorytet średni

### ISS-005 — Użycie klas z Tailwind CSS v4 przy ładowaniu CDN Tailwind v3
- **Pliki / moduły**: `index.html`, `market-mechanism/index.html`, `price-elasticity-of-demand/index.html`, `relevant-market/index.html`, `short-run-costs/index.html`
- **Opis rozbieżności**: Wszystkie pliki ładują `https://cdn.tailwindcss.com` (który domyślnie serwuje Tailwind CSS v3.4.x), ale w pięciu plikach użyto klas wprowadzonych dopiero w Tailwind v4: `shadow-xs` (`index.html`, `price-elasticity-of-demand`, `relevant-market`, `market-mechanism`), `shadow-2xs` (`short-run-costs`) oraz `backdrop-blur-xs` (`price-elasticity-of-demand`). W Tailwind v3 klasy te nie generują żadnych reguł CSS.
- **Propozycja ujednolicenia**: Zastąpić `shadow-xs` i `shadow-2xs` przez `shadow-sm` (lub własną definicję w `tailwind.config`), a `backdrop-blur-xs` przez `backdrop-blur-sm`.

### ISS-006 — Niespójne ładowanie czcionek Google Fonts (`<link>` vs `@import`) oraz różne wagi
- **Pliki / moduły**:
  - `<link>` + `preconnect`: `index.html`, `direct-network-effect/index.html`, `short-run-costs/index.html`, `substitution-and-income-effects/index.html`
  - `@import url(...)` w `<style>`: `market-mechanism/index.html`, `price-elasticity-of-demand/index.html`, `relevant-market/index.html`
- **Opis rozbieżności**: Część modułów ładuje `Inter` i `Outfit` przez `<link rel="preconnect">` i `<link rel="stylesheet">`, a pozostałe przez blokujące renderowanie `@import` wewnątrz `<style>`. Dodatkowo różnią się zestawy wag: np. `Inter:wght@300;400;500;600;700` vs `400;500;600;700` vs `300..800`, a `Outfit` występuje w wariantach `500..700`, `600..700`, `600..800` i `700..800`.
- **Propozycja ujednolicenia**: Wyrównać ładowanie fontów we wszystkich plikach do `<link rel="preconnect">` + `<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Outfit:wght@600;700;800&display=swap" rel="stylesheet">` i usunąć `@import` ze znaczników `<style>`.

### ISS-007 — Różne wersje i sposoby ładowania biblioteki KaTeX
- **Pliki / moduły**:
  - KaTeX `0.16.9` synchronicznie (z `auto-render.min.js`): `direct-network-effect/index.html`
  - KaTeX `0.16.9` z `defer` i `onload="renderMath()"` (z `auto-render.min.js`): `short-run-costs/index.html`
  - KaTeX `0.16.10` synchronicznie (bez `auto-render.min.js`): `price-elasticity-of-demand/index.html`, `substitution-and-income-effects/index.html`
  - Brak KaTeX: `index.html`, `market-mechanism/index.html`, `relevant-market/index.html`
- **Opis rozbieżności**: Moduły korzystające z KaTeX używają dwóch różnych wersji (`0.16.9` vs `0.16.10`), różnie stosują atrybut `defer` i w żadnym pliku nie ustawiają `crossorigin="anonymous"` dla zasobów z `cdn.jsdelivr.net`.
- **Propozycja ujednolicenia**: Ujednolicić wersję KaTeX do `0.16.10` (lub nowszej wspólnej) we wszystkich modułach wymagających matematyki, ładować skrypty z `defer` oraz `crossorigin="anonymous"`, a tam gdzie używane jest `renderMathInElement`, dołączać `contrib/auto-render.min.js` z tej samej wersji.

### ISS-008 — Rozbieżności w `tailwind.config` (fonty, kolory `brand`, `darkMode`)
- **Pliki / moduły**: Wszystkie 7 plików HTML
- **Opis rozbieżności**:
  - `market-mechanism`, `price-elasticity-of-demand` i `relevant-market` nie definiują `fontFamily.sans` ani `fontFamily.display` w `tailwind.config` (mimo używania klas `font-display` lub ręcznego CSS dla nagłówków), ale ustawiają `darkMode: 'class'`, mimo że żaden z nich nie ma przełącznika trybu ciemnego.
  - `colors.brand` ma trzy różne definicje: `{ navy, cyan, dark }` (`index.html`), `{ navy, cyan }` (`short-run-costs`), skala indigo `{ 50, 100, 600, 700, 900 }` (`direct-network-effect`), skala `{ 50, 100, 500, 600, 700 }` (`market-mechanism`, `price-elasticity-of-demand`, `relevant-market`), albo nie istnieje wcale (`substitution-and-income-effects`).
- **Propozycja ujednolicenia**: Wprowadzić wspólny szablon `tailwind.config` definiujący `fontFamily` (`sans`, `display`) oraz spójny obiekt `colors.brand`, a także usunąć nieużywane `darkMode: 'class'` (lub zaimplementować tryb ciemny konsekwentnie).

### ISS-009 — Niespójne stylowanie suwaków `.custom-range` i brak wsparcia Firefox w części modułów
- **Pliki / moduły**: Wszystkie 6 modułów
- **Opis rozbieżności**:
  - `market-mechanism`, `price-elasticity-of-demand` i `relevant-market` używają wyłącznie właściwości `accent-color` na `.custom-range`.
  - `direct-network-effect`, `short-run-costs` i `substitution-and-income-effects` piszą własne style suwaka, ale: `direct-network-effect` i `short-run-costs` stylowanie kciuka definiują tylko dla `::-webkit-slider-thumb` (brak `::-moz-range-thumb` dla Firefoksa), różnią się rozmiarem kciuka (`16px` w `short-run-costs` vs `18px` w pozostałych dwóch), a nazwy klas wariantów kolorystycznych są różne (`.range-indigo` vs `.rose` vs `.custom-range.range-rose`).
- **Propozycja ujednolicenia**: Zastosować jeden wspólny blok CSS dla `.custom-range` obejmujący zarówno `::-webkit-slider-thumb`, jak i `::-moz-range-thumb`, ze spójnym rozmiarem `18px` i jednolitymi klasami wariantów (`.range-indigo`, `.range-blue`, `.range-emerald`, `.range-amber`, `.range-rose`).

### ISS-010 — Wielokrotna duplikacja pliku `econlab_poziomo_v2.png`
- **Pliki / moduły**: `econlab_poziomo_v2.png` w katalogu głównym oraz identyczne kopie (SHA-256 `D9A0582835A5707251C62B37EA228B144902873EF7FFB206EE2568E8B07DA198`) w każdym z 6 katalogów modułów.
- **Opis rozbieżności**: Ten sam plik PNG (72 217 B) jest powielony 7 razy w repozytorium, ponieważ każdy moduł odwołuje się do `src="econlab_poziomo_v2.png"` zamiast do wspólnego pliku w katalogu nadrzędnym (`../econlab_poziomo_v2.png`).
- **Propozycja ujednolicenia**: Zmienić w modułach ścieżkę obrazka na `../econlab_poziomo_v2.png` (z zachowaniem `onerror`) i usunąć 6 zduplikowanych kopii z podkatalogów modułów.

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
