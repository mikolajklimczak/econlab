# Specyfikacja modułu EconLab: Income Elasticity of Demand (Elastyczność dochodowa popytu)

Dokument określa założenia merytoryczne, strukturę dydaktyczną oraz wymagania architektoniczne dla modułu **Income Elasticity of Demand / Elastyczność dochodowa popytu** w projekcie **EconLab** (katalog roboczy: `income-elasticity-of-demand/index.html`).

## 1. Architektura zakładek (6 zakładek dydaktycznych)

Moduł rozwija kanoniczną ścieżkę EconLab (od definicji i intuicji, przez pogłębione zależności i zastosowania gospodarcze, po interaktywne eksperymenty i weryfikację wiedzy):

1. **Introduction / Wprowadzenie** — definicja, wzory, klasyfikacja dóbr oraz odróżnienie od elastyczności cenowej.

2. **Deeper mechanisms / Pogłębione mechanizmy** *(alternatywnie: **Engel curves & budget / Krzywa Engla i budżet**)* — przystępne rozbicie na dwa tory (intuicyjny i formalny) wyjaśniające krzywą Engla, strukturę wydatków oraz związek z efektem dochodowym.

3. **In practice / W praktyce** — zastosowania biznesowe, makroekonomiczne i empiryczne (cykl koniunkturalny, polityka fiskalna, prognozowanie, pułapki estymacji).

4. **Laboratory / Laboratorium** — jednowidokowy symulator z przełącznikiem segmentowym: **1. Elastyczność punktowa** vs **2. Elastyczność łukowa** oraz zsynchronizowanym układem dwóch wykresów SVG (krzywa Engla + rynkowa krzywa popytu).

5. **Tasks / Zadania** — 3 interaktywne zadania decyzyjno-analityczne z jawnymi plakietkami metody pomiaru.

6. **Quiz** — 18 pytań jednokrotnego wyboru z losowaniem opcji (algorytm Fishera–Yatesa) i zachowaniem stanu przy zmianie języka EN/PL.

## 2. Szczegółowy zakres merytoryczny poszczególnych zakładek

### 2.1. Zakładka 1: Introduction / Wprowadzenie

* **Karta powitalna:** zarys problemu — jak zmiana dochodu konsumenta przy stałych cenach (*ceteris paribus*) wpływa na wielkość popytu i strukturę koszyka zakupowego.

* **Definicja i wzór procentowy:** bezmiarowy wskaźnik reakcji wielkości popytu na względną zmianę dochodu:
  

  $$
  E_I = \frac{\%\Delta Q_D}{\%\Delta I}
  $$

* **Różnica między elastycznością punktową a łukową (tabela decyzyjna „Kiedy wybrać którą metodę?”):**

  * **Elastyczność punktowa (**$E_{I,\text{pkt}}$ **/** $E_{I,\text{point}}$**):** wyznaczana w jednym punkcie na ciągłej krzywej Engla dla marginalnej zmiany dochodu:
    

    $$
    E_{I,\text{pkt}} = \frac{dQ_D}{dI} \cdot \frac{I}{Q_D}
    $$

  * **Elastyczność łukowa (**$E_{I,\text{łuk}}$ **/** $E_{I,\text{arc}}$**):** wyznaczana metodą punktu środkowego między dwiema obserwacjami $(I_1, Q_1)$ i $(I_2, Q_2)$, eliminująca asymetrię kierunku zmiany:
    

    $$
    E_{I,\text{łuk}} = \frac{Q_2 - Q_1}{\bar{Q}} \div \frac{I_2 - I_1}{\bar{I}}, \quad \text{gdzie } \bar{I} = \frac{I_1 + I_2}{2}, \; \bar{Q} = \frac{Q_1 + Q_2}{2}
    $$

* **Znak elastyczności i klasyfikacja główna:**

  * $E_I > 0$: **dobro normalne** (popyt rośnie wraz ze wzrostem dochodu).

  * $E_I < 0$: **dobro podrzędne / niższego rzędu** (popyt spada wraz ze wzrostem dochodu).

* **Podział dóbr normalnych:**

  * $0 < E_I < 1$: **dobro podstawowe** (popyt rośnie wolniej niż dochód).

  * $E_I > 1$: **dobro luksusowe** (popyt rośnie szybciej niż dochód).

* **Przypadek graniczny (**$E_I = 0$**):** dobro doskonale niewrażliwe na zmiany dochodu w danym przedziale (np. sól, podstawowe leki ratujące życie) oraz przypadek progowy $E_I = 1$ (wzrost popytu proporcjonalny do dochodu).

* **Elastyczność cenowa a dochodowa (zestawienie porównawcze):**

  * Różnica w bodźcu (zmiana ceny własnej $P$ vs zmiana dochodu $I$).

  * Interpretacja znaku (dla popytu cenowego znak jest niemal zawsze ujemny i badamy głównie moduł $\vert{}E_p\vert{}$; dla popytu dochodowego znak decyduje o typie dobra).

  * Efekt na wykresie rynkowym $P(Q)$: ruch wzdłuż krzywej popytu (dla ceny) vs przesunięcie całej krzywej popytu w prawo lub w lewo (dla dochodu).

### 2.2. Zakładka 2: Deeper mechanisms / Pogłębione mechanizmy

*Nazwa zakładki celowo unika słowa „teoria”, kierując uwagę studenta na zrozumienie mechanizmów stojących za liczbami. Wewnątrz zakładki znajduje się dwupozycyjny przełącznik toru: **Tor intuicyjny** (pierwsze 3 punkty, oparte na przykładach i prostych wizualizacjach) oraz **Tor formalny** (kolejne 3 punkty z pełnym zapisem matematycznym).*

#### Tor A — Intuicja i zachowania konsumenta

1. **Krzywa Engla:** wykres zależności ilości nabywanego dobra (lub wydatków na nie) od dochodu $I$ przy stałych cenach. Pokazanie, jak nachylenie krzywej Engla (rosnące, malejące, wypukłe, wklęsłe) odpowiada znakowi i wartości $E_I$.

2. **Dobro podrzędne a zła jakość:** rozwianie najczęstszego błędu studenckiego. Wyjaśnienie, że „podrzędność” jest relacją ekonomiczną (konsument zastępuje dobro tańsze droższym odpowiednikiem, gdy go na to stać — np. komunikacja miejska vs samochód, makaron instant vs świeże dania), a nie oceną techniczną czy brakiem użyteczności.

3. **Zmienność elastyczności wzdłuż ścieżki dochodu:** pokazanie, że kategoria dobra nie jest jego cechą wrodzoną, lecz zależy od poziomu zamożności. Przy niskim dochodzie dobro bywa luksusowe ($E_I > 1$), przy średnim staje się podstawowe ($0 < E_I < 1$), a powyżej pewnego progu może przejść w dobro podrzędne ($E_I < 0$).

#### Tor B — Ujęcie budżetowe i mikroekonomiczne

4. **Udział w wydatkach (*budget share*) a elastyczność dochodowa:** zdefiniowanie udziału dobra w budżecie jako $s_i = \frac{P_i Q_i}{I}$. Wyprowadzenie zasady:

   * jeśli $E_{I,i} > 1$ (dobro luksusowe), udział $s_i$ rośnie wraz ze wzrostem dochodu;

   * jeśli $0 \le E_{I,i} < 1$ (dobro podstawowe), udział $s_i$ maleje wraz ze wzrostem dochodu (prawo Engla dla wydatków na żywność);

   * jeśli $E_{I,i} < 0$ (dobro podrzędne), udział $s_i$ spada gwałtownie.

5. **Ograniczenie budżetowe (warunek dodawania / *Engel aggregation*):** ponieważ suma wydatków wyczerpuje budżet ($\sum_i P_i Q_i = I$), średnia ważona elastyczności dochodowych wszystkich dóbr w koszyku musi równać się jedności:
   

   $$
   \sum_{i=1}^{n} s_i E_{I,i} = 1
   $$

   
   *Wniosek dydaktyczny:* nie wszystkie dobra w koszyku konsumenta mogą być jednocześnie dobrami luksusowymi ani jednocześnie dobrami podstawowymi.

6. **Równanie Słuckiego, efekt dochodowy i odesłanie do modułu powiązanego:** połączenie reakcji dochodowej z reakcją cenową. Wzór w postaci elastyczności:
   

   $$
   E_{p,i} = E_{p,i}^{\text{Hicks}} - s_i E_{I,i}
   $$

   
   Wyjaśnienie, dlaczego dla dóbr o małym udziale w budżecie ($s_i \approx 0$) efekt dochodowy jest pomijalny, a dla dóbr podrzędnych ($E_{I,i} < 0$) o dużym udziale w budżecie ujemny wyraz $-s_i E_{I,i}$ osłabia reakcję cenową (w skrajnym przypadku prowadząc do paradoksu Giffena).

   * **Odesłanie interaktywne (karta / przycisk CTA na dole punktu 6):** bezpośredni link względny `../substitution-and-income-effects/index.html` zachęcający studenta do przećwiczenia geometrycznej dekompozycji na efekt substytucyjny i dochodowy dla dóbr normalnych, podrzędnych oraz dobra Giffena w module **Efekt substytucyjny i dochodowy** (*Substitution & income effects*).

### 2.3. Zakładka 3: In practice / W praktyce

Układ 5 interaktywnych kart tematycznych (każda z krótkim studium przypadku i wnioskiem decyzyjnym):

1. **Przychody z różnych rodzajów dóbr a cykl koniunkturalny (w tym kryzys i inflacja):**

   * Dlaczego producenci dóbr luksusowych ($E_I > 1$, np. turystyka zagraniczna, elektronika premium) notują silny wzrost przychodów w fazie ekspansji i gwałtowny spadek w recesji.

   * Rola dóbr podrzędnych ($E_I < 0$) w warunkach spadku realnych dochodów lub wysokiej inflacji (wzrost popytu na marki własne sieci handlowych, tańsze zamienniki żywnościowe, transport zbiorowy).

2. **Dywersyfikacja portfela produktów, planowanie asortymentu i wejście na nowe rynki:**

   * Budowanie portfela marek łączącego linie ekonomiczne/podstawowe (stabilizator przychodów w kryzysie) oraz linie premium (motor wzrostu w okresie koniunktury).

   * Dopasowanie oferty do struktury dochodowej gospodarki przy ekspansji zagranicznej (rynki rozwijające się z szybko rosnącą klasą średnią vs dojrzałe gospodarki o wysokim nasyceniu).

3. **Polityka podatków pośrednich i transfery socjalne:**

   * Ocena skutków zmian stawek VAT lub akcyzy na dobra o różnym $E_I$ (opodatkowanie dóbr podstawowych o niskim $E_I$ uderza silniej w gospodarstwa o niższych dochodach; wyższe stawki na dobra luksusowe pełnią funkcję redystrybucyjną).

   * Przewidywanie struktury wydatków po wprowadzeniu transferów socjalnych lub obniżce PIT (na jakie kategorie dóbr trafi krańcowa złotówka z dodatkowego dochodu).

4. **Prognozowanie popytu:**

   * Wykorzystanie prognoz wzrostu PKB per capita i realnych wynagrodzeń do szacowania przyszłego popytu w sektorach takich jak energetyka, mieszkalnictwo, ochrona zdrowia czy usługi cyfrowe: $\%\Delta Q_D \approx E_I \cdot \%\Delta I$.

5. **Estymacja empiryczna i błędy pomiarowe:**

   * Trudności w szacowaniu $E_I$ z danych rynkowych: oddzielenie wpływu dochodu od jednoczesnych zmian cen relatywnych, zmian gustów oraz różnic demograficznych.

   * Rozróżnienie między **dochodem bieżącym** a **dochodem trwałym** (*permanent income hypothesis* Friedmana) — gospodarstwa domowe silniej dostosowują konsumpcję do trwałej zmiany dochodu niż do jednorazowej premii.

### 2.4. Zakładka 4: Laboratory / Laboratorium

U góry zakładki znajduje się biała karta z przełącznikiem segmentowym (wzorowanym na module elastyczności cenowej i monopolu):

* **1. Point elasticity / 1. Elastyczność punktowa**

* **2. Arc elasticity / 2. Elastyczność łukowa**

#### Wspólna architektura wizualna (2 zsynchronizowane panele SVG)

W prawej kolumnie (`lg:col-span-8`) student obserwuje jednocześnie **dwa powiązane wykresy**:

* **Wykres górny — Krzywa Engla** $Q(I)$**:** pokazuje wielkość popytu w funkcji dochodu (przy stałej cenie $P_0$), nachylenie krzywej, położenie badanych punktów oraz (w wariancie łukowym) cięciwę $AB$ i punkt środkowy $M(\bar{I}, \bar{Q})$.

* **Wykres dolny — Rynkowa krzywa popytu** $P(Q)$**:** pokazuje, jak zmiana dochodu z $I_1$ na $I_2$ **przesuwa całą krzywą popytu** (w prawo dla dobra normalnego, w lewo dla podrzędnego, brak przesunięcia dla $E_I = 0$) oraz wyznacza nową wielkość popytu przy stałej cenie $P_0$.

#### Panel 1: Elastyczność punktowa (`#lab-panel-point`)

* **Sterowanie (lewa kolumna):**

  * Wybór profilu krzywej Engla (presety): *Dobro podstawowe* (wklęsła krzywa Engla), *Dobro luksusowe* (wypukła krzywa Engla), *Dobro podrzędne* (opadająca krzywa Engla), *Krzywa odwróconego U* (dobro przechodzące z normalnego w podrzędne wraz ze wzrostem dochodu — ilustracja zmienności $E_I$ wzdłuż ścieżki dochodu!).

  * Suwak bieżącego dochodu $I$ (krok `step="1"`).

  * Suwak ceny rynkowej $P_0$ (krok `step="0.5"` lub `step="1"` — pokazuje wpływ ceny na przesunięcie krzywej Engla i udział wydatków w budżecie $s = \frac{P_0 Q}{I}$).

* **Metryki KPI i analityka:**

  * Wartość punktowa $E_{I,\text{pkt}}$ ze znakiem i klasyfikacją dobra.

  * Udział wydatków w budżecie $s$ (w %) oraz informacja, czy udział ten rośnie, czy maleje przy marginalnym wzroście dochodu.

  * Symulator szybkiego szoku dochodowego ($\pm 10\%$) z jawnym rozróżnieniem $E_{I,\text{pkt}}$ i $E_{I,\text{łuk}}$ oraz przyciskiem przenoszącym odcinek do Laboratorium łukowego.

  * Obliczenia krok po kroku w KaTeX ($dQ/dI$, podstawienie do wzoru punktowego, obliczenie $s$).

#### Panel 2: Elastyczność łukowa (`#lab-panel-arc`)

* **Dwa tryby wprowadzania danych (przełącznik w lewej kolumnie):**

  * **Tryb A — Dwa punkty na krzywej Engla:** suwaki dochodu początkowego $I_1$ i końcowego $I_2$ na wybranej krzywej Engla (wykres rysuje pełną krzywą Engla, cięciwę $AB$, punkt środkowy $M$ oraz przesunięcie krzywej popytu $D_1 \to D_2$ na dolnym panelu).

  * **Tryb B — Surowe obserwacje gospodarstw domowych / rynku:** 4 pola liczbowe $(I_1, Q_1)$ oraz $(I_2, Q_2)$ bez narzuconego wzoru krzywej + 4 gotowe presety empiryczne (np. wzrost wynagrodzeń a popyt na restauracje, spadek realnych dochodów w inflacji a zakup marek własnych, popyt na sól, komunikacja miejska). Wykres górny celowo rysuje wyłącznie punkty $A$, $B$, cięciwę i punkt środkowy $M$ (bez zgadywania kształtu całej krzywej).

* **Wspólne narzędzia eksperymentalne:**

  * Przycisk **Odwróć kierunek (**$A \leftrightarrow B$**)** — demonstruje, że wynik zwykłego wzoru procentowego ($E_{I,\text{baz}}$) zmienia się po odwróceniu kierunku zmiany dochodu, podczas gdy elastyczność łukowa ($E_{I,\text{łuk}}$) pozostaje identyczna.

  * Wyliczenie zmiany udziału w budżecie $\Delta s = s_2 - s_1$ przy stałej cenie $P_0$.

  * Obliczenia krok po kroku w KaTeX ($\bar{I}, \bar{Q}, \%\Delta Q_D, \%\Delta I, E_{I,\text{łuk}}$).

### 2.5. Zakładka 5: Tasks / Zadania (3 zadania interaktywne)

U góry zakładki znajduje się karta przełącznika segmentowego 3 zadań (wzorowana na `monopoly-and-market-power/index.html`). Każde zadanie posiada wyraźną plakietkę metody (`[Łukowa]`, `[Punktowa vs Łukowa]`, `[Budżet i prognoza]`).

#### Zadanie 1 `[Łukowa]` — Klasyfikacja dóbr i pułapka asymetrii dochodu

* **Mechanizm:** Student analizuje 4 realistyczne zestawy danych z badań budżetów gospodarstw domowych lub raportów sprzedaży z dwóch okresów (przełączane karty 1–4 z licznikiem postępu):

  1. Wzrost dochodu rozporządzalnego z `4000` do `5000` zł i wzrost wydatków/ilości na usługi turystyczne z `20` do `32` jednostek (dobro luksusowe, $E_{I,\text{łuk}} > 1$).

  2. Spadek realnego dochodu w okresie inflacji (`6000` $\to$ `5100` zł) i wzrost zakupu produktów marki własnej dyskontu (`40` $\to$ `46` szt.) — rozpoznanie dobra podrzędnego ($E_{I,\text{łuk}} < 0$).

  3. Dane mieszane: prognozowany wzrost realnych płac o `$\%\Delta I = +8\%$` oraz wzrost popytu na energię elektryczną w gospodarstwach domowych z `250` do `256` kWh (dobro podstawowe, $0 < E_{I,\text{łuk}} < 1$).

  4. Test asymetrii kierunku: odwrócenie kierunku zmiany z przypadku 1 (`5000` $\to$ `4000` zł) — student weryfikuje niezmienność $E_{I,\text{łuk}}$ względem zwykłego procentu $E_{I,\text{baz}}$.

* **Zadanie studenta:** Wyznacza wartość $E_{I,\text{łuk}}$ (wpis liczbowy z tolerancją $\pm 0.03$), wybiera klasyfikację dobra z listy rozwijanej (luksusowe / podstawowe / podrzędne / neutralne) oraz wskazuje kierunek zmiany udziału w budżecie $s$. Po zatwierdzeniu widzi pełne rozwiązanie krok po kroku w KaTeX.

#### Zadanie 2 `[Punktowa vs Łukowa]` — Ścieżka dochodu i zmiana charakteru dobra

* **Mechanizm:** Interaktywne ćwiczenie łączące krzywą Engla z doborem właściwej miary:

  * **Część A — Śledzenie ścieżki dochodu (wykres SVG + suwak):** Dana jest nieliniowa krzywa Engla $Q(I)$ (np. transport publiczny lub odzież budżetowa), która najpierw rośnie wypukle, potem wklęśle, a przy wysokich dochodach opada. Student przesuwa suwak dochodu i musi zlokalizować na wykresie 3 przedziały, w których to samo dobro jest kolejno: *luksusowe*, *podstawowe* oraz *podrzędne*, zatwierdzając swój wybór na podstawie bieżącego odczytu $E_{I,\text{pkt}}$.

  * **Część B — Diagnostyka metody (4 krótkie scenariusze):** Student przyporządkowuje 4 sytuacje analityczne do metody punktowej albo łukowej (np. „masz oszacowaną ekonometrycznie funkcję popytu $Q = 10 + 0{,}04I - 0{,}000002I^2$ i badasz wrażliwość przy $I = 5000$ zł” vs „porównujesz koszyk zakupowy przed i po podwyżce płacy minimalnej o 15%”).

#### Zadanie 3 `[Budżet i prognoza]` — Warunek dodawania Engla i prognozowanie sprzedaży

* **Mechanizm:** Dwuetapowe wyzwanie ilościowe dla analityka rynkowego i ekonomisty:

  * **Część A — Zagadka koszyka budżetowego (Engel aggregation):** Gospodarstwo domowe dzieli cały budżet między 3 grupy dóbr o znanych udziałach $s_1, s_2, s_3$ (sumujących się do $100\%$). Podane są elastyczności dochodowe dla dwóch pierwszych grup ($E_{I,1}$ oraz $E_{I,2}$). Student musi obliczyć brakującą elastyczność trzeciej grupy $E_{I,3}$ z warunku $\sum s_i E_{I,i} = 1$ i określić, jakim dobrem jest trzecia kategoria.

  * **Część B — Symulator portfela firmy w cyklu koniunkturalnym:** Student zarządza firmą posiadającą 3 linie produktowe (ekonomiczną $E_I = -0{,}4$, podstawową $E_I = 0{,}5$, premium $E_I = 1{,}8$). Dla zadanego szoku makroekonomicznego (np. recesja $\%\Delta I = -6\%$ lub boom $\%\Delta I = +10\%$) oblicza prognozowaną zmianę wolumenu każdej linii oraz dobiera strukturę produkcji, aby ustabilizować łączne przychody przedsiębiorstwa.

*Pod zakładką Zadania umieszczona zostaje stała karta „Wykaz oznaczeń” objaśniająca symbole:* $E_{I,\text{pkt}}$*,* $E_{I,\text{łuk}}$*,* $E_{I,\text{baz}}$*,* $I$*,* $\bar{I}$*,* $Q_D$*,* $\bar{Q}$*,* $s_i$*,* $E_p$*.*

### 2.6. Zakładka 6: Quiz

* **Liczba pytań:** 18 pytań jednokrotnego wyboru (dwujęzycznych EN/PL) z losowaniem kolejności opcji algorytmem Fishera–Yatesa i pełnym zachowaniem stanu przy przełączaniu języka.

* **Rozkład tematyczny pytań:**

  * 4 pytania o definicje, znak $E_I$ i klasyfikację dóbr (normalne, podstawowe, luksusowe, podrzędne, graniczne $E_I = 0$ i $E_I = 1$).

  * 4 pytania o obliczenia i wybór metody (punktowa vs łukowa, pułapka asymetrii bazy, obliczenia dla danych mieszanych).

  * 5 pytań o mechanizmy pogłębione (nachylenie krzywej Engla, dobro podrzędne a jakość, zmienność $E_I$ wzdłuż ścieżki dochodu, udział w wydatkach $s_i$, warunek dodawania $\sum s_i E_{I,i} = 1$, równanie Słuckiego).

  * 5 pytań o zastosowania praktyczne (cykl koniunkturalny, dywersyfikacja asortymentu, podatki pośrednie i transfery socjalne, prognozowanie popytu, dochód bieżący vs trwały).

## 3. Standard techniczny i językowy (zgodny z `ECONLAB_MANIFEST.md`)

* **Architektura pliku:** pojedynczy, autonomiczny plik `income-elasticity-of-demand/index.html` (Tailwind CSS v3 przez CDN, Google Fonts `Inter` i `Outfit`, KaTeX `0.16.10` z `defer`, czysty silnik wykresów SVG w Vanilla JS bez zewnętrznych bibliotek).

* **Dwujęzyczność i stan:** klucz `econlab:lang` w `localStorage` (domyślnie `'en'`), przełączanie języka `EN / PL` bez resetowania ustawień suwaków, wybranego laboratorium, postępu w zadaniach ani bieżącego pytania w quizie.

* **Notacja i typografia:** w HTML indeksy dolne jako `<sub>` (np. `E<sub>I,pkt</sub>`), w SVG `<tspan baseline-shift="sub">`, wzory w KaTeX; brak surowych podkreśleń `_` w widocznym tekście interfejsu.

* **Nagłówki i legendy wykresów:** układ dwukolumnowy bez zbędnych pionowych pustych przestrzeni, ochrona krótkich oznaczeń (np. `A → B`, `Q(I)`, `P(Q)`) przed sierotkami, wierne odwzorowanie stylów krzywych i punktów z rysunku SVG w legendzie.

* **Styl językowy:** pisownia *Sentence case* we wszystkich nagłówkach i przyciskach, proste czasowniki (*jest* / *to* / *ma*), półpauzy (`–`) ze spacjami zamiast pauz (`—`), brak słów z czarnej listy AI.

## 4. Podział wdrożenia w Antigravity na bezpieczne etapy

1. **Etap A (szkielet + 4 pierwsze zakładki):** utworzenie `income-elasticity-of-demand/index.html`, dwupoziomowy nagłówek i stopka, kompletne zakładki `Introduction`, `Deeper mechanisms` (z torem intuicyjnym, torem formalnym oraz linkiem `../substitution-and-income-effects/index.html` w punkcie 6), `In practice` oraz pełne `Laboratory` (wariant punktowy + wariant łukowy z Trybem A i Trybem B oraz zsynchronizowanymi wykresami SVG). Zakładki `Tasks` i `Quiz` jako czyste kontenery robocze.

2. **Etap B (zakładki `Tasks` i `Quiz`):** wdrożenie 3 interaktywnych zadań z przełącznikiem segmentowym oraz 18-pytaniowego Quizu z tasowaniem Fishera–Yatesa i zachowaniem stanu przy przełączaniu języka EN/PL.

3. **Etap C (integracja z Hubem i dokumentacją):** dopisanie modułu do `appsData` w głównym `index.html` oraz aktualizacja `ECONLAB_MANIFEST.md` (i usunięcie roboczego `INCOME_ELASTICITY_MANIFEST.md` przed wysłaniem na GitHub Pages).