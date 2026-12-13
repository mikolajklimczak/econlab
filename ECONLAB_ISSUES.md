# EconLab – raport z audytu zgodności i spójności (`ECONLAB_ISSUES`)

Poniższy dokument zawiera wyniki kompleksowego audytu strony głównej (`index.html`), wszystkich siedmiu modułów symulacyjnych oraz modułu Quiz w obu wersjach językowych (PL i EN) pod kątem zgodności z `ECONLAB_MANIFEST.md` oraz wzajemnej spójności wizualnej i funkcjonalnej.

> [!NOTE]
> Poprzednie zadania migracyjne dotyczące kolejności zakładek oraz karty nagłówkowej z przełącznikiem segmentowym w zakładce `Tasks` (w tym przemianowanie zakładki na `Tasks / Zadania` w `relevant-market/index.html`) zostały zweryfikowane jako wdrożone we wszystkich 7 modułach. Poniższe zgłoszenia `ISS-001` – `ISS-018` odzwierciedlają aktualny stan repozytorium.

---

## Podsumowanie audytu

| Priorytet | Liczba zgłoszeń |
| --- | ---: |
| Wysoki | 4 |
| Średni | 10 |
| Niski | 4 |
| **Razem** | **18** |

| Kategoria | Liczba zgłoszeń |
| --- | ---: |
| Quiz i stan przy zmianie języka | 5 |
| Zgodność z manifestem | 4 |
| i18n i spójność językowa | 5 |
| Wykresy, legendy i typografia | 3 |
| Zasoby i wydajność | 1 |

---

## Priorytet wysoki

### `ISS-001` – Zablokowanie Quizu po przełączeniu języka w trakcie udzielonej odpowiedzi

- **Priorytet:** Wysoki
- **Moduł i plik:** `market-mechanism/index.html`
- **Wersja językowa:** PL i EN
- **Kategoria:** Quiz i stan przy zmianie języka
- **Opis problemu:** Po wybraniu odpowiedzi na pytanie w Quizie (`answered = true`) kliknięcie przycisku zmiany języka (`toggleLanguage()`) wywołuje `renderQuizQuestion()`. Funkcja nadpisuje kontener `#quiz-options-container` aktywnymi przyciskami oraz ukrywa `#quiz-feedback` i `#quiz-next-btn`, nie resetując jednocześnie flagi `answered`. Ponieważ `selectQuizAnswer()` natychmiast kończy działanie dla `if (answered) return;`, użytkownik nie może ani ponownie kliknąć odpowiedzi, ani przejść do kolejnego pytania (soft-lock aż do ręcznego resetu Quizu).
- **Propozycja rozwiązania:** W `renderQuizQuestion()` odtwarzać stan udzielonej odpowiedzi (`answered && selectedAnswerIndex !== null`) wraz ze stylami zaznaczenia, przetłumaczonym wyjaśnieniem w `#quiz-feedback` i widocznością `#quiz-next-btn` (na wzór `price-elasticity-of-demand/index.html` i `relevant-market/index.html`).

### `ISS-002` – Brak ekranu podsumowania w Quizie oraz brak ponownego renderowania KaTeX

- **Priorytet:** Wysoki
- **Moduł i plik:** `short-run-costs/index.html`
- **Wersja językowa:** PL i EN
- **Kategoria:** Quiz i stan przy zmianie języka
- **Opis problemu:** Po udzieleniu odpowiedzi na ostatnie pytanie Quizu kliknięcie przycisku w `nextQuizQuestion()` natychmiast wywołuje `initQuiz()`, resetując sesję do pierwszego pytania bez pokazania ekranu podsumowania końcowego. Dodatkowo `renderQuiz()` nie wywołuje `renderMath()`, przez co ewentualne wzory KaTeX w dynamicznie renderowanych pytaniach i wyjaśnieniach nie są odświeżane przy zmianie pytania.
- **Propozycja rozwiązania:** Dodać dedykowany widok podsumowania wyniku (wynik punktowy, procentowy, komunikat zwrotny w PL i EN oraz przycisk ponownego startu) oraz wywoływać `renderMath(document.getElementById('view-quiz'))` na końcu `renderQuiz()`.

### `ISS-003` – Utrata ekranu podsumowania Quizu po zmianie języka

- **Priorytet:** Wysoki
- **Moduł i plik:** `direct-network-effect/index.html`
- **Wersja językowa:** PL i EN
- **Kategoria:** Quiz i stan przy zmianie języka
- **Opis problemu:** Funkcja `toggleLanguage()` bezwarunkowo wywołuje `renderCurrentQuizQuestion()`, która ukrywa kartę podsumowania `#quiz-summary-card` i przywraca `#quiz-card`. Przełączenie języka na ekranie wyniku końcowego cofa użytkownika do ostatniego pytania zamiast przetłumaczyć podsumowanie.
- **Propozycja rozwiązania:** Zapisywać stan zakończenia sesji (np. `quizSession.isFinished`) i w `toggleLanguage()` wywoływać `showQuizSummary()`, gdy użytkownik znajduje się na ekranie podsumowania.

### `ISS-004` – Nieprzetłumaczona etykieta osi SVG, placeholdery i komunikaty zadań w wersji PL

- **Priorytet:** Wysoki
- **Moduł i plik:** `direct-network-effect/index.html`
- **Wersja językowa:** PL
- **Kategoria:** i18n i spójność językowa
- **Opis problemu:** Na wykresie SVG w zakładce Laboratorium podpis osi poziomej `Adoption fraction z` jest zakodowany na stałe w języku angielskim. Ponadto pola liczbowe w zadaniach mają wyłącznie angielskie placeholdery (`e.g. 100`, `e.g. 20` bez `data-i18n-ph`), a komunikaty weryfikacyjne `#t1-feedback` i `#t3-feedback` nie odświeżają swojego języka po wywołaniu `toggleLanguage()`.
- **Propozycja rozwiązania:** Zastąpić etykietę osi X tekstem zależnym od `currentLang` (np. `Udział adopcji z`), dodać `data-i18n-ph` z tłumaczeniami EN i PL oraz zapamiętywać stan ostatniej weryfikacji w Zadaniach 1 i 3, aby odświeżać go w `toggleLanguage()`.

---

## Priorytet średni

### `ISS-005` – Niespójny układ wizualny i komponenty modułu Quiz między modułami

- **Priorytet:** Średni
- **Moduł i plik:** `direct-network-effect/index.html`, `market-mechanism/index.html`, `monopoly-and-market-power/index.html`, `price-elasticity-of-demand/index.html`, `relevant-market/index.html`, `short-run-costs/index.html`, `substitution-and-income-effects/index.html`
- **Wersja językowa:** PL i EN
- **Kategoria:** Quiz i stan przy zmianie języka
- **Opis problemu:** Moduł Quiz wygląda odmiennie w różnych symulacjach:
  - graficzny pasek postępu występuje wyłącznie w `monopoly-and-market-power` i `price-elasticity-of-demand` (przy czym inaczej liczą postęp na 1. pytaniu – od 0% vs od 1/N); pozostałe 5 modułów go nie ma;
  - kontener Quizu ma różną szerokość (`max-w-7xl` bez zawężenia w `direct-network-effect`, `max-w-3xl` w 4 modułach, `max-w-4xl` w 2 modułach);
  - oznaczenia literowe `A–D` nie występują w `short-run-costs`, w `monopoly-and-market-power` są kwadratowymi odznakami po lewej stronie, a w 5 pozostałych modułach – okrągłymi znacznikami po prawej;
  - boks wyjaśnienia przy błędnej odpowiedzi używa koloru `amber` w `monopoly-and-market-power`, neutralnego stylu w `short-run-costs`, a `rose` w pozostałych modułach;
  - przycisk restartu podczas rozwiązywania Quizu brakuje w `direct-network-effect` i `substitution-and-income-effects`.
- **Propozycja rozwiązania:** Przyjąć jeden wspólny szablon wizualny Quizu (np. wzorowany na `monopoly-and-market-power/index.html`) z jednolitą szerokością, paskiem postępu, pozycją oznaczeń `A–D`, kolorystyką komunikatów oraz przyciskiem restartu.

### `ISS-006` – Niespójna mechanika losowania i nawigacji w Quizie

- **Priorytet:** Średni
- **Moduł i plik:** `direct-network-effect/index.html`, `short-run-costs/index.html`, `substitution-and-income-effects/index.html` (oraz pozostałe moduły)
- **Wersja językowa:** PL i EN
- **Kategoria:** Quiz i stan przy zmianie języka
- **Opis problemu:** Tylko `substitution-and-income-effects` miesza kolejność pytań, podczas gdy pozostałe 6 modułów miesza jedynie warianty odpowiedzi. W `direct-network-effect`, `short-run-costs` i `substitution-and-income-effects` kod zakłada na sztywno, że poprawna odpowiedź w banku znajduje się pod indeksem `0` (`indexOf(0)`) zamiast korzystać z jawnego pola `correct`. Ponadto `direct-network-effect` jako jedyny pozwala przechodzić przyciskiem „Następne pytanie” / „Zakończ quiz” bez udzielenia odpowiedzi.
- **Propozycja rozwiązania:** Ujednolicić strukturę pytań z jawnym polem `correct`, przyjąć jednolitą zasadę losowania pytań/odpowiedzi oraz zablokować przejście do kolejnego pytania przed udzieleniem odpowiedzi w `direct-network-effect`.

### `ISS-007` – Brak zapisu układu widoku Hubu pod kluczem `econlab:hub:view`

- **Priorytet:** Średni
- **Moduł i plik:** `index.html`
- **Wersja językowa:** PL i EN
- **Kategoria:** Zgodność z manifestem
- **Opis problemu:** Strona główna nie odczytuje ani nie zapisuje wybranego trybu wyświetlania kart (`grid` / `list`) w `localStorage` pod kluczem `econlab:hub:view`, mimo że sekcja 2.5 `ECONLAB_MANIFEST.md` definiuje ten klucz dla Hubu.
- **Propozycja rozwiązania:** Dodać odczyt `econlab:hub:view` przy inicjalizacji oraz zapis w `setViewMode()` wewnątrz bloków `try { ... } catch (e) {}`.

### `ISS-008` – Niespójny kolor tła `hover` przycisku zmiany języka `#lang-btn`

- **Priorytet:** Średni
- **Moduł i plik:** `direct-network-effect/index.html`, `market-mechanism/index.html`, `price-elasticity-of-demand/index.html`, `relevant-market/index.html`, `short-run-costs/index.html`, `substitution-and-income-effects/index.html`
- **Wersja językowa:** PL i EN
- **Kategoria:** Zgodność z manifestem
- **Opis problemu:** W 6 modułach przycisk `#lang-btn` ma klasę `hover:bg-slate-50`, podczas gdy `index.html`, `monopoly-and-market-power/index.html` oraz sekcja 2.3.5 `ECONLAB_MANIFEST.md` wymagają `hover:bg-brand-50`.
- **Propozycja rozwiązania:** Zamienić `hover:bg-slate-50` na `hover:bg-brand-50` w przycisku `#lang-btn` we wszystkich 6 modułach.

### `ISS-009` – Surowe znaki podkreślenia w etykietach regulacji cenowych na wykresie SVG

- **Priorytet:** Średni
- **Moduł i plik:** `market-mechanism/index.html`
- **Wersja językowa:** PL i EN
- **Kategoria:** Wykresy, legendy i typografia
- **Opis problemu:** Etykieta regulacji cenowej na wykresie SVG jest generowana jako `P_max` lub `P_min` z widocznym surowym znakiem podkreślenia `_`.
- **Propozycja rozwiązania:** Zastąpić surowy zapis indeksami dolnymi SVG (`P<tspan dy="3" font-size="8">max</tspan>` / `P<tspan dy="3" font-size="8">min</tspan>`) lub znakami Unicode (`Pₘₐₓ` / `Pₘᵢₙ`).

### `ISS-010` – Niezgodność legend wykresów z rysunkiem SVG i brak opisowych etykiet EN/PL

- **Priorytet:** Średni
- **Moduł i plik:** `short-run-costs/index.html`, `monopoly-and-market-power/index.html`
- **Wersja językowa:** PL i EN
- **Kategoria:** Wykresy, legendy i typografia
- **Opis problemu:** W `short-run-costs` legenda wykresu w Laboratorium używa okrągłych kropek (`rounded-full`) zamiast symboli linii odpowiadających krzywym na wykresie SVG oraz samych nieprzetłumaczonych skrótów (`TC / ATC`, `VC / AVC`, `MC`, `FC`). W `monopoly-and-market-power` krzywe w górnym pasku legendy opisano wyłącznie symbolami (`D`, `MR`, `MC`, `ATC`) bez krótkich opisów słownych w EN/PL z `data-i18n`, co odbiega od sekcji 2.7.3 – 2.7.4 manifestu.
- **Propozycja rozwiązania:** Dopasować znaczniki legendy w `short-run-costs` do stylu linii w SVG (ciągła/przerywana) oraz uzupełnić legendy w obu modułach o krótkie, dwujęzyczne etykiety z `data-i18n`.

### `ISS-011` – Brak atrybutu `type="button"` na licznych przyciskach poza formularzami

- **Priorytet:** Średni
- **Moduł i plik:** `index.html` (3), `price-elasticity-of-demand/index.html` (10), `substitution-and-income-effects/index.html` (21), `relevant-market/index.html` (22), `market-mechanism/index.html` (28), `direct-network-effect/index.html` (32)
- **Wersja językowa:** PL i EN
- **Kategoria:** Zgodność z manifestem
- **Opis problemu:** W 6 plikach część statycznych i dynamicznie generowanych przycisków `<button>` (w tym przyciski opcji Quizu i przełączniki widoku w Hubie) nie posiada atrybutu `type="button"` wymaganego przez checklistę w sekcji 3 manifestu.
- **Propozycja rozwiązania:** Dodać `type="button"` do wszystkich przycisków spoza formularzy w HTML oraz w funkcjach generujących opcje Quizu.

### `ISS-012` – Długie pauzy (`—`) zamiast półpauz (`–`) oraz ampersand (`&`) w polskich etykietach

- **Priorytet:** Średni
- **Moduł i plik:** `index.html`, `direct-network-effect/index.html`, `market-mechanism/index.html`, `price-elasticity-of-demand/index.html`, `relevant-market/index.html`, `short-run-costs/index.html`, `substitution-and-income-effects/index.html`
- **Wersja językowa:** PL i EN
- **Kategoria:** Wykresy, legendy i typografia
- **Opis problemu:** W 7 plikach występują długie pauzy (`—`) zamiast wymaganych przez sekcję 2.7.4 półpauz ze spacjami (`–`) – w stopce `footer_text`, w `<title>` oraz w tekstach opisowych (m.in. sklejone `market—rather` w `price-elasticity-of-demand`, opisy PKD w `relevant-market`, opis dobra Giffena w `substitution-and-income-effects`). Dodatkowo w wersji PL etykiety kategorii Quizu w `market-mechanism` (`Popyt & podaż`) oraz `relevant-market` (`Rynek właściwy & SSNIP`) używają znaku `&` zamiast spójnika `i`.
- **Propozycja rozwiązania:** Zamienić `—` na `–` ze spacjami w tekstach interfejsu i stopkach (poza ewentualnymi znakami pustej wartości w kafelkach KPI) oraz zamienić `&` na `i` w polskich etykietach Quizu.

### `ISS-013` – Nieprzetłumaczone atrybuty `title` i `aria-label` w wersji PL

- **Priorytet:** Średni
- **Moduł i plik:** `index.html`, `price-elasticity-of-demand/index.html`, `monopoly-and-market-power/index.html`
- **Wersja językowa:** PL
- **Kategoria:** i18n i spójność językowa
- **Opis problemu:** Wybrane podpowiedzi i etykiety dostępności pozostają po angielsku po przełączeniu interfejsu na język polski: `title="Grid view"` i `title="List view"` w `index.html`, `title="Restart quiz"` w `price-elasticity-of-demand/index.html` oraz `aria-label="Regulation and welfare diagram"` w `monopoly-and-market-power/index.html`.
- **Propozycja rozwiązania:** Dodać obsługę dwujęzycznych atrybutów (np. `data-i18n-title` / `data-i18n-aria`) lub aktualizować je w `toggleLanguage()`.

### `ISS-014` – Rozbieżności nazw i terminologii między Hubem a nagłówkami modułów

- **Priorytet:** Średni
- **Moduł i plik:** `index.html`, `relevant-market/index.html`, `price-elasticity-of-demand/index.html`, `short-run-costs/index.html`, `direct-network-effect/index.html`
- **Wersja językowa:** PL i EN
- **Kategoria:** i18n i spójność językowa
- **Opis problemu:** Tytuły na kartach w Hubie (`appsData`) różnią się od podtytułów (`subtitle`) w nagłówkach modułów, m.in.: `Identyfikacja rynku właściwego` vs `Wyznaczanie rynku właściwego`; `Elastyczność cenowa popytu` / `utarg całkowity` (Hub) vs `Cenowa elastyczność popytu (PED) i przychód całkowity` (moduł); `Krótkookresowa produkcja i krzywe kosztów` vs `Krótkookresowe krzywe produkcji i kosztów`. Ponadto podtytuł `price-elasticity-of-demand` ma 53 znaki w PL (48 w EN), przez co wyraźnie odbiega długością od pozostałych modułów i szybciej zawija linię w `#header-tier-1`.
- **Propozycja rozwiązania:** Ujednolicić nazewnictwo i terminologię (`utarg` vs `przychód`) między Hubem a modułami oraz skrócić `subtitle` w `price-elasticity-of-demand/index.html` (np. do `Price elasticity of demand` / `Cenowa elastyczność popytu`).

---

## Priorytet niski

### `ISS-015` – Brak klas zaznaczenia tekstu (`selection:*`) w `<body>`

- **Priorytet:** Niski
- **Moduł i plik:** `short-run-costs/index.html`
- **Wersja językowa:** PL i EN
- **Kategoria:** Zgodność z manifestem
- **Opis problemu:** Element `<body>` nie zawiera wymaganych przez sekcję 2.3.3 manifestu klas `selection:bg-brand-600 selection:text-white`.
- **Propozycja rozwiązania:** Dodać `selection:bg-brand-600 selection:text-white` do atrybutu `class` znacznika `<body>`.

### `ISS-016` – Niespójny format znaczników `<title>` między plikami

- **Priorytet:** Niski
- **Moduł i plik:** `index.html` oraz wszystkie 7 modułów
- **Wersja językowa:** PL i EN
- **Kategoria:** i18n i spójność językowa
- **Opis problemu:** Znaczniki `<title>` stosują różne separatory (`-`, `—`, `–`), różną wielkość liter (Title Case vs Sentence case), a `price-elasticity-of-demand/index.html` i `index.html` nie zawierają polskiego odpowiednika w tytule karty przeglądarki.
- **Propozycja rozwiązania:** Przyjąć jednolity wzorzec `<title>` we wszystkich modułach, np. `EconLab – <Tytuł EN w Sentence case> | <Tytuł PL w Sentence case>`.

### `ISS-017` – Niepełne tłumaczenie komunikatu końcowego Quizu w wersji PL

- **Priorytet:** Niski
- **Moduł i plik:** `market-mechanism/index.html`
- **Wersja językowa:** PL
- **Kategoria:** i18n i spójność językowa
- **Opis problemu:** W ekranie podsumowania Quizu komunikat EN odsyła do dwóch zakładek (`Review the Laboratory and Tasks tabs and try again.`), podczas gdy wersja PL pomija Laboratorium i stosuje proste apostrofy (`Przejrzyj zakładkę 'Zadania' i powtórz quiz.`).
- **Propozycja rozwiązania:** Ujednolicić komunikat PL z wersją EN bez apostrofów (np. `Dobra próba! Przejrzyj zakładki Laboratorium oraz Zadania i powtórz quiz.`).

### `ISS-018` – Nadmierny rozmiar pliku logo `econlab_poziomo_v2.png`

- **Priorytet:** Niski
- **Moduł i plik:** `econlab_poziomo_v2.png` (współdzielone przez `index.html` i wszystkie 7 modułów)
- **Wersja językowa:** PL i EN
- **Kategoria:** Zasoby i wydajność
- **Opis problemu:** Wspólny plik logo w katalogu głównym zajmuje `4 422 417 B` (~4,2 MB), choć wyświetlany jest w wysokości `28–32 px` (`h-7 sm:h-8`). Zwiększa to czas pierwszego ładowania na łączach mobilnych i jest rozbieżne z rozmiarem `72 217 B` podanym w `ECONLAB_MANIFEST.md`.
- **Propozycja rozwiązania:** Przeskalować i skompresować `econlab_poziomo_v2.png` (docelowo poniżej 100 KB przy zachowaniu ostrości 2× Retina) oraz zaktualizować wpis w manifeście.

---

## Rekomendacje doprecyzowania `ECONLAB_MANIFEST.md`

Poniższe obserwacje dotyczą niespójności lub luk w samym manifeście (zapisane wyłącznie jako rekomendacje – bez edycji `ECONLAB_MANIFEST.md`):

1. **Ujednolicenie pauz w przykładach manifestu:** Tytuł manifestu, sekcja 2.3.5 oraz checklista w sekcji 3 używają długiej pauzy `—` w `footer_text` (`"EconLab — ..."`), co jest sprzeczne z sekcją 2.7.4 zalecającą półpauzy `–` ze spacjami. Warto zmienić przykłady stopki na `–`.
2. **Aktualizacja klasy hover w przykładzie `back_to_hub`:** W sekcji 2.2.3 wzorcowy fragment HTML linku powrotnego nadal zawiera `hover:text-indigo-600`, podczas gdy sekcja 2.3.5 oraz wszystkie 7 modułów stosują już `hover:text-brand-700`.
3. **Aktualizacja rozmiaru `econlab_poziomo_v2.png` w sekcji 1.1:** Podany rozmiar `72 217 B` jest nieaktualny względem obecnego pliku (`4 422 417 B`).
4. **Dodanie sekcji standaryzującej moduł Quiz:** Manifest precyzyjnie opisuje nagłówek, stopkę, suwaki, zakładkę `Tasks` i legendy wykresów, lecz brakuje w nim wzorca dla zakładki `Quiz` (szerokość karty, pasek postępu i sposób liczenia procentu, układ oznaczeń `A–D`, kolorystyka błędnej odpowiedzi, obowiązkowy ekran podsumowania, przycisk restartu, jawne pole `correct`, zasada losowania pytań/opcji oraz zachowanie stanu odpowiedzi i podsumowania przy `toggleLanguage()`).
5. **Doprecyzowanie standardu `<title>` i tłumaczenia atrybutów dostępności:** Warto uzupełnić sekcję 2.6 o konwencję dla `<title>` oraz o zalecenie tłumaczenia atrybutów `title` i `aria-label` (zwłaszcza w SVG i przyciskach ikonowych).
