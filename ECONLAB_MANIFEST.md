# EconLab – Manifest architektury i konwencji projektu

Dokument definiuje obowiązujące oraz zalecane zasady budowy, stylizacji, integracji i utrzymania modułów w repozytorium **EconLab** (hostowanym jako statyczna strona na GitHub Pages). Stanowi punkt odniesienia przy tworzeniu każdego nowego modułu.

---

## 1. Spis istniejących plików i modułów

### 1.1. Poziom główny repozytorium (`/`)

| Nazwa | Ścieżka | Rola |
| --- | --- | --- |
| Hub główny | `index.html` | Strona startowa (katalog symulacji `appsData`, filtrowanie po przedmiocie, wyszukiwarka, sortowanie, przełącznik widoku siatka/lista, i18n EN/PL). |
| Logo projektu | `econlab_poziomo_v2.png` | Poziome logo EconLab (16 624 B), wykorzystywane w nagłówku Hubu. |
| Dokumentacja repozytorium | `README.md` | Dwujęzyczny (EN/PL) opis projektu, architektury i autorstwa. |
| Licencja | `LICENSE` | Tekst licencji repozytorium. |

### 1.2. Moduły symulacyjne (`/<module-id>/`)

| Nazwa modułu | Ścieżka katalogu | Główne pliki | Rola / tematyka |
| --- | --- | --- | --- |
| **Market Mechanism Analysis** | `market-mechanism/` | `index.html`, `instructors_guide.md`, `students_guide.md` | Równowaga rynkowa, przesunięcia krzywych vs ruch wzdłuż krzywej, szoki cenowe, dobrobyt i strata społeczna (DWL). Zawiera przewodniki dla prowadzącego i studenta. |
| **Price Elasticity of Demand** | `price-elasticity-of-demand/` | `index.html` | Cenowa elastyczność popytu (`|Ep|`), formuła punktowa i łukowa, relacja elastyczności z utargiem całkowitym (TR), nachylenie vs elastyczność. |
| **Income elasticity of demand** *(Elastyczność dochodowa popytu)* | `income-elasticity-of-demand/` | `index.html` | Elastyczność dochodowa popytu (`EI`), formuła punktowa i łukowa, krzywa Engla, klasyfikacja dóbr (normalne, podstawowe, luksusowe, podrzędne), udział w budżecie, agregacja Engla i równanie Słuckiego. Układ 6 zakładek (`Introduction`, `Deeper mechanisms`, `In practice`, `Laboratory`, `Tasks`, `Quiz`). Status: gotowy (zintegrowany z Hubem; specyfikacja w `INCOME_ELASTICITY_MANIFEST.md`). |
| **Government intervention in markets** *(Wpływ państwa na rynek)* | `government-intervention/` | `index.html` | Ceny maksymalne i minimalne, niedobór i nadwyżka, obciążenie podatkiem, subsydia jednostkowe, klin regulacyjny oraz zbędna strata społeczna (`DWL`). Układ 6 zakładek (`Introduction`, `Welfare & incidence`, `Instruments & limits`, `Laboratory`, `Tasks`, `Quiz`) z dwoma trybami laboratorium (`Price controls`, `Taxes and subsidies`), 3 zadaniami i quizem 16 pytań. |
| **Substitution & Income Effects** | `substitution-and-income-effects/` | `index.html` | Dekompozycja efektu substytucyjnego i dochodowego metodą Hicksa (dobra zwykłe, podrzędne, paradoks Giffena). |
| **Short-Run Costs & Production** | `short-run-costs/` | `index.html` | Krótkookresowa funkcja produkcji i krzywe kosztów (`TC`, `VC`, `FC`, `MC`, `ATC`, `AVC`), próg zamknięcia i próg rentowności. |
| **Relevant Market Identification** | `relevant-market/` | `index.html` | Wyznaczanie rynku właściwego w polityce konkurencji, test SSNIP, porównanie straty krytycznej (CL) i rzeczywistej (AL), mapa odpływu popytu. |
| **Direct Network Effects** | `direct-network-effect/` | `index.html` | Bezpośrednie efekty sieciowe, model Rohlfsa, punkty masy krytycznej (`z1`, `z2`), wartość autonomiczna (`u0`) i dynamiczne ceny penetracyjne. |
| **Monopoly and Market Power** | `monopoly-and-market-power/` | `index.html` | Równowaga monopolu (`MR = MC`), indeks Lernera i elastyczność cenowa popytu, zbędna strata społeczna (`DWL`), cena maksymalna (`Pmax`) oraz podatek jednostkowy. |

---

## 2. Obowiązujące i zalecane konwencje

### 2.1. Struktura katalogów i nazewnictwo

1. **Jednoplikowe moduły (zero-build)**: Każdy moduł to autonomiczna aplikacja w pliku `/<module-id>/index.html` (HTML + CSS + JS bez bundlerów i bez backendu).
2. **Nazwy katalogów (`<module-id>`)**: Małe litery w konwencji `kebab-case` (np. `short-run-costs`, `substitution-and-income-effects`).
3. **Zgodność z Hubem**: Pole `folder` (oraz `id`) w tablicy `appsData` w głównym `index.html` musi być w 100% identyczne z nazwą katalogu modułu.
4. **Materiały towarzyszące (opcjonalnie)**: Przewodniki `.md` (np. `instructors_guide.md`, `students_guide.md` w module `market-mechanism/`) są materiałem pomocniczym — **nie są wymagane** w standardzie każdego nowego modułu. Jeśli występują, powinny znajdować się bezpośrednio w `/<module-id>/`, używać wyłącznie ścieżek względnych (np. `[./index.html](./index.html)`) zamiast twardych adresów GitHub Pages i mogą być podlinkowane w `README.md`.

### 2.2. Ścieżki względne i nawigacja (GitHub Pages)

1. **Brak twardych ścieżek od rootu domeny (`/`)**: Ponieważ serwis jest publikowany pod podścieżką na GitHub Pages (np. `/econlab/`), wszystkie linki wewnętrzne muszą używać ścieżek względnych (`./` lub `../`), nigdy zaczynających się od `/`.
2. **Linkowanie z Hubu do modułów**: Hub (`index.html`) linkuje do modułu wyłącznie przez `./<module-id>/index.html`.
3. **Nawigacja powrotna z modułu do Hubu**: Każdy moduł musi posiadać w górnej linii dwupoziomowego nagłówka (`#header-tier-1`, po prawej stronie logo, przed ukośnikiem `/` i tytułem modułu) wyraźny link powrotny do Hubu pod ścieżką względną `../index.html`, tłumaczony dwujęzycznie przez atrybut `data-i18n="back_to_hub"`:
   - `translations.en.back_to_hub`: `"← Back to Hub"`
   - `translations.pl.back_to_hub`: `"← Powrót do Hubu"`
   - Wzorcowy element:
     ```html
     <a href="../index.html" data-i18n="back_to_hub" class="inline-flex items-center gap-1 text-xs sm:text-[13px] font-medium text-slate-500 hover:text-brand-700 transition-colors whitespace-nowrap">← Back to Hub</a>
     ```
   - Link powrotny działa niezależnie od kliknięcia logo modułu, które przełącza lokalną zakładkę na `intro` (`switchTab('intro')`).
4. **Zasoby graficzne (logo)**:
   - W repozytorium utrzymywany jest jeden wspólny plik `econlab_poziomo_v2.png` w katalogu głównym (`/`).
   - Każdy moduł odwołuje się do logo przez ścieżkę względną `../econlab_poziomo_v2.png` (z zachowaniem atrybutu `onerror` jako fallback na placeholder).
   - Nie należy tworzyć lokalnych kopii `econlab_poziomo_v2.png` w podkatalogach modułów.

### 2.3. Style CSS, Tailwind i komponenty UI

1. **Wersja Tailwind CSS**: Przy korzystaniu z `https://cdn.tailwindcss.com` (Tailwind v3.x) wolno używać wyłącznie klas dostępnych w Tailwind v3 (np. `shadow-sm`, `backdrop-blur-sm`). Należy unikać klas z Tailwind v4 (`shadow-xs`, `shadow-2xs`, `backdrop-blur-xs`), które w CDN v3 nie działają.
2. **Jednolita konfiguracja `tailwind.config` i paleta kolorystyczna (`#00a8b5` / `#0e2b46`)**: Każdy plik definiuje spójne fonty oraz skalę `colors.brand` opartą na morsko-cyjanowym kolorze logo EconLab (`#00a8b5`) zestawionym z ciemnym granatem (`#0e2b46`):
   ```js
   tailwind.config = {
     theme: {
       extend: {
         fontFamily: {
           sans: ['Inter', 'sans-serif'],
           display: ['Outfit', 'sans-serif']
         },
         colors: {
           brand: {
             50: '#ecfeff',
             100: '#cffafe',
             200: '#a5f3fc',
             300: '#67e8f9',
             400: '#22d3ee',
             500: '#06b6d4',
             600: '#00a8b5',
             700: '#0e7490',
             800: '#155e75',
             900: '#0e2b46',
             950: '#081c2e',
             navy: '#0e2b46',
             cyan: '#00a8b5'
           }
         }
       }
     }
   };
   ```
   *(Uwaga: `darkMode: 'class'` dodawać tylko wtedy, gdy moduł faktycznie implementuje przełącznik trybu ciemnego).*
   - **Zasady kontrastu i czytelności wykresów**:
     - Jasne odcienie (`brand-50`, `brand-100`, `brand-200`) stosować na tła badge'y, aktywnych zakładek, delikatnych wyróżnień oraz wypełnień pomocniczych.
     - Kolor bazowy (`brand-600` / `#00a8b5`) stosować na główne akcenty wizualne, suwaki i wiodące serie wykresów, a odcienie ciemne (`brand-700` `#0e7490`, `brand-800` `#155e75`, `brand-900` `#0e2b46`) na tekst, obramowania, główne przyciski i banery Hero dla zachowania wysokiego kontrastu.
     - Na wykresach wieloseriowych (SVG) dobierać odróżnialne kolory dla sąsiednich krzywych i stanów (np. `#00a8b5` / `#0e2b46` zestawione z `#2563eb`, `#16a34a`, `#d97706`, `#e11d48`, `#64748b`), aby żadne serie nie zlewały się ze sobą.
3. **Typografia i układ**:
   - `<body>`: `bg-slate-50 text-slate-800 min-h-screen flex flex-col antialiased selection:bg-brand-600 selection:text-white`.
   - Nagłówki sekcji i hero: `font-display` (`Outfit`), tekst podstawowy: `Inter`, baner Hero w gradiencie `from-brand-900 via-brand-800 to-brand-600`.
   - Kontener główny: `max-w-7xl mx-auto px-4 sm:px-6 lg:px-8`.
4. **Suwaki (`.custom-range`)**:
   - Stosować jednolity arkusz stylów obejmujący `::-webkit-slider-thumb` (Chromium/Safari) oraz `::-moz-range-thumb` i `::-moz-range-track` (Firefox), o stałym rozmiarze uchwytu (`18px × 18px`, `box-sizing: border-box`), białym obramowaniu `2px`, cieniu, `cursor: pointer` i domyślnym kolorze `#00a8b5` (bez używania samego `accent-color`).
   - Warianty kolorystyczne nazywać spójnie przez modyfikatory klas łączone z klasą bazową `.custom-range`: `.range-brand` (`#00a8b5`, domyślny), `.range-navy` (`#0e2b46`), `.range-blue`, `.range-emerald`, `.range-amber`, `.range-rose` (a w uzasadnionych przypadkach modułowych także `.range-cyan`, `.range-purple`, `.range-slate`, `.range-transparent`).
5. **Dwupoziomowy nagłówek (`<header id="site-header">`) i stopka (`<footer>`) — wspólny standard Hubu i modułów**:
   - **Architektura dwupoziomowa (`Refined Two-Tier Header`)**:
     - `<header id="site-header" class="bg-white border-b border-slate-200 shadow-sm sticky z-40" style="top: 0px; transition: top 0.28s cubic-bezier(0.4, 0, 0.2, 1), box-shadow 0.25s ease;">` zawiera dwie linie: `#header-tier-1` (górną) oraz `#header-tier-2` (dolną).
     - **Górna linia (`#header-tier-1`, `border-b border-slate-100`)**:
       - Po lewej: przycisk logo `<button type="button" ...>` (`h-7 sm:h-8`, w modułach `switchTab('intro')` z `../econlab_poziomo_v2.png`, w Hubie `window.scrollTo({ top: 0, behavior: 'smooth' })` z `econlab_poziomo_v2.png`), pionowy separator `h-5 w-px bg-slate-200`, w modułach link powrotny `<a href="../index.html" data-i18n="back_to_hub">` (`hover:text-brand-700`) i ukośnik `/`, oraz tytuł kontekstu/modułu z `data-i18n="subtitle"` (`font-bold text-slate-800`).
       - Po prawej: zaokrąglony pill (`rounded-full bg-slate-50 border border-slate-200 px-3 py-1`) zawierający `data-i18n="author_label"` (`"Author:"` / `"Autor:"`), link do ORCID autora (`https://orcid.org/0000-0003-4761-3421`, `target="_blank" rel="noopener noreferrer"`, `hover:text-brand-700`, SVG `viewBox="0 0 256 256"` w kolorze `text-lime-500`), separator `•` oraz `data-i18n="ai_support"` (`"AI support: Gemini"` / `"Wsparcie AI: Gemini"`, `text-brand-700`).
     - **Dolna linia (`#header-tier-2`, przyklejona przy przewijaniu)**:
       - Po lewej: czysty pasek zakładek `<nav>` bezpośrednio na białym tle (bez szarego kontenera `bg-slate-100`, bez przycisku `+` i bez pionowych kresek za ostatnią zakładką). Aktywna zakładka ma klasy `px-3 py-1.5 rounded-lg bg-brand-50 text-brand-800 font-semibold transition whitespace-nowrap`, a nieaktywne `px-3 py-1.5 rounded-lg text-slate-600 hover:text-slate-900 hover:bg-slate-100/80 font-medium transition whitespace-nowrap` (identyczne klasy muszą być ustawiane w `switchTab()`). W Hubie w tym miejscu znajduje się pasek zakładek kategorii przedmiotowych zsynchronizowany z `#categoryFilter`.
       - Po prawej: przycisk zmiany języka `<button type="button" id="lang-btn" onclick="toggleLanguage()">` w formie pilla z obramowaniem (`border-slate-200 hover:border-brand-300 hover:bg-brand-50 hover:text-brand-700 rounded-lg`), ikoną tłumaczenia SVG oraz etykietą `PL/EN`, zapisujący wybór do `'econlab:lang'` w `localStorage`.
   - **Zachowanie przy przewijaniu (scroll)**:
     - Nagłówek pozostaje w normalnym przepływie dokumentu (`position: sticky`), dzięki czemu nie nakłada się na `<main>` i nie powoduje skakania treści (`CLS = 0`).
     - Po przewinięciu w dół (`window.scrollY > 12`) skrypt `initTwoTierHeader` ustawia `header.style.top = -tier1.offsetHeight + 'px'` (aktualizowane dynamicznie przez `ResizeObserver` na `#header-tier-1`), płynnie wygasza `#header-tier-1` (`opacity` / `visibility`) i przełącza cień na `shadow-md`, dzięki czemu górna linia chowa się płynnie nad krawędzią ekranu, a dolna linia (`#header-tier-2`) pozostaje przyklejona na `top: 0` zarówno na desktopie, jak i na urządzeniach mobilnych.
   - **Stopka (`<footer>`)**: Wspólny dla Hubu i modułów wyśrodkowany układ (`bg-white border-t border-slate-200 py-4 mt-8`, wewnątrz `max-w-7xl mx-auto px-4 text-center text-xs text-slate-400`) z elementem `<span data-i18n="footer_text">` i pełnymi tłumaczeniami EN (`"EconLab – Interactive Economics Simulator for Students. All rights reserved."`) oraz PL (`"EconLab – Interaktywny symulator ekonomiczny dla studentów. Wszelkie prawa zastrzeżone."`).

### 2.4. Zewnętrzne biblioteki i kolejność ładowania

Wszystkie zależności zewnętrzne muszą być ładowane w `<head>` w spójnej kolejności i w jednolity sposób:

1. **Tailwind CSS**:
   ```html
   <script src="https://cdn.tailwindcss.com"></script>
   ```
   Zaraz po nim blok `<script>tailwind.config = { ... };</script>`.
2. **Google Fonts (`Inter` i `Outfit`)** — wyłącznie przez `<link>` z `preconnect` (bez `@import url(...)` wewnątrz `<style>`):
   ```html
   <link rel="preconnect" href="https://fonts.googleapis.com">
   <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
   <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Outfit:wght@600;700;800&display=swap" rel="stylesheet">
   ```
3. **KaTeX (opcjonalnie, jeśli moduł renderuje wzory matematyczne)** — jedna przypięta wersja (zalecane `0.16.10`) z `crossorigin="anonymous"`:
   ```html
   <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/katex@0.16.10/dist/katex.min.css" crossorigin="anonymous">
   <script defer src="https://cdn.jsdelivr.net/npm/katex@0.16.10/dist/katex.min.js" crossorigin="anonymous"></script>
   ```
   Jeśli moduł używa auto-renderowania wzorów w HTML, dołączać z tej samej wersji:
   ```html
   <script defer src="https://cdn.jsdelivr.net/npm/katex@0.16.10/dist/contrib/auto-render.min.js" crossorigin="anonymous" onload="renderMath()"></script>
   ```
4. **Analityka odwiedzin (GoatCounter)** — w głównym `index.html` (Hub) oraz w każdym pliku `/<module-id>/index.html` (w tym we wszystkich nowo tworzonych modułach) należy przed znacznikiem `</body>` dołączyć skrypt śledzący GoatCounter:
   ```html
   <script data-goatcounter="https://mikolajklimczak.goatcounter.com/count"
           async src="//gc.zgo.at/count.js"></script>
   ```

### 2.5. Zapis stanu w przeglądarce (`localStorage`)

Aby zapewnić ciągłość pracy między Hubem a modułami oraz po odświeżeniu strony, obowiązuje jednolita przestrzeń nazw z prefiksem `econlab:`:

| Klucz | Zakres | Typ / wartości | Przeznaczenie |
| --- | --- | --- | --- |
| `econlab:lang` | Globalny (Hub + wszystkie moduły) | `'en' \| 'pl'` | Zapamiętanie wybranego języka interfejsu. Odczytywany synchronicznie przed pierwszym renderem UI (z walidacją `'en' \| 'pl'`, domyślnie `'en'`) oraz zsynchronizowany z `document.documentElement.lang`. |
| `econlab:hub:view` | Hub (`index.html`) | `'grid' \| 'list'` | Zapamiętanie wybranego układu kart w Hubie. |
| `econlab:module:<module-id>:tab` | Konkretny moduł | np. `'intro' \| 'lab' \| 'tasks' \| 'quiz'` | Opcjonalne zapamiętanie ostatnio otwartej zakładki. |
| `econlab:module:<module-id>:state` | Konkretny moduł | JSON `{ v: 1, ... }` | Opcjonalny zapis parametrów symulacji lub postępu zadań/quizu (z polem wersji schematu `v`). |

**Zasady implementacji storage**:
- Każdy odczyt i zapis do `localStorage` musi być owinięty w blok `try { ... } catch (e) {}` (ochrona przed trybem prywatnym / zablokowanym storage lub uszkodzonym JSON-em).
- Nie używać `sessionStorage` ani `document.cookie` do przechowywania preferencji UI.
- **Obowiązkowy wzorzec obsługi języka (`'econlab:lang'`)**:
  ```js
  // 1. Na początku skryptu — przed pierwszym renderem UI:
  let currentLang = 'en';
  try {
    const savedLang = localStorage.getItem('econlab:lang');
    if (savedLang === 'en' || savedLang === 'pl') {
      currentLang = savedLang;
    }
  } catch (e) {}
  document.documentElement.lang = currentLang;

  // 2. W funkcji toggleLanguage():
  currentLang = currentLang === 'en' ? 'pl' : 'en';
  document.documentElement.lang = currentLang;
  try {
    localStorage.setItem('econlab:lang', currentLang);
  } catch (e) {}
  ```
- Podczas inicjalizacji widoku (`DOMContentLoaded` / `window.onload`) moduł musi zaaplikować tłumaczenia statycznych elementów DOM (`[data-i18n]`, `[data-i18n-ph]`, `[data-i18n-title]`, `[data-i18n-aria]`, `[data-i18n-katex]`) zgodnie z odczytanym `currentLang` przed lub w trakcie pierwszego renderu.

### 2.6. Konwencje i18n i struktury zakładek

1. **Inicjalizacja języka**: Domyślnie `'en'`, nadpisywane wartością `'en' | 'pl'` odczytaną z `localStorage.getItem('econlab:lang')` w bloku `try/catch` przed pierwszym renderem, z obowiązkową synchronizacją `document.documentElement.lang = currentLang` oraz aplikacją tłumaczeń DOM przy starcie strony.
2. **Atrybuty tłumaczeń i znacznik `<title>`**:
   - Tekst: `data-i18n="klucz"`
   - Placeholder: `data-i18n-ph="klucz"`
   - Podpowiedzi i dostępność: `data-i18n-title="klucz"` (aktualizuje atrybut `title`) oraz `data-i18n-aria="klucz"` (aktualizuje atrybut `aria-label`), obowiązkowe m.in. w przyciskach ikonowych, przyciskach restartu oraz elementach `<svg>` z `role="img"`.
   - Każdy klucz użyty w HTML musi istnieć zarówno w `translations.en`, jak i `translations.pl` oraz nie może powielać się dla różnych tekstów.
   - **Standard `<title>`**: W Hubie i wszystkich modułach stosować jednolity dwujęzyczny format z półpauzą (`–`) ze spacjami i pisownią Sentence case: `EconLab – <Tytuł EN w Sentence case> | <Tytuł PL w Sentence case>`.
3. **Kanoniczna kolejność zakładek**:
   - Obowiązkowa sekwencja we wszystkich modułach: `Introduction (Wprowadzenie)` -> zakładki teoretyczne, rozwinięcia i zagadnienia zaawansowane (np. `Concepts`, `Slope vs elasticity`, `Shift vs movement`, `Formulas & logic`) -> `Laboratory (Laboratorium)` -> `Tasks (Zadania)` -> `Quiz (Quiz)`.
   - Moduł może pominąć `Laboratory` albo `Tasks`, jeśli jego charakter dydaktyczny obejmuje tylko jeden z tych trybów, ale pozostałe zakładki zachowują podaną kolejność (obsługa przez `switchTab(tabId)`).
4. **Rozróżnienie między `Laboratory` a `Tasks`**:
   - `Laboratory (Laboratorium)`: otwarty symulator parametryczny do swobodnej eksploracji modelu (suwaki, scenariusze bazowe, wykres na żywo, wyprowadzenia algebraiczne).
   - `Tasks (Zadania)`: zestaw kierowanych ćwiczeń i wyzwań interaktywnych z weryfikacją odpowiedzi studenta. Jeśli moduł ma tylko kierowane zadania (jak `relevant-market`), zakładka nosi nazwę `Tasks / Zadania`, a nie `Laboratory / Laboratorium`.
5. **Wzorzec UI dla wielu zadań (referencja: `monopoly-and-market-power/index.html`)**:
   - U góry zakładki `Tasks` znajduje się osobna biała zaokrąglona karta nagłówkowa (`bg-white rounded-2xl p-4 sm:p-5 border border-slate-200 shadow-sm flex flex-col md:flex-row items-start md:items-center justify-between gap-3`) z tytułem sekcji (np. `Guided practice tasks` / `Zadania praktyczne`) i krótkim jednozdaniowym opisem po lewej oraz zintegrowanym przełącznikiem segmentowym po prawej (`bg-slate-100 p-1 rounded-xl flex flex-wrap gap-1 text-xs font-semibold shrink-0`).
   - Przyciski przełącznika (`1. ...`, `2. ...`, `3. ...`) wyróżniają aktywne zadanie białym tłem i kolorem brandowym (`bg-white shadow-sm text-brand-800 font-bold`), a nieaktywne neutralnym tekstem (`text-slate-600 hover:text-slate-900`). Na węższych ekranach układ `flex-col md:flex-row` przenosi przełącznik czysto pod opis i pozwala na zawijanie (`flex-wrap`) bez rozbijania układu.
   - Poniżej karty nawigacyjnej wyświetla się właściwa karta aktywnego zadania (`#task-panel-t1`, `#task-panel-t2`, itd.).

### 2.7. Nagłówki kart wykresów i legendy

1. **Układ i proporcje nagłówka karty wykresu**:
   - Nagłówek karty wykresu powinien zachowywać czytelną hierarchię: etykieta kontekstu lub trybu u góry, zwięzły tytuł główny oraz krótki podtytuł opisowy poniżej.
   - Układ powinien zapobiegać tworzeniu pustych białych przestrzeni i nadmiernemu rozciąganiu wysokości nagłówka — zalecane jest umieszczanie legendy w zwartym, poziomym pasku (`flex flex-wrap items-center gap-2`) bezpośrednio pod częścią tytułową (nad linią oddzielającą wykres) albo w proporcjonalnym kontenerze nierozciągającym nagłówka.
   - W układach dwukolumnowych (panel sterowania + panel wykresu) górna krawędź karty wykresu powinna zaczynać się na równej wysokości z sąsiednią kolumną (jeśli nad wykresem znajduje się warunkowo ukrywany baner, należy stosować `flex flex-col gap-*` zamiast `space-y-*`, aby ukryty element nie generował pustego marginesu).
2. **Łamanie wierszy i spacje**:
   - Krótkie oznaczenia symboliczne, relacje i wyrażenia z operatorami (np. przedziały, kierunki zmian czy nazwy funkcji) należy chronić przed rozbijaniem na pojedyncze znaki w nowej linii (np. klasą `whitespace-nowrap`).
   - W elementach z `inline-flex` należy unikać rozdzielania tekstu na osobne węzły z wewnętrznym `<span>`, aby układ Flexbox nie sklejał spacji przed oznaczeniem.
3. **Zgodność legendy z wykresem**:
   - Każdy element legendy musi wiernie odzwierciedlać odpowiadający mu element na wykresie SVG — ten sam kolor, styl linii (ciągła lub przerywana), styl punktu (wypełniony okrąg, okrąg z obwódką itp.) oraz wypełnienie i obramowanie zacieniowanych pól lub obszarów.
   - Gdy stany lub kierunki efektów na wykresie zmieniają się dynamicznie, znaczniki legendy powinny aktualizować swoje kolory spójnie z wykresem.
4. **Język i zwięzłość etykiet legendy**:
   - Etykiety w legendzie powinny mieć formę krótkich, zrozumiałych opisów w obu językach (EN i PL) z pełną obsługą `econlab:lang` i `data-i18n`, bez obciążania ich złożonymi wzorami matematycznymi czy zbędnymi skrótami symbolicznymi.
   - W tekstach opisowych należy stosować pisownię Sentence case (poza wyraźnymi odznakami kontekstowymi pisanymi wersalikami) oraz półpauzy (`–`) ze spacjami zamiast długich pauz (`—`).

### 2.8. Moduł Quiz

Wszystkie moduły zawierające zakładkę `Quiz` muszą stosować jednolity układ wizualny, strukturę danych oraz mechanikę sesji (referencja: `monopoly-and-market-power/index.html`):

1. **Szerokość i karta Quizu**:
   - Główna karta Quizu jest wyśrodkowana i ograniczona szerokością `max-w-4xl mx-auto` (`bg-white rounded-2xl p-5 sm:p-6 border border-slate-200 shadow-sm space-y-5`).
2. **Nagłówek, pasek postępu i liczenie procentu**:
   - W nagłówku karty obok tytułu i krótkiego opisu znajdują się dwie odznaki: licznik postępu (`1 / N`) oraz bieżący wynik (`Score: X / N` / `Wynik: X / N`).
   - Bezpośrednio pod nagłówkiem znajduje się graficzny pasek postępu (`w-full h-2 bg-slate-100 rounded-full overflow-hidden` z wypełnieniem `bg-brand-600 transition-all duration-300`).
   - Procent wypełnienia paska liczony jest jako `((currentIdx + (isAnswered ? 1 : 0)) / total) * 100` (startuje od `0%` przed odpowiedzią na 1. pytanie, rośnie o `1 / N` po każdej udzielonej odpowiedzi i osiąga `100%` na ekranie podsumowania).
3. **Układ wariantów odpowiedzi (`A–D`) i nawigacja**:
   - Opcje odpowiedzi są przyciskami `<button type="button">` z odznaką literową `A–D` (`w-6 h-6 rounded-lg flex items-center justify-center text-xs font-bold shrink-0`) po lewej stronie treści wariantu.
   - Przejście do kolejnego pytania (`Next question →` / `Następne pytanie →` lub `View summary` / `Zobacz podsumowanie`) jest ukryte lub zablokowane do momentu udzielenia odpowiedzi na bieżące pytanie.
4. **Kolorystyka odpowiedzi i boksu wyjaśnienia**:
   - Poprawna odpowiedź używa palety `emerald` (`border-emerald-500 bg-emerald-50 text-emerald-950`, odznaka `bg-emerald-500 text-white`).
   - Błędna odpowiedź używa palety `rose` (`border-rose-400 bg-rose-50 text-rose-900`, odznaka `bg-rose-500 text-white`) oraz boksu wyjaśnienia `border-rose-200 bg-rose-50 text-rose-950` (nie stosować `amber` ani stylu neutralnego dla błędnej odpowiedzi).
5. **Przycisk restartu i ekran podsumowania**:
   - Przycisk restartu z ponownym przetasowaniem (`Restart and reshuffle` / `Restartuj i przetasuj`) jest dostępny na dole widoku aktywnego pytania w trakcie rozwiązywania Quizu.
   - Po udzieleniu odpowiedzi na ostatnie pytanie wyświetla się dedykowany ekran podsumowania (`#quiz-summary-view`) z wynikiem procentowym, punktowym, komunikatem zwrotnym zależnym od progu wyniku (EN/PL), przyciskiem ponownego startu oraz przyciskiem powrotu do laboratorium/zadań.
6. **Struktura banku pytań i losowanie**:
   - Każdy obiekt pytania w banku musi zawierać jawne pole `correct` wskazujące indeks poprawnej odpowiedzi (nie należy zakładać na sztywno indeksu `0`).
   - Sesja Quizu losuje (tasowaniem Fisher–Yates) zarówno kolejność pytań, jak i kolejność wariantów odpowiedzi dla każdego pytania.
7. **Zachowanie stanu przy zmianie języka (`toggleLanguage()`)**:
   - Przełączenie języka w trakcie Quizu nie może resetować sesji, blokować przycisków (soft-lock) ani cofać użytkownika z ekranu podsumowania.
   - Funkcja `toggleLanguage()` musi ponownie wyrenderować bieżący stan Quizu: w aktywnym pytaniu odtworzyć wybraną odpowiedź, style poprawności, przetłumaczone wyjaśnienie i widoczność przycisku `Next`, a na ekranie podsumowania przetłumaczyć wynik i komunikat końcowy (oraz wywołać `renderMath()`, jeśli moduł używa KaTeX).

---

## 3. Checklista wymagań dla nowego modułu

Przed dodaniem nowego modułu do repozytorium i wpisaniem go do Hubu zweryfikuj poniższe punkty:

- [ ] **Katalog i plik główny**: Utworzono katalog `/<module-id>/` w `kebab-case` z plikiem `index.html`.
- [ ] **Rejestracja w Hubie**: Wpis w `appsData` w `/index.html` ma pole `folder` dokładnie równe `<module-id>`, kompletne pola `*_en` i `*_pl`, `category`, `difficulty` i `order`.
- [ ] **Ścieżki względne i powrót do Hubu**: Brak ścieżek bezwzględnych zaczynających się od `/`. W górnej linii nagłówka (`#header-tier-1`) znajduje się link powrotny `<a href="../index.html" data-i18n="back_to_hub">` z tłumaczeniem EN (`"← Back to Hub"`) i PL (`"← Powrót do Hubu"`), oddzielony ukośnikiem `/` od tytułu modułu i niezależny od przycisku/logo przełączającego zakładkę `intro`. Logo ładuje się ze wspólnego `../econlab_poziomo_v2.png` (z fallbackiem `onerror`), bez duplikowania pliku PNG w katalogu modułu.
- [ ] **Tailwind, paleta `brand` i wykresy**: Skrypt `cdn.tailwindcss.com` + jednolity `tailwind.config` (`Inter`, `Outfit`, pełna skala `brand.50`–`brand.950` oparta na `#00a8b5` i `#0e2b46`) bez nieużywanego `darkMode: 'class'`. Brak klas z Tailwind v4 (`shadow-xs`, `shadow-2xs`, `backdrop-blur-xs`) — stosować `shadow-sm` i `backdrop-blur-sm`. Zachowany wysoki kontrast tekstu (`brand-700`/`800`/`900`) na jasnych tłach (`brand-50`/`100`) oraz wyraźna rozróżnialność serii/krzywych na wykresach SVG.
- [ ] **Google Fonts i KaTeX**: Fonty ładowane przez `<link>` z `preconnect` (bez `@import` w `<style>`). Jeśli używany jest KaTeX — wersja `0.16.10` z `defer` i `crossorigin="anonymous"` (oraz `contrib/auto-render.min.js` z `onload="renderMath()"` przy auto-renderowaniu).
- [ ] **Analityka GoatCounter**: Bezpośrednio przed `</body>` umieszczono skrypt `<script data-goatcounter="https://mikolajklimczak.goatcounter.com/count" async src="//gc.zgo.at/count.js"></script>`.
- [ ] **Suwaki i dostępność**: `.custom-range` stylowane spójnie dla `-webkit-slider-thumb`, `-moz-range-thumb` i `-moz-range-track` (`18px × 18px`, `2px` białe obramowanie, domyślnie `#00a8b5`), z wariantami `.range-brand`, `.range-navy`, `.range-blue`, `.range-emerald`, `.range-amber`, `.range-rose`. Przyciski mają `type="button"` (poza formularzami) i `aria-label`/`title`.
- [ ] **Dwupoziomowy nagłówek, scroll i stopka**: Układ `#site-header` podzielony na `#header-tier-1` (logo `<button type="button" onclick="switchTab('intro')">`, `back_to_hub`, `/`, `subtitle` oraz po prawej pill z `author_label`, ORCID `viewBox="0 0 256 256"` `text-lime-500`, `•`, `ai_support`) oraz `#header-tier-2` (czysty pasek zakładek z aktywnym `bg-brand-50 text-brand-800 font-semibold` spójnym ze `switchTab()` oraz po prawej przycisk `id="lang-btn"` `PL/EN` z `hover:bg-brand-50`). Górna linia płynnie chowa się przy scrollu w dół (`initTwoTierHeader` + `ResizeObserver`), dolna pozostaje przyklejona na `top: 0` bez skakania treści. Wyśrodkowana stopka `py-4 mt-8` ma `data-i18n="footer_text"` w pełnych wariantach EN/PL (`"EconLab – ..."`).
- [ ] **Materiały towarzyszące (opcjonalne)**: Jeśli moduł zawiera przewodniki `.md`, używają one ścieżek względnych (np. `./index.html`) zamiast twardych URL-i GitHub Pages.
- [ ] **Dwujęzyczność (EN/PL), `<title>` i atrybuty dostępności**: Wszystkie teksty statyczne i dynamiczne (w tym etykiety wykresów SVG, komunikaty błędów, quiz) mają warianty EN i PL. Brak zduplikowanych kluczy `data-i18n`. Znacznik `<title>` stosuje format `EconLab – <Tytuł EN w Sentence case> | <Tytuł PL w Sentence case>`, a atrybuty `title` i `aria-label` są tłumaczone przez `data-i18n-title` i `data-i18n-aria`.
- [ ] **Kanoniczna kolejność zakładek i rozróżnienie `Laboratory` / `Tasks`**: Zakładki zachowują kolejność `Introduction` -> zakładki teoretyczne/rozwinięcia -> `Laboratory` -> `Tasks` -> `Quiz`. Otwarty symulator ma nazwę `Laboratory / Laboratorium`, a kierowane ćwiczenia `Tasks / Zadania`.
- [ ] **Wzorzec UI dla wielu zadań**: Jeśli zakładka `Tasks` zawiera kilka ćwiczeń, u góry znajduje się biała zaokrąglona karta nagłówkowa z tytułem i krótkim opisem po lewej oraz segmentowym przełącznikiem `1. ...`, `2. ...`, `3. ...` po prawej, a poniżej wyświetla się wyłącznie karta aktywnego zadania.
- [ ] **Standard modułu Quiz**: Karta Quizu ma szerokość `max-w-4xl mx-auto`, pasek postępu liczony od `0%` (`(currentIdx + (answered ? 1 : 0)) / total`), kwadratowe odznaki `A–D` po lewej stronie opcji, kolorystykę `rose` dla błędnych odpowiedzi, przycisk restartu w trakcie Quizu, obowiązkowy ekran podsumowania po ostatnim pytaniu, jawne pole `correct`, tasowanie pytań i wariantów oraz pełne zachowanie stanu odpowiedzi i podsumowania po `toggleLanguage()` (wraz z `renderMath()` dla KaTeX).
- [ ] **Zapis stanu (`econlab:lang`)**: Wybrany język (`'en'` lub `'pl'`, domyślnie `'en'`) jest odczytywany z `localStorage` pod kluczem `'econlab:lang'` przed pierwszym renderem UI, synchronizowany z `document.documentElement.lang`, aplikowany do statycznego DOM przy starcie oraz zapisywany przy `toggleLanguage()` — każdy odczyt i zapis owinięty w `try { ... } catch (e) {}`. Ewentualny stan modułu używa klucza `econlab:module:<module-id>:state`.
- [ ] **Nagłówki kart wykresów i legendy**: Nagłówek karty wykresu ma czytelną hierarchię bez pustych przestrzeni, krótkie oznaczenia są chronione przed łamaniem, opisowe etykiety legendy działają w EN/PL (Sentence case, bez zbędnych wzorów), a wszystkie symbole i kolory legendy są w pełni zgodne z rysunkiem SVG we wszystkich trybach wykresu.
- [ ] **Test na lokalnym serwerze / GitHub Pages**: Zweryfikowano brak błędów w konsoli przeglądarki, poprawność przejść Hub ↔ moduł, responsywność mobile/desktop oraz działanie w obu językach.
