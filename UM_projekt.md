# Wybrany temat projektu

**P4:** Przewidywanie szeregów czasowych z użyciem małych zbiorów

1. Zapoznać się z najnowszymi architekturami przewidywania szeregów czasowych (np. Temporal Convolutional Network, Temporal Fusion Transformer, TimesNet) i porównać ich osiągi ze standardowymi sieciami np. RNN / LSTM na małych zbiorach danych. Skupić się przede wszystkim na kompromisie między wydajnością a liczbą parametrów, jak również interpretowalnością wyników. Przygotować krótką prezentację na ten temat. (**zadanie 1**)
2. Wybrać dwie najbardziej obiecujące architektury dla małych zbiorów danych i przetestować je na wybranym przez siebie zbiorze treningowym. Wybór zbioru treningowego i problemu omówić z prowadzącym. (**zadanie 2**)
3. Zrobić analizę porównawczą architektur z poprzedniego zadania na wybranym, małym zbiorze treningowym. W przypadku dużych modeli przemyśleć użycie transferu uczenia (*transfer learning*). Porównać wyniki z sieciami RNN / LSTM, metodami nieparametrycznymi (np. procesy Gaussowskie) i/lub prostymi metodami autoregresywnymi tzn. ARIMA / SARIMA. (**zadanie 3**)
4. Na podstawie uzyskanej wiedzy i wyników z zadań wyżej, przygotować interaktywny minitutorial. We wnioskach omówić m.in. zasadność używania dużych modeli do przewidywania szeregów czasowych z użyciem małych zbiorów danych. (**zadanie 4**)

**Główny problem:** małe zbiory danych w szeregach czasowych, stosowanie wielkich modeli do małych danych często prowadzi do silnego przeuczenia.

---

## Zadanie 1: Prezentacja i analiza architektur

Przegląd literatury pod kątem architektur zaawansowanych (TimesNet, TFT, TCN), przegląd literatury pod kątem zastosowania szeregów czasowych na małych zbiorach (przeuczenie, regularyzacja) oraz modeli bazowych (RNN/LSTM, GP, ARIMA).

Prezentacja dotycząca kompromisu: liczba parametrów vs wydajność, dotycząca interpretowalności (np. mechanizmów atencji w TFT).

- **TCN** jako baseline, bardziej stabilny i szybszy w treningu niż LSTM/RNN przy mniejszej liczbie parametrów.
- **TimesNet** dobrze radzi sobie z wyłapywaniem wielookresowych zależności i często przewyższa klasyczne transformery na małych zbiorach.
- **TFT** – wbudowany mechanizm interpretowalności, sprawdzenie które zmienne wpływają na prognozę. Podatny na przeuczenie przy małych danych.

**Hipoteza:** Na małych danych architektury z silną indukcją przestrzenną/czasową (np. TCN, TimesNet) często wygrywają z czystym self-attention.

---

## Zadanie 2: Wybór architektur i zbioru danych

Pozyskanie i oczyszczenie zbioru mikrobiomu, preprocessing (imputacja, normalizacja), podział na zbiór treningowy i walidacyjny. Przygotowanie szkieletu kodu i uruchomienie dwóch architektur (TimesNet, TCN, TFT).

- TCN (prosta i skuteczna, odporna na over-fitting), TimesNet do wielowymiarowych i złożonych danych.
- Zbiór danych: jasna sezonowość / trend, ograniczona długość.

[The Inflammatory Bowel Disease Multi'omics Database](https://ibdmdb.org/) to główny zbiór z drugiego etapu amerykańskiego projektu *Human Microbiome Project (iHMP / HMP2)*.

Przez około rok naukowcy regularnie (mniej więcej co 2 tygodnie) pobierali próbki od ponad 100 osób – zarówno chorych na nieswoiste zapalenia jelit (choroba Leśniowskiego-Crohna, wrzodziejące zapalenie jelita grubego), jak i grupy kontrolnej (zdrowej).

Klasyczny przykład medycznych szeregów czasowych z małą liczbą próbek. Mamy niewielu pacjentów i krótkie sekwencje czasowe (kilkanaście–kilkadziesiąt pomiarów na osobę), ale za to ogromną liczbę zmiennych (setki gatunków bakterii).

### Statystyki zbioru

Pobrany zbiór:
- **1638 próbek**
- **572 gatunków bakterii**
- **liczba pacjentów: 130**
- **liczba pomiarów na pacjenta: 12.60 +/- 7.11**

Po odfiltrowaniu do przynajmniej 5 próbek na pacjenta:
- **1608 próbek**
- **561 gatunków bakterii (bez 11 nie występujących u pacjentów)**
- **liczba pacjentów: 107**
- **liczba pomiarów na pacjenta: 15.03 +/- 5.28**

### Pliki danych

- `taxonomic_profiles.tsv` (Skład flory bakteryjnej – cechy wejściowe) – Kolumny określają jaki procent całej flory stanowi konkretny gatunek bakterii. (Dokładne pomiary z uwagi na metagenomikę).
- `dysbiosis_scores.tsv` (Wskaźnik zaburzenia mikrobiomu – potencjalny cel predykcji) – liczba dysbiosis score, która określa jak bardzo skład bakterii danego pacjenta odbiega od normy zdrowego człowieka.
- `hmp2_metadata.csv` – próbka z id pacjenta, tygodniem, w którym została pobrana, jaką diagnozę ma pacjent.

### Preprocessing

- Zmiana nazwy kolumn (bakterii) z pełnego drzewa genealogicznego do nazwy konkretnych gatunków, odrzucenie poziomu szczepów.
- Połączenie tabel wyników próbki z pacjentem.
- Sortowanie chronologiczne.
- Odrzucenie pacjentów, którzy mieli mniej niż 5 pomiarów w czasie.
- Top 30–50 najczęstszych gatunków (a resztę zsumować jako `Other`), aby uniknąć uczenia modeli na czystym szumie

### Co ustalić jako zmienną celu w kroku

1. Przewidywanie wskaźnika dysbiozy w kolejnym kroku na podstawie historii składu bakterii (jedna zmienna na podstawie wielu cech).
2. Przewidywanie obfitości kilku najważniejszych gatunków bakterii (top 10–20 najczęstszych taksonów) w kolejnym tygodniu.

[### Potencjalna redukcja wymiarowości]: #

[Z ponad 570 gatunków bakterii większość to same zera (występują u pojedynczych osób). Czy możemy ograniczyć zbiór wejściowy do np.:]: #
[- ?]: #
[- Usuwać gatunki, które występują u maksymalnie kilku pacjentów (1, 2, …, 5).]: #
[- Usuwać gatunki, które nie występują na więcej niż 10% próbek. ]: #

---

## Zadanie 3: Analiza porównawcza i Transfer Learning

Wdrożenie i ewaluacja baselinów. Ewaluacja i strojenie modeli głębokich oraz próba zastosowania Transfer Learningu. Porównanie wyników pod kątem metryk. Interpretowalność tych modeli.

- **Baseline:** (S)ARIMA, procesy gaussowskie.
- **Proste sieci:** LSTM / GRU.
- **Zaawansowane architektury z punktu 2:** TCN, TimesNet.
- **Transfer Learning:** Gotowy model z HuggingFace, lub modele zerostopowe, dociążane.
- **Metryki:** MAE, RMSE, MAPE, czas uczenia / liczba parametrów / zapotrzebowanie na pamięć / wrażliwość na rozmiar danych.

---

## Zadanie 4: Minitutorial i wnioski końcowe

Sprawdzenie spadku / wzrostu dokładności poszczególnych modeli na podstawie rozmiaru zbioru treningowego.

**Pytanie:** Czy na małe zbiory danych warto brać duże modele?

**Spodziewana odpowiedź:**
- Uczone od zera na małych zbiorach przegrywają z prostymi metodami (ARIMA, GP) lub prostymi sieciami (TCN, Linear Regression). Mają zbyt dużą pojemność i natychmiast ulegają przeuczeniu.
- Przy wykorzystaniu Transfer learningu i fine-tuningu modelu (dostrojonym do naszego problemu).

---

## Hipotezy z chata

Na małych zbiorach (takich jak podłużny mikrobiom pacjentów):

1. Duże Transformery (np. TFT) bez silnej regularyzacji lub pre-trainingu łatwo ulegają przeuczeniu (*overfitting*).
2. Modele operujące na konwolucjach (TimesNet, TCN) lub proste modele nieparametryczne (Gaussian Processes) często uzyskują lepsze wyniki lub porównywalne przy wielokrotnie mniejszym narzucie obliczeniowym.
3. Interpretowalność (np. znajomość tego, które taksony bakterii najbardziej wpływają na prognozę) jest na danych medycznych ważniejsza niż ułamek procenta wyższej dokładności.
