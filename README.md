# Bookie Data Analyst: modele finansowe dla afiliacji iGaming

**Autor:** Patryk Jarmużewski

Cztery projekty w Excelu z analityki partnerskiej (affiliate) w branży bukmacherskiej. Każdy plik to działający model na formułach: zmieniasz założenia, a wyniki, rekomendacje i wnioski przeliczają się automatycznie. Dane są **fikcyjne**.

## Projekty

| Plik | Pytanie biznesowe | Narzędzia i metody |
|---|---|---|
| [`Projekt_Bookie_A_CPA_vs_RevShare_vs_Hybryda.xlsx`](Projekt_Bookie_A_CPA_vs_RevShare_vs_Hybryda.xlsx) | Który model rozliczenia z bukmacherem (CPA, RevShare czy hybryda) daje więcej pieniędzy i kiedy zwraca się koszt pozyskania gracza? | Krzywa retencji, model miesięczny na 1 FTD, NPV, payback, próg opłacalności, scenariusze jakości graczy |
| [`Projekt_Bookie_B_Wybor_modelu_dla_3_partnerow.xlsx`](Projekt_Bookie_B_Wybor_modelu_dla_3_partnerow.xlsx) | Jaki model rozliczenia wybrać dla każdego z trzech partnerów i co to daje całemu portfelowi? | Analiza kohortowa (18 kohort), LTV 6M i 12M z ekstrapolacją, `SUMIFS`, `INDEX/MATCH`, koncentracja zysku |
| [`Projekt_Bookie_C_Forecast_12_miesiecy_3_scenariusze.xlsx`](Projekt_Bookie_C_Forecast_12_miesiecy_3_scenariusze.xlsx) | Ile prowizji zarobimy w kolejnych 12 miesiącach? | Indeks sezonowości z 24 miesięcy historii (z wyłączeniem mundialu 2026), trend, wydarzenia sportowe, scenariusz bazowy, optymistyczny i pesymistyczny, wrażliwość |
| [`Projekt_Bookie_D_Analiza_rozbieznosci_PVM.xlsx`](Projekt_Bookie_D_Analiza_rozbieznosci_PVM.xlsx) | Dlaczego prowizja w III kwartale różni się od planu i co zrobić z każdym partnerem? | Analiza odchyleń PVM: efekt ruchu, jakości graczy (NGR/FTD), stawki i korekt jednorazowych, kontrola sumy |

## Najważniejsze wnioski

- **A:** przy założonej retencji najlepszy jest **CPA**. Daje 150 zł prowizji na gracza, czyli 80 zł zysku po koszcie pozyskania. RevShare daje ok. 69 zł (zysk lekko ujemny), a hybryda ok. 84 zł. RevShare wygrywa dopiero przy wyraźnie bardziej wartościowych graczach, a model pokazuje, od jakiego progu.
- **B:** dobranie modelu osobno dla każdego partnera, zamiast jednego dla wszystkich, daje **+33 100 zł zysku w 12 miesięcy** względem samego CPA. Ryzyko: 41% zysku portfela pochodzi od jednego partnera (B).
- **C:** prognoza FTD, NGR i prowizji miesiąc po miesiącu, w podziale na kwartały, w trzech scenariuszach. Prowizja to iloczyn ruchu, NGR na gracza i stawki, więc spadek każdego z tych czynników o 10% obniża ją tak samo.
- **D:** odchylenie od planu ma u każdego partnera inną przyczynę:
  - **Partner A:** obniżył stawkę z 30% do 25%.
  - **Partner B:** spadł w wynikach Google, więc było mniej ruchu.
  - **Partner C:** miał korektę negative carryover i więcej bonus hunterów.
  - **Partner D:** kampania promocyjna przyniosła dodatkowy ruch.
  
  Plik zawiera rekomendowane działania dla każdego partnera.

## Jak czytać pliki

Każdy plik zaczyna się od arkusza **Instrukcja**. Wszystkie stosują tę samą legendę:

- 🔵 **niebieski tekst**: dane wejściowe i założenia, które można zmieniać,
- ⚫ **czarny tekst**: formuły,
- 🟢 **zielony tekst**: odwołania do innych arkuszy,
- 🟨 **żółte tło**: kluczowe założenia, od których najbardziej zależy wynik.

Ostatni arkusz, **Wnioski** lub **Podsumowanie**, składa zdania z policzonych liczb. Po zmianie założeń rekomendacja aktualizuje się sama.

## Słowniczek

| Skrót | Znaczenie |
|---|---|
| **FTD** | First Time Depositor: gracz, który pierwszy raz wpłacił pieniądze |
| **NGR** | Net Gaming Revenue: przychód netto bukmachera z gracza (po wygranych, bonusach i opłatach) |
| **CPA** | Cost Per Acquisition: jednorazowa stała kwota za każdego FTD |
| **RevShare** | Revenue Share: procent od NGR gracza, wypłacany co miesiąc |
| **Hybryda** | Połączenie niższego CPA i niższego procentu RevShare |
| **LTV** | Lifetime Value: łączny NGR gracza w danym horyzoncie |
| **NPV** | Wartość bieżąca: przyszłe wypłaty zdyskontowane na dziś |
| **PVM** | Price-Volume-Mix: rozbicie odchylenia od planu na czynniki |
| **Negative carryover** | Przeniesienie ujemnego NGR na kolejny okres rozliczeniowy |

**Narzędzia:** Microsoft Excel (`SUMIFS`, `AVERAGEIFS`, `INDEX/MATCH`, `SUMPRODUCT`, `EDATE`, analiza scenariuszowa i wrażliwości, wykresy)
