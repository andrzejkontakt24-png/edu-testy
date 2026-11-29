# EduTest — offline generator testów edukacyjnych

Interaktywny szablon do nauki i symulacji sprawdzianu. Wymaga tylko przeglądarki i pliku Markdown. Nie używa serwera, CDN, zewnętrznych bibliotek, fontów ani połączenia z internetem.

## Pliki

- `test-template.html` — kompletny interfejs oraz silnik aplikacji.
- `content.md` — przykładowy zestaw „Tajemnice łąki”.
- `SKILL.md` — instrukcja przygotowywania kolejnych zestawów w ustalonym formacie.
- `tests/validate-format.cjs` — testy parsera, punktacji, schematu i pracy offline.

## Uruchomienie

1. Otwórz `test-template.html` w aktualnej przeglądarce.
2. Wybierz `content.md`. Wszystkie dane są przetwarzane lokalnie.
3. Przycisk „Sprawdź format” waliduje ponownie wybrany zestaw.
4. Ustaw liczbę pytań, czas i opcję losowania. Uruchom Nauka albo Sprawdzian, klikając całą odpowiednią kartę.
5. „Wygeneruj samodzielny HTML” zapisuje aplikację z osadzoną i automatycznie wczytywaną treścią. W gotowym pliku nie ma sekcji „Wczytaj zestaw” ani przycisków eksportu; można go przekazać uczniowi bez pliku MD.

Możesz też automatycznie wczytać zestaw przez adres `test-template.html?test=content/nazwa-pliku.md` (lub `/content/nazwa-pliku.md` dla ścieżki od katalogu witryny). Po poprawnym wczytaniu sekcja wyboru pliku zostanie ukryta. Ze względu na ograniczenia przeglądarek wymaga to otwarcia szablonu przez lokalny serwer HTTP; przy bezpośrednim otwarciu `file://` przeglądarka nie pozwala stronie odczytać pliku MD.

W trybie Nauka odpowiedź jest oceniana dopiero po kliknięciu „Sprawdź odpowiedź”. Po sprawdzeniu uczeń widzi ocenę, poprawną odpowiedź i wyjaśnienie. Zakończenie sesji pokazuje odpowiedzi i wyniki wszystkich pytań w podsumowaniu.

W Sprawdzianie nawigacja pokazuje wyłącznie, czy odpowiedź została zapisana; nie zdradza jej poprawności. 
Po zakończeniu tabela pokazuje pytanie, odpowiedź ucznia i poprawną odpowiedź jedna pod drugą w pojedynczym, zwartym wierszu. Poprawna odpowiedź ma zielone tło, błędny wiersz delikatne czerwone tło i czerwoną ikonę oceny. 
Tabelę można filtrować według wszystkich, błędnych i poprawnych odpowiedzi. Pytania „Poza zakresem” są pomijane w punktacji, lecz nadal widoczne w tabeli przeglądu.

Po wczytaniu zestawu wybierz liczbę pytań z listy zawierającej do pięciu wartości wyliczonych z wielkości puli; gdy pytań jest mniej niż pięć, dostępna jest każda liczba od 1 do maksimum. Aplikacja dobiera je naprzemiennie z dostępnych poziomów trudności, a przy każdym pytaniu pokazuje etykietę „Łatwe”, „Średnie” albo „Trudne”. Jeśli zestaw nie zawiera danego poziomu, dobór równoważy poziomy obecne w puli. Po zakończeniu możesz przećwiczyć błędne odpowiedzi i pytania bez odpowiedzi albo powtórzyć cały pierwotnie wybrany zestaw.

Teoria z Markdown zachowuje formatowanie nagłówków, akapitów, list, cytatów, tabel oraz wyróżnień tekstu. HTML jest renderowany lokalnie, bez zewnętrznych bibliotek, a surowe znaczniki HTML w treści są wyświetlane jako tekst.

Wybrana paleta, liczba pytań, czas, losowanie i autozakończenie pozostają ustawione po wczytaniu kolejnego pliku. „Sprawdź format” tylko wyświetla wynik walidacji i nie zmienia ustawień.

## Format treści

Szczegółowy schemat i zasady są w `SKILL.md`. Minimalny przykład:

```md
---
title: Mój zestaw
subject: Przyroda
icon: 🌱
theme: warm-sea
time_limit: 600
---
### THEORY
Krótka teoria.
### QUESTIONS
## Q1
type: multiple
points: 2
### QUESTION
Wybierz poprawne odpowiedzi.
### OPTIONS
- id: A
  text: Pierwsza możliwość
- id: B
  text: Druga możliwość
### ANSWER
A, B
### SCORING
mode: partial
correct_option_points: 1
incorrect_option_penalty: 0
### EXPLANATION
Wyjaśnienie odpowiedzi.
```

Obsługiwane typy: `single`, `multiple`, `open`, `true_false`. Punkty częściowe konfiguruje się per pytanie w sekcji `SCORING`. Odpowiedzi otwarte wymagają jawnej sekcji `ACCEPT`: dokładne warianty, zawieranie frazy albo słowa kluczowe. Normalizacja ignoruje wielkość liter, polskie znaki diakrytyczne i podstawową interpunkcję. Synonimy wpisz jawnie; szablon nie zgaduje literówek, by nie zaliczać przypadkowych odpowiedzi.

## Motywy i ustawienia

Dostępne motywy: warm-sea (domyślny), olive-sunset, lime-garden, pistachio-cream, sage-modern, mediterranean-olive, eucalyptus-fresh, tropical-sand, forest-honey, golden-peach. Zestaw może określić `theme` i `icon`; uczeń zmieni paletę w panelu Preferencje. Czas sprawdzianu dobiera się do trudności zestawu i można go zmienić na 5, 10, 15, 30 lub 45 minut.

## Testy

Zainstaluj Node.js tylko jeśli chcesz uruchomić testy developerskie; sama aplikacja tego nie wymaga:

```sh
node tests/validate-format.cjs
```

## Ważna informacja

Tryb Sprawdzian ukrywa rozwiązania w interfejsie do końca sesji, ale w lokalnym HTML poprawne odpowiedzi są częścią danych aplikacji i osoba techniczna może je odczytać ze źródła lub narzędzi przeglądarki. Nie używaj tego pliku do egzaminów wymagających tajności klucza odpowiedzi.
