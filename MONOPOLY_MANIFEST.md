# EconLab — Specyfikacja modułu: Monopol i siła rynkowa (Monopoly and market power)

## 1. Cel i rola dokumentu (Instrukcja dla agenta Antigravity)

Niniejszy dokument stanowi specyfikację merytoryczną, matematyczną i architektoniczną nowego modułu w ekosystemie **EconLab**.

* **Docelowa ścieżka pliku:** `monopoly-market-power/index.html`

* **Zasada nadrzędna:** Moduł musi być w 100% zgodny z aktualnym `ECONLAB_MANIFEST.md` w repozytorium (architektura jednoplikowa, dwupoziomowy nagłówek ze zwijaną górną belką, paleta kolorów z logo `#00a8b5` / `#0e2b46`, wspólna stopka, zapis języka w `localStorage` pod kluczem `'econlab:lang'`).

* **Zakres zmian:** Twórz wyłącznie nowy plik `monopoly-market-power/index.html`. Rejestrację modułu w głównym pliku `index.html` (tablica `appsData`) wykonaj dopiero jako osobny, końcowy krok po weryfikacji działania aplikacji.

## 2. Architektura techniczna i wizualna (Standard EconLab)

1. **Single-File Mandate:** Jeden autonomiczny plik HTML (zero-build, bez zewnętrznych plików CSS/JS, gotowy pod GitHub Pages).

2. **Zależności CDN:**

   * **Tailwind CSS v3** (`https://cdn.tailwindcss.com`) — bez klas z v4 (używaj `shadow-sm`, `backdrop-blur-sm` zamiast `shadow-xs`, `backdrop-blur-xs`).

   * **Google Fonts:** wyłącznie `Inter` (400–800) i `Outfit` (600–800) ładowane przez `<link rel="preconnect">` i `<link rel="stylesheet">` (bez `@import`).

   * **KaTeX `0.16.10`** z `cdn.jsdelivr.net` (z atrybutami `defer` i `crossorigin="anonymous"` oraz `contrib/auto-render.min.js`).

   * **Wykresy:** czysty, responsywny silnik SVG w Vanilla JS (zakaz zewnętrznych bibliotek wykresów).

3. **Paleta kolorystyczna:**

   * Kolor przewodni z logo: morski/cyjan `#00a8b5` (odcienie jasne `#ecfeff`–`#67e8f9`, średnie `#00a8b5`–`#0891b2`, ciemne `#0e7490`–`#164e63`) oraz kontrastowy ciemny granat `#0e2b46`.

   * Semantyka na wykresie SVG (wysoki kontrast, rozróżnialność krzywych):

     * Krzywa popytu ($D$): `#0e2b46` lub `#0891b2` (wyraźna, ciągła).

     * Utarg krańcowy ($MR$): `#00a8b5` (ciągła lub wyróżniona odcieniem).

     * Koszt krańcowy ($MC$): `#dc2626` (`rose-600`).

     * Koszt przeciętny całkowity ($ATC$, opcjonalny przełącznik): `#d97706` (`amber-600`, linia przerywana).

     * Obszary dobrobytu (półprzezroczyste wielokąty): Nadwyżka konsumenta ($CS$) – błękit/cyjan, Zysk/Nadwyżka producenta ($PS$) – szmaragd (`emerald`), Zbędna strata społeczna ($DWL$) – czerwień/róż (`rose`).

4. **Dwupoziomowy nagłówek (`<header>`):**

   * **Górna linia** (chowa się płynnie przy przewijaniu w dół): po lewej logo `../econlab_poziomo_v2.png` (z `onerror` fallbackiem) jako `<button type="button" onclick="switchTab('intro')">`, link powrotny do Hubu (`../index.html`, `data-i18n="back_to_hub"`) oraz tytuł modułu; po prawej pill z autorem (Mikołaj Klimczak + link ORCID `https://orcid.org/0000-0003-4761-3421` z zieloną ikoną iD) i wsparciem AI (Gemini).

   * **Dolna linia** (przyklejona `sticky top-0`): po lewej pasek 5 zakładek (`Introduction`, `Concepts`, `Laboratory`, `Tasks`, `Quiz`), po prawej przełącznik języka EN/PL.

5. **Dwujęzyczność (`i18n`) i stan:**

   * Domyślny język: angielski (`'en'`), odczyt i zapis `localStorage` pod kluczem `'econlab:lang'` w bloku `try { ... } catch (e) {}` przed pierwszym renderem, synchronizacja z `document.documentElement.lang`.

   * Przełączanie języka w locie nie może resetować stanu symulacji, zadań ani quizu.

6. **Suwaki i stopka:**

   * Ujednolicone style `.custom-range` dla `::-webkit-slider-thumb` i `::-moz-range-thumb` (18px × 18px, białe obramowanie 2px, cień).

   * Spójna, wyśrodkowana stopka `<footer>` z `data-i18n="footer_text"` w EN i PL.

## 3. Model matematyczny (Silnik symulacji)

Model bazuje na liniowej funkcji odwrotnego popytu oraz funkcji kosztów umożliwiającej analizę zarówno monopolu ze stałym kosztem krańcowym, jak i z rosnącym $MC$ oraz kosztami stałymi (monopol naturalny).

### 3.1. Funkcje bazowe

* **Odwrotna funkcja popytu:**
  

  $$
  P(Q) = a - bQ
  $$

  
  gdzie $a \in [60, 140]$ (domyślnie $100$, krok $1$), $b \in [0.5, 2.0]$ (domyślnie $1.0$, krok $0.1$).

* **Utarg całkowity (**$TR$**) i krańcowy (**$MR$**):**
  

  $$
  TR(Q) = (a - bQ)Q \implies MR(Q) = a - 2bQ
  $$

* **Koszty (**$TC$**,** $MC$**,** $ATC$**):**
  

  $$
  TC(Q) = FC + cQ + \frac{1}{2}dQ^2
  $$

  $$
  MC(Q) = c + dQ, \qquad ATC(Q) = \frac{FC}{Q} + c + \frac{1}{2}dQ
  $$

  
  gdzie $c \in [10, 50]$ (domyślnie $20$, krok $1$), $d \in [0, 1.0]$ (domyślnie $0.5$, krok $0.1$), $FC \in [0, 1200]$ (domyślnie $200$, krok $50$).

### 3.2. Punkty równowagi i wskaźniki

1. **Równowaga monopolowa (**$MR = MC$**):**
   

   $$
   Q_M = \max\left(0,\, \frac{a - c}{2b + d}\right), \qquad P_M = a - bQ_M
   $$

   $$
   MC_M = c + dQ_M, \qquad \pi_M = P_M Q_M - TC(Q_M)
   $$

2. **Punkt odniesienia – konkurencja doskonała (**$P = MC$**):**
   

   $$
   Q_C = \max\left(0,\, \frac{a - c}{b + d}\right), \qquad P_C = a - bQ_C
   $$

3. **Siła rynkowa – indeks Lernera (**$L$**) i elastyczność cenowa popytu (**$\varepsilon_D$**):**
   

   $$
   L = \frac{P_M - MC_M}{P_M}, \qquad \vert{}\varepsilon_D(Q_M)\vert{} = \frac{P_M}{b Q_M} = \frac{1}{L}
   $$

   
   *(Należy wyraźnie pokazać studentom, że monopolista zawsze działa w elastycznej części krzywej popytu, gdzie* $\vert{}\varepsilon_D\vert{} > 1$*).*

4. **Dobrobyt społeczny (dla nieuregulowanego monopolu):**

   * Nadwyżka konsumenta: $CS_M = \frac{1}{2}(a - P_M)Q_M$

   * Nadwyżka producenta: $PS_M = P_M Q_M - \left(cQ_M + \frac{1}{2}dQ_M^2\right)$

   * Zbędna strata społeczna: $DWL_M = \frac{1}{2}(P_M - MC_M)(Q_C - Q_M)$

### 3.3. Mechanizm regulacji cenowej (Cena maksymalna $P_{\max}$)

Opcjonalny przełącznik w Laboratorium (i rdzeń Zadania 2):

* Gdy $P_{\max} \ge P_M$: regulacja jest niewiążąca (rynek zostaje w $(Q_M, P_M)$).

* Gdy $P_C \le P_{\max} < P_M$: krzywa $MR$ staje się płaska na poziomie $P_{\max}$ aż do przecięcia z krzywą popytu ($Q_{\text{reg}} = \frac{a - P_{\max}}{b}$). **W przeciwieństwie do konkurencji doskonałej, wiążąca cena maksymalna w tym przedziale ZWIĘKSZA produkcję i zmniejsza** $DWL$ (dla $P_{\max} = P_C$ mamy $Q_{\text{reg}} = Q_C$ oraz $DWL = 0$).

* Gdy $P_{\max} < P_C$: monopolista produkuje ilość wynikającą z $P_{\max} = MC(Q_S)$, co generuje **niedobór rynkowy** ($Q_D(P_{\max}) > Q_S$) i ponowny wzrost $DWL$.

## 4. Struktura 5 zakładek (Architektura dydaktyczna)

### Zakładka 1: Wprowadzenie (`Introduction` / `Wprowadzenie`)

* **Karta powitalna (Hero):** Czym jest monopol jako skrajna struktura rynkowa i dlaczego brak bliskich substytutów pozwala firmie kształtować cenę (*price maker*).

* **Źródła siły monopolowej (4 karty):** bariery prawne (patenty, koncesje), kontrola kluczowego zasobu, korzyści skali (monopol naturalny), efekty sieciowe i przewaga kosztowa.

* **Kontrast: konkurencja doskonała vs monopol:** Krótkie zestawienie ($P = MC$ vs $P > MC$, $MR = P$ vs $MR < P$, efektywność alokacyjna vs $DWL$).

* **Przyciski CTA:** przejście do `Concepts` oraz `Laboratory`.

### Zakładka 2: Pojęcia (`Concepts` / `Pojęcia`)

Podzielona na dwie podzakładki (`switchConceptsTab`):

1. **Tor intuicyjny (`Intuitive track`):**

   * Dlaczego $MR$ leży poniżej popytu? (Rozbicie na **efekt wolumenu** i **efekt ceny**).

   * Intuicja indeksu Lernera (im mniej elastyczny popyt, tym wyższa marża).

   * Dlaczego monopol nie ma krzywej podaży?

   * **Mini-test intuicji (4–6 klikalnych przypadków):** np. lek objęty patentem, lokalna sieć wodociągowa, wpływ ceny maksymalnej na produkcję monopolisty, działanie w nieelastycznej części popytu.

2. **Tor formalny (`Formal track`):**

   * Wyprowadzenie $MR(Q) = a - 2bQ$ z $TR(Q) = P(Q)Q$.

   * Warunek maksymalizacji zysku $MR = MC$ i reguła marży Lernera $L = \frac{P - MC}{P} = \frac{1}{\vert{}\varepsilon_D\vert{}}$.

   * Formalna analiza załamanej krzywej $MR$ przy cenie maksymalnej $P_{\max}$.

### Zakładka 3: Laboratorium (`Laboratory` / `Laboratorium`)

* **Lewa kolumna (`lg:col-span-4`):**

  * Suwaki popytu ($a$, $b$) i kosztów ($c$, $d$, $FC$) z podglądem równań na żywo.

  * Przełączniki widoczności: pokaż krzywą $ATC$, pokaż obszary dobrobytu ($CS, PS, DWL$), włącz regulację ceną maksymalną ($P_{\max}$ z suwakiem).

  * **Szybkie scenariusze (Presets):**

    1. *Standardowy monopol* ($a=100, b=1, c=20, d=0.5, FC=200$).

    2. *Popyt mało elastyczny* (stroma krzywa $D$, wysoki indeks Lernera).

    3. *Monopol naturalny* (wysoki $FC=1000$, stały i niski $MC=15$, $d=0$).

    4. *Regulacja optymalna* ($P_{\max} = P_C$, redukcja $DWL$ do zera).

* **Prawa kolumna (`lg:col-span-8`):**

  * **Wykres wektorowy SVG** z kanonicznym stosem warstw (siatka, wielokąty $CS/PS/DWL$, krzywe $D$, $MR$, $MC$, opcjonalnie $ATC$, linia $P_{\max}$, rzutowania $Q_M, P_M, Q_C, P_C$, punkty równowagi, etykiety na samej górze).

  * **Pasek metryk KPI:** $P_M$ i $Q_M$ (z porównaniem do $P_C, Q_C$), Zysk ekonomiczny ($\pi_M$), Indeks Lernera ($L$) i $\vert{}\varepsilon_D\vert{}$, Zbędna strata społeczna ($DWL$).

  * **Wyprowadzenie algebraiczne krok po kroku:** 4 numerowane kroki w KaTeX podstawiające bieżące wartości z suwaków.

### Zakładka 4: Zadania (`Tasks` / `Zadania`)

Przełącznik 3 komplementarnych zadań z automatyczną weryfikacją:

1. **Zadanie 1: Wyzwanie predykcyjne (`Predictive challenge`):**

   * Student dostaje konkretny przypadek rynkowy (np. wzrost kosztu krańcowego $c$ lub spadek elastyczności popytu) i przed odsłonięciem wyniku przewiduje kierunek zmian $P_M$, $Q_M$, indeksu Lernera $L$ oraz $DWL$.

2. **Zadanie 2: Regulator i cena maksymalna (`Regulation & welfare explorer`):**

   * Student wciela się w regulatora rynku monopolu naturalnego lub standardowego. Celem jest ustawienie suwakiem ceny maksymalnej $P_{\max}$ tak, aby zlikwidować lub zminimalizować $DWL$, nie powodując niedoboru ani straty ekonomicznej przedsiębiorstwa ($\pi \ge 0$, czyli $P_{\max} \ge ATC$).

3. **Zadanie 3: Detektyw rynkowy (`Market detective`):**

   * Odwrócona inżynieria: na podstawie obserwowanych danych rynkowych (np. cena $P_M = 80$, koszt krańcowy $MC = 20$ oraz popyt) student oblicza indeks Lernera, odtwarza ukrytą elastyczność cenową popytu $\vert{}\varepsilon_D\vert{}$ i wskazuje właściwą przyczynę siły rynkowej.

### Zakładka 5: Quiz (`Quiz`)

* **12 pytań jednokrotnego wyboru** w realiach gospodarczych (patenty, infrastruktura sieciowa, regulacje UOKiK/URE, marże, $DWL$, cena maksymalna).

* Tasowanie odpowiedzi algorytmem Fishera-Yatesa.

* Pełne zachowanie stanu i wyjaśnień przy przełączaniu języka EN/PL.

## 5. Rygor językowy i typograficzny

* **Sentence case** we wszystkich nagłówkach, etykietach i przyciskach (w PL i EN).

* **Polska typografia:** półpauza (`–`) ze spacjami do wtrąceń, zakaz pauzy (`—`), mała litera po dwukropku w opisie ciągłym.

* **Matematyka w UI:** wyłącznie `<sub>`/`<sup>` w HTML, `<tspan baseline-shift="sub">` w SVG oraz KaTeX (zakaz surowych podkreśleń `_` w widocznym interfejsie).

* **Naturalny styl akademicki:** proste orzeczenia (*jest*, *są*, *oznacza*), brak żargonu maszynowego AI (*kluczowy*, *fundamentalny*, *holistyczny*, *crucial*, *pivotal*).

## 6. Plan wdrożenia dla Antigravity (Orchestration Workflow)

Aby zachować najwyższą jakość kodu i uniknąć ucięcia pliku HTML, wdrażaj aplikację w 3 etapach:

1. **Etap A (Szkielet + Zakładki 1–3):** Utwórz `monopoly-market-power/index.html` z pełnym nagłówkiem, stopką, i18n, zakładkami `Introduction`, `Concepts` oraz działającym silnikiem `Laboratory` (wykres SVG, suwaki, KPI, KaTeX, regulacja $P_{\max}$).

2. **Etap B (Zakładki 4–5):** Rozbuduj plik o zakładki `Tasks` (3 zadania z walidacją) oraz `Quiz` (12 pytań z Fisher-Yates i pełnymi tłumaczeniami EN/PL).

3. **Etap C (Integracja z Hubem):** Zarejestruj nowy moduł w tablicy `appsData` w głównym pliku `index.html` (kategoria: *Rynki i konkurencja / Industrial organization*) i zaktualizuj `ECONLAB_MANIFEST.md`.