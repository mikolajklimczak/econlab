# EconLab: Government Intervention in Markets / Wpływ państwa na rynek

**Specyfikacja modułu i wsad architektoniczny (zgodny z `ECONLAB_MANIFEST.md`)**

* **Katalog modułu:** `government-intervention/`
* **Plik główny:** `government-intervention/index.html` (pojedynczy plik HTML)
* **Przedmiot / kategoria w Hubie:** Mikroekonomia (*Microeconomics*)
* **Języki:** Angielski (`en` – domyślny) oraz polski (`pl`), przełączane na żywo z zapisem pod kluczem `econlab:lang`.
* **Autor i metryka:** Mikołaj Klimczak (`https://orcid.org/0000-0003-4761-3421`) przy wsparciu asystenta AI.

---

## 1. Architektura zakładek i rozkład materiału

Zgodnie z kanoniczną kolejnością EconLab moduł składa się z **6 zakładek**:
`Introduction` $\to$ `Welfare & incidence` $\to$ `Instruments & limits` $\to$ `Laboratory` $\to$ `Tasks` $\to$ `Quiz`
*(PL: `Wprowadzenie`* $\to$ *`Dobrobyt i obciążenie`* $\to$ *`Instrumenty i granice`* $\to$ *`Laboratorium`* $\to$ *`Zadania`* $\to$ *`Quiz`)*

### 1.1. Zakładka 1: `Introduction` / `Wprowadzenie`

Cel dydaktyczny: uporządkowanie podstawowych instrumentów interwencji państwowej w konkurencyjny rynek, wyjaśnienie ich bezpośrednich skutków cenowych i ilościowych oraz intuicyjne wprowadzenie pojęcia klina między ceną płaconą a otrzymywaną.

**Zakres merytoryczny (fundamenty):**

* **Ceny regulowane – cena maksymalna (**$P_{\max}$**):** ustawienie wiążące ($P_{\max} < P^*$) kontra niewiążące ($P_{\max} \ge P^*$).
* **Niedobór rynkowy (*shortage*) i alokacja pozacenowa:** kolejki, racjonowanie, losowanie, faworyzowanie stałych klientów, spadek jakości.
* **Ceny regulowane – cena minimalna (**$P_{\min}$**):** ustawienie wiążące ($P_{\min} > P^*$) kontra niewiążące ($P_{\min} \le P^*$) na przykładzie płacy minimalnej i cen skupu.
* **Nadwyżka podaży (*surplus*) i koszt jej zagospodarowania:** niesprzedane zasoby, bezrobocie strukturalne, interwencyjny skup i magazynowanie.
* **Obciążenie podatkiem jednostkowym (**$t$**):** różnica między formalnym płatnikiem podatku (nałożenie na sprzedawcę vs. na kupującego) a ekonomicznym ciężarem podatku.
* **Subsydia (dopłaty) jednostkowe (**$s$**):** obniżenie ceny płaconej przez kupującego i podniesienie ceny otrzymywanej przez sprzedającego, przesunięcie krzywych i obciążenie budżetu.
* **Klin podatkowy i klin regulacyjny (*price wedge*):** wspólny mianownik interwencji – rozdzielenie ceny płaconą przez nabywcę ($P_B$) i ceny otrzymywanej przez sprzedawcę ($P_S$), gdzie $P_B - P_S = t$ (lub $-s$).

**Układ karty `Introduction`:**

1. Karta powitalna (*Hero banner*) z zarysem roli państwa w gospodarce rynkowej i zakresem symulatora.
2. Sekcja 1: Ceny urzędowe – cena maksymalna i cena minimalna (z czytelną tabelą porównawczą warunków wiążących i niewiążących).
3. Sekcja 2: Podatki pośrednie i subsydia – mechanizm klina i niezależność ekonomicznego obciążenia podatkiem od formalnego płatnika.
4. Szybka nawigacja CTA do `Dobrobyt i obciążenie` oraz `Laboratorium`.

### 1.2. Zakładka 2: `Welfare & incidence` / `Dobrobyt i obciążenie`

Cel dydaktyczny: bezpośrednie przygotowanie analityczne i wykresowe do Laboratorium – pokazanie, jak interwencje wpływają na nadwyżkę konsumenta ($CS$), nadwyżkę producenta ($PS$), dochody/wydatki budżetu, zbędną stratę społeczną ($DWL$) oraz podział ciężaru podatku między strony rynku.

**Zakres merytoryczny (analiza dobrobytu i elastyczności):**

* **Nieefektywność alokacyjna i zbędna strata społeczna (**$DWL$**) przy cenach regulowanych:** spadek wolumenu wymiany do $Q_{\text{reg}} < Q^*$ i utrata wzajemnie korzystnych transakcji.
* **Rola elastyczności cenowych popytu (**$|\varepsilon_D|$**) i podaży (**$\varepsilon_S$**) w podziale obciążenia podatkiem:** podział ciężaru podatku zgodnie z regułą: większą część płaci strona mniej elastyczna ($\Delta P_B / t = \varepsilon_S / (\varepsilon_S + |\varepsilon_D|)$).
* **Podatek *ad valorem* (procentowy) a podatek jednostkowy (kwotowy):** różnica między równoległym przesunięciem krzywej a obrotem (zmianą nachylenia) oraz wpływem na wyższe przedziały cenowe.
* **Zbędna strata społeczna (**$DWL$**) opodatkowania:** trójkąt Harbergera ($DWL = \frac{1}{2} \cdot t \cdot \Delta Q$) i kwadratowy wzrost straty przy podwajaniu stawki podatkowej.
* **Zbędna strata społeczna (**$DWL$**) subsydiowania i nadprodukcja:** powstawanie transakcji powyżej $Q^*$, dla których koszt krańcowy przewyższa gotowość konsumentów do zapłaty ($MC > WTP$).
* **Analiza wrażliwości na kształt krzywych:** kiedy podatek generuje wysokie wpływy budżetowe przy niskim $DWL$, a kiedy gwałtownie kurczy rynek.

**Układ zakładki `Welfare & incidence`:**
Przejrzyste karty merytoryczne łączące intuicję wykresową ze wzorami (opcjonalnie z lekkim przełącznikiem widoku *Ujęcie intuicyjne* / *Ujęcie formalne*, bez sztucznego rozbudowywania sekcji).

### 1.3. Zakładka 3: `Instruments & limits` / `Instrumenty i granice`

Cel dydaktyczny: rozszerzenie analizy na inne narzędzia regulacyjne i handlowe oraz pokazanie praktycznych ograniczeń i skutków ubocznych interwencji państwa.

**Zakres merytoryczny (rozszerzenia regulacyjne i praktyka):**

* **Kwoty produkcyjne i limity ilościowe:** administracyjne ograniczenie podaży ($Q_{\text{quota}} < Q^*$), tworzenie renty kwotowej / licencyjnej oraz analogia do ceny minimalnej.
* **Cła importowe i kontyngenty w małej gospodarce otwartej:** porównanie ceny światowej $P_W$ z ceną z cłem $P_W + t$, wpływ na produkcję krajową, import, wpływy celne i dwa trójkąty $DWL$.
* **Podatek fiskalny a podatek korygujący (pigouviański):** rozróżnienie między podatkiem zakłócającym sprawny rynek a podatkiem internalizującym negatywne efekty zewnętrzne (akcyza, emisje).
* **Redystrybucja a efektywność (*equity vs. efficiency trade-off*):** transfer nadwyżki między grupami przy jednoczesnym zmniejszeniu całkowitego tortu ($CS + PS$).
* **Zawodność rynku jako przesłanka interwencji:** kiedy interwencja poprawia alokację (efekty zewnętrzne, siła rynkowa, asymetria informacji, dobra publiczne).
* **Zawodność państwa (*government failure*) i skutki uboczne:** czarny rynek, spadek jakości produktów przy zamrożeniu cen, koszty administracyjne i pogoń za rentą (*rent-seeking*).
* **Krótki a długi okres w reakcji na interwencję:** wzrost elastyczności popytu i podaży w długim horyzoncie (np. rynek najmu mieszkań i kontrola czynszów).

**Układ zakładki `Instruments & limits`:**
Dwie spójne karty tematyczne (1. *Kwoty, cła i podatki korygujące*, 2. *Granice skuteczności regulacji i horyzont czasowy*) uzupełnione krótkim mini-testem intuicji (3–4 kazusy decyzyjne z natychmiastową informacją zwrotną).

### 1.4. Zakładka 4: `Laboratory` / `Laboratorium`

**Laboratorium** stanowi jedną główną zakładkę w nagłówku, a u jego góry znajduje się **biała karta nagłówkowa z przełącznikiem segmentowym** pozwalającym studentowi płynnie przełączać się między dwoma odrębnymi silnikami symulacyjnymi:

#### Tryb 1: `1. Price controls` / `1. Ceny urzędowe`

Badanie bezpośredniej regulacji cenowej na liniowym rynku popytu i podaży:

$$
P_D(Q) = a - bQ, \qquad P_S(Q) = c + dQ
$$

* **Kontrolki w lewej kolumnie (`lg:col-span-4`):**
  * Przełącznik rodzaju regulacji: `Brak (wolny rynek)` / `Cena maksymalna (P_max)` / `Cena minimalna (P_min)`.
  * Suwak poziomu ceny regulowanej $P_{\text{reg}} \in [5, 95]$ (krok `1`).
  * Suwaki nachylenia i położenia krzywych: nachylenie popytu $b \in [0.5, 2.0]$, nachylenie podaży $d \in [0.5, 2.0]$ oraz przesunięcie popytu $a \in [70, 120]$.
  * Gotowe scenariusze (*Presets*):
    1. *Kontrola czynszów – krótki okres* (sztywna podaż, wiążące $P_{\max}$).
    2. *Kontrola czynszów – długi okres* (elastyczna podaż, pogłębiony niedobór).
    3. *Płaca minimalna powyżej równowagi* (wiążące $P_{\min}$, nadwyżka podaży pracy).
    4. *Niewiążąca cena maksymalna* ($P_{\max} > P^*$, brak wpływu na rynek).
* **Wykres SVG (`lg:col-span-8`):**
  * Krzywa popytu $D$ i podaży $S$, punkt równowagi wolnorynkowej $E^*(Q^*, P^*)$.
  * Pozioma linia ceny regulowanej $P_{\text{reg}}$ z rzutowaniem wielkości popytu $Q_D(P_{\text{reg}})$ i wielkości podaży $Q_S(P_{\text{reg}})$ na oś $Q$.
  * Wyraźna klamra pozioma na osi $Q$ pokazująca dokładną wielkość **niedoboru** ($Q_D - Q_S$) lub **nadwyżki** ($Q_S - Q_D$).
  * Zacieniowane wielokąty dobrobytu: nadwyżka konsumenta ($CS$), nadwyżka producenta ($PS$) oraz trójkąt zbędnej straty społecznej ($DWL$) ograniczony rzeczywistym wolumenem wymiany $Q_{\text{traded}} = \min(Q_D, Q_S)$.
* **Kafelki KPI i wyprowadzenie algebraiczne:**
  * Status regulacji (`Wiążąca` / `Niewiążąca`), wolumen transakcji $Q_{\text{traded}}$, wielkość niedoboru lub nadwyżki, zmiana $\Delta CS$, zmiana $\Delta PS$ oraz zbędna strata społeczna $DWL$.
  * Krok po kroku: obliczenie $Q_D$, $Q_S$, nierównowagi oraz pola trójkąta $DWL$ na bieżących liczbach.

#### Tryb 2: `2. Taxes and subsidies` / `2. Podatki i subsydia`

Badanie opodatkowania pośredniego, podziału obciążenia podatkiem i subsydiów jednostkowych:

* **Kontrolki w lewej kolumnie (`lg:col-span-4`):**
  * Przełącznik instrumentu: `Podatek jednostkowy (t)` vs. `Subsydium jednostkowe (s)`.
  * Przełącznik formalnego podmiotu (strony ustawowej): `Nałożony na sprzedawców` vs. `Nałożony na kupujących` (pozwala studentowi na żywo udowodnić, że punkt równowagi, klin $P_B - P_S$, obciążenie obu stron oraz $DWL$ są identyczne niezależnie od formalnego płatnika).
  * Suwak stawki podatku $t \in [0, 40]$ lub subsydium $s \in [0, 40]$ (krok `1`).
  * Suwaki elastyczności / nachylenia popytu $b$ oraz podaży $d$.
  * Gotowe scenariusze (*Presets*):
    1. *Sztywny popyt (np. paliwo / wyroby tytoniowe)* – niemal całe obciążenie podatkiem przerzucone na konsumentów, wysokie wpływy budżetowe.
    2. *Sztywna podaż w krótkim okresie* – większość obciążenia ponoszą producenci.
    3. *Podatek zrównoważony (równe nachylenia)* – podział obciążenia 50% / 50%.
    4. *Dopłata do zakupu (subsydium)* – klin $P_S > P_B$, koszt budżetowy i trójkąt nadprodukcji $DWL$.
* **Wykres SVG (`lg:col-span-8`):**
  * Wyjściowe krzywe $D$ i $S$, przesunięta krzywa ($S + t$ lub $D - t$, analogicznie dla $s$) oraz pionowy odcinek **klina** łączący cenę płaconą przez kupującego $P_B$ z ceną otrzymywaną przez sprzedawcę $P_S$ przy nowym wolumenie $Q_1$.
  * Podział prostokąta wpływów budżetowych ($T = t \cdot Q_1$) na dwie barwne części: **część obciążającą konsumentów** $(P_B - P^*) \cdot Q_1$ oraz **część obciążającą producentów** $(P^* - P_S) \cdot Q_1$.
  * Trójkąt zbędnej straty społecznej ($DWL$) po prawej stronie od $Q_1$ (lub dla subsydium: trójkąt straty z nadprodukcji po prawej stronie od $Q^*$).
* **Kafelki KPI i wyprowadzenie algebraiczne:**
  * Cena płaconą $P_B$, cena otrzymywana $P_S$, nowy wolumen $Q_1$, procentowy udział konsumentów i producentów w obciążeniu podatkiem, dochody (lub wydatki) budżetu państwa oraz zbędna strata społeczna $DWL$.
  * Krok po kroku: wyznaczenie $Q_1$, $P_B$, $P_S$, podziału obciążenia podatkiem na podstawie elastyczności punktowych w równowadze oraz wzoru na $DWL$.

### 1.5. Zakładka 5: `Tasks` / `Zadania`

U góry zakładki znajduje się biała karta nagłówkowa z przełącznikiem segmentowym 3 zadań interaktywnych (wzorowana na `monopoly-and-market-power/index.html`) oraz na dole karta słownika oznaczeń (`grid-cols-1 sm:grid-cols-2 lg:grid-cols-4`).

1. **Zadanie 1 `[Ceny regulowane]` – Audyt ceny urzędowej i skutków alokacyjnych:**
   * 4 realistyczne studia przypadków (np. limit cenowy na bilety komunikacji, cena maksymalna na leki podstawowe, płaca minimalna w branży gastronomicznej, cena skupu zboża powyżej ceny rynkowej – w tym jeden przypadek ceny niewiążącej jako pułapka sprawdzająca czujność studenta).
   * Student najpierw wskazuje, czy interwencja jest wiążąca, a następnie oblicza i wpisuje (z małą tolerancją numeryczną): wielkość niedoboru lub nadwyżki oraz wartość zbędnej straty społecznej ($DWL$).
   * Po zatwierdzeniu wyświetla się mały wykres podglądowy SVG dla danego przypadku oraz pełne rozwiązanie krok po kroku w KaTeX.
2. **Zadanie 2 `[Obciążenie podatkiem]` – Kto naprawdę płaci podatek?:**
   * 4 zróżnicowane rynki o odmiennej relacji elastyczności popytu i podaży (np. lokalny rynek najmu krótkoterminowego, rynek benzyny, rynek luksusowych jachtów, rynek sezonowych owoców).
   * Student analizuje wpływ wprowadzenia podatku jednostkowego (lub zmiany podmiotu zobowiązanego z nabywcy na sprzedawcę), oblicza nową cenę brutto $P_B$, cenę netto $P_S$, procentowy udział konsumenta w obciążeniu podatkiem oraz dochody budżetowe.
   * Porównanie przewidywań studenta z rozkładem prostokąta podatkowego i obliczeniami w KaTeX.
3. **Zadanie 3 `[Symulator polityki]` – Budżet państwa kontra dobrobyt społeczny:**
   * Zadanie decyzyjno-optymalizacyjne z interaktywnym wykresem SVG i suwakiem stawki podatkowej $t$ (lub kwoty produkcyjnej).
   * Student wciela się w doradcę Ministerstwa Finansów i ma osiągnąć konkretny cel fiskalny (np. zebrać co najmniej określoną kwotę wpływów budżetowych) przy jednoczesnym utrzymaniu zbędnej straty społecznej ($DWL$) poniżej zadanego progu – lub wybiera między dwoma rynkami, aby zminimalizować zniekształcenie przy tym samym dochodzie budżetu (intuicja reguły Ramseya).

### 1.6. Zakładka 6: `Quiz`

* **16 pytań jednokrotnego wyboru** (dwujęzycznych EN/PL) przekrojowo weryfikujących materiał modułu:
  * warunki wiążącej i niewiążącej ceny maksymalnej oraz minimalnej,
  * niedobór, nadwyżka i mechanizmy racjonowania pozacenowego,
  * dlaczego przesunięcie formalnego obowiązku podatkowego z producenta na konsumenta nie zmienia podziału obciążenia podatkiem,
  * reguła elastyczności w podziale obciążenia podatkiem,
  * obliczanie $DWL$ dla podatku i ceny regulowanej oraz efekt podwojenia stawki podatkowej ($4\times DWL$),
  * różnica między podatkiem fiskalnym, *ad valorem*, podatkiem pigouviańskim, subsydium, kwotą produkcyjną i cłem importowym,
  * porównanie skutków regulacji w krótkim i długim okresie.
* Tasowanie opcji odpowiedzi algorytmem Fishera–Yatesa, jawne pole poprawnej odpowiedzi (`answer`), pełne zachowanie stanu przy zmianie języka EN/PL oraz przycisk restartu sesji.

---

## 2. Standardy techniczne i językowe (`ECONLAB_MANIFEST.md`)

1. **Struktura pliku:** pojedynczy autonomiczny plik `government-intervention/index.html`, Tailwind CSS v3 z CDN (paleta `brand` oparta na `#00a8b5` i `#0e2b46`), Google Fonts (`Inter`, `Outfit`), KaTeX `0.16.10` (`defer`, `crossorigin="anonymous"`), brak zewnętrznych bibliotek wykresów (czyste SVG w Vanilla JS).
2. **Nawigacja i stopka:** dwupoziomowy nagłówek z logo `../econlab_poziomo_v2.png` (z `onerror`), linkiem powrotnym `../index.html` (`data-i18n="back_to_hub"`), linkiem do profilu ORCID autora, chowającą się górną belką przy przewijaniu w dół oraz przyklejonym dolnym paskiem 6 zakładek i przełącznikiem EN/PL.
3. **Stan języka:** odczyt i zapis pod kluczem `localStorage` `'econlab:lang'` (domyślnie `'en'`, wewnątrz bloków `try { ... } catch (e) {}`), synchronizacja `document.documentElement.lang`, pełne zachowanie stanu suwaków, podzakładek, zadań i quizu po przełączeniu języka.
4. **Nagłówki i legendy wykresów:** zgodne z konwencją EconLab – etykieta trybu, zwięzły tytuł, krótki podtytuł oraz zwarta legenda odwzorowująca dokładnie kolory, style linii i zacieniowania widoczne na rysunku SVG, z ochroną krótkich wyrażeń (`whitespace-nowrap`).
5. **Typografia i styl językowy:** wyłącznie *Sentence case* w nagłówkach, przyciskach i etykietach, brak surowych podkreśleń `_` w widocznym tekście UI (wyłącznie `<sub>`/`<sup>` w HTML, `<tspan baseline-shift="sub">` w SVG oraz KaTeX), półpauzy (`–`) ze spacjami zamiast pauz (`—`), proste czasowniki (`jest`/`to`/`ma`) i brak słownictwa z listy zakazanej.

---

## 3. Plan wdrożenia w Antigravity (2 etapy)

1. **Etap A (rdzeń aplikacji):** utworzenie `government-intervention/index.html` z pełnym nagłówkiem, stopką, dwujęzycznością `econlab:lang` oraz kompletnymi zakładkami `Introduction`, `Welfare & incidence`, `Instruments & limits` (z mini-testem intuicji) i `Laboratory` (oba tryby: `Ceny urzędowe` oraz `Podatki i subsydia` z wykresem SVG, KPI i wyprowadzeniami). Zakładki `Tasks` i `Quiz` jako czyste kontenery robocze.
2. **Etap B (zadania, quiz i podpięcie do Hubu):** wdrożenie 3 zadań interaktywnych ze słownikiem oznaczeń, 16-pytaniowego quizu, dopisanie wpisu do `index.html` (Hub – kategoria Mikroekonomia) oraz aktualizacja `ECONLAB_MANIFEST.md`.