---
name: generator-testow
description: Twórz testy i sprawdziany dla dzieci jako pliki Markdown zgodne z formatem projektu. Użyj, gdy użytkownik prosi o przygotowanie edukacyjnego zestawu pytań.
---

# Skill: tworzenie offline testów edukacyjnych

## Cel
Twórz przyjazne, dostępne dla dzieci zestawy do nauki i sprawdzianów dla istniejącego `test-template.html`. Zestawy są plikami Markdown w UTF-8 zgodnymi ze schematem poniżej; nie wymagają serwera, sieci ani zewnętrznych bibliotek podczas nauki.

## Przepływ pracy
1. Ustal przedmiot, klasę, temat/rozdział i zakres z polecenia lub dostarczonych materiałów. Jeśli któregoś szczegółu brakuje, użyj najlepszego uzasadnionego dopasowania do treści.
2. Zanim ułożysz zadania, poszukaj w internecie przykładowych lub używanych testów i sprawdzianów dla tego przedmiotu, klasy i tematu. W pierwszej kolejności korzystaj z wiarygodnych źródeł: instytucji edukacyjnych, oficjalnych arkuszy, programów nauczania i legalnie udostępnionych materiałów. Wykorzystaj je, by dopasować zakres, formę, poziom trudności i typowe polecenia.
3. Przygotuj teorię dla ucznia w sekcji `THEORY`, zgodną z zakresem sprawdzianu. Oprzyj fakty na wiarygodnych źródłach; zapisz użyte adresy URL w polu `sources` nagłówka pliku. Nie dopisuj niepotwierdzonych twierdzeń.
4. Twórz zadania możliwie zbliżone zakresem, stylem, typem i poziomem do znalezionych przykładów. Dokładne brzmienie pytania wolno powtórzyć tylko wtedy, gdy materiał jest udostępniony na licencji pozwalającej na kopiowanie, należy do domeny publicznej albo został dostarczony przez użytkownika. W pozostałych przypadkach napisz oryginalne zadanie wzorowane na sprawdzanym zagadnieniu; nie kopiuj całego cudzego testu.
5. Utwórz unikalne identyfikatory pytań, komplet odpowiedzi i wyjaśnienia. Dla pytań otwartych określ jawny sposób dopasowania. Umieść konfigurację punktacji częściowej przy konkretnym pytaniu w `SCORING`.
6. Gdy użytkownik prosi o wygenerowanie testu lub sprawdzianu HTML w tym projekcie, przygotuj i przekaż wyłącznie jeden plik Markdown z zestawem. Nie generuj ani nie dołączaj nowego HTML, kopii szablonu, samodzielnego HTML ani dodatkowych plików. Uczeń lub nauczyciel otwiera ten plik w istniejącym `test-template.html`.
7. Nazwij plik dokładnie według wzoru `<przedmiot>_<nr-klasy>_<temat-lub-rozdzial>_<unikalny_id>.md`, na przykład `przyroda_4_obieg-wody_a3f92c.md`. ID ma być niepowtarzalne dla każdego wygenerowanego pliku. W pozostałych częściach nazwy używaj krótkich, czytelnych segmentów; zamień spacje i ukośniki na myślniki, nie używaj znaków niedozwolonych w nazwach plików, jako nr-klasy podawaj tylko cyfre oznaczającą klasa np 4, 5 itd.
8. Zweryfikuj kompletność nagłówka, schemat Markdown, typy zadań, poprawność odpowiedzi, punktację, teorię i źródła. Jeśli to możliwe, użyj przycisku „Sprawdź format” istniejącego szablonu i napraw błędy przed przekazaniem.
9. Wybór liczby pytań, paleta, czas, losowanie i autozakończenie są preferencjami ucznia. Zachowaj je po wczytaniu kolejnego zestawu. „Sprawdź format” ma tylko pokazać wynik walidacji; nie uruchamiaj przez niego ponownego wczytywania.

## Schemat Markdown
Plik jest UTF-8. Pola są liniami `klucz: wartość`; treści wielowierszowe zapisuj między dokładnymi znacznikami `### NAZWA` i następnym nagłówkiem `###`. Nie używaj HTML ani kodu w treści.

```md
---
title: Tytuł zestawu
subject: Przyroda
grade: 4
topic: Obieg wody
sources: https://adres-zrodla-1; https://adres-zrodla-2
icon: 🌱
theme: warm-sea
time_limit: 600
---
### THEORY
Krótka teoria dla ucznia.
### QUESTIONS
## Q1
type: single
points: 1
difficulty: easy
### QUESTION
Treść pytania
### OPTIONS
- id: A
  text: Opcja A
- id: B
  text: Opcja B
### ANSWER
A
### EXPLANATION
Wyjaśnienie
### SCORING
mode: partial
correct_option_points: 1
incorrect_option_penalty: 0
### ACCEPT
mode: exact
values: odpowiedź; wariant
```

## Typy pytań
- `single`: dokładnie jedna poprawna opcja; `ANSWER` to jedno ID.
- `multiple`: jedno lub więcej poprawnych ID oddzielonych przecinkiem. `SCORING` `mode: partial` sumuje `correct_option_points` za trafienia, odejmuje opcjonalne `incorrect_option_penalty` za błędne zaznaczenia i ogranicza wynik do zakresu 0–`points`. `mode: all_or_nothing` przyznaje maksimum tylko za dokładny zestaw.
- `true_false`: `ANSWER` to `true` albo `false`; UI pokaże przyciski Prawda/Fałsz.
- `open`: `ANSWER` zawiera wzorcową odpowiedź. `ACCEPT` jest wymagane: `mode: exact` dopasowuje pełne, znormalizowane ciągi z `values`; `mode: keywords` przyznaje `keyword_points` za każde dopasowane słowo/frazę z `keywords` (oddzielone średnikiem), opcjonalnie z `min_keywords`. `mode: contains` dopasowuje dowolną frazę z `values` jako część odpowiedzi. Normalizacja ignoruje wielkość liter, polskie znaki diakrytyczne i typowe znaki interpunkcyjne; synonimy i tolerancję literówek dodawaj jawnie jako `values`. Nie używaj dopasowania przybliżonego do nazw lub słownictwa językowego wymagającego precyzji.

Każde pytanie powinno mieć `difficulty: easy|medium|hard`. Generator dla wybranej liczby pytań dobiera możliwie równomiernie pytania z dostępnych poziomów i pokazuje poziom przy treści zadania. Gdy pula nie zawiera któregoś poziomu, rozdziela wybór między poziomy dostępne.

Liczbę pytań wybiera się z listy zawierającej do pięciu wartości wyliczonych równomiernie z liczebności puli; gdy pula liczy mniej niż pięć pytań, pokaż każdą wartość od 1 do maksimum. Dla każdej wartości zachowaj możliwie zrównoważony udział poziomów trudności.

Treść THEORY zapisuj czytelnym Markdown: używaj nagłówków, akapitów i list zamiast zlepionego tekstu. Szablon formatuje nagłówki, akapity, listy, cytaty, tabele, wyróżnienia, kod i bezpieczne linki lokalnie; surowe znaczniki HTML nie są wykonywane.

`SCORING` jest opcjonalne dla single/true_false (domyślnie all-or-nothing), wymagane dla multiple i może uzupełniać open. Błędne formaty blokują uruchomienie zestawu. ID pytań i opcji muszą być unikalne.

## Zachowanie i bezpieczeństwo
- Nauka: pokaż wynik i wyjaśnienie natychmiast po sprawdzeniu oraz ponownie w podsumowaniu.
- Sprawdzian: nawigacja pokazuje jedynie, czy odpowiedź została zapisana; nie oznaczaj odpowiedzi jako poprawnej lub błędnej przed końcem. Nie pokazuj punktów ani wyjaśnień w trakcie; udostępnij pełną tabelę odpowiedzi dopiero po zakończeniu.
- Podsumowanie: pokaż każde pytanie w jednym zwartym wierszu tabeli; ułóż pytanie, odpowiedź ucznia i poprawną odpowiedź jedna pod drugą. Poprawną odpowiedź wyróżnij zielonym tłem, a błędny wiersz delikatnym czerwonym tłem i samą czerwoną ikoną w kolumnie Ocena. Zachowaj wyjaśnienie oraz filtry Wszystkie/Błędne/Poprawne i przyciski powtórzenia błędnych oraz bez odpowiedzi albo całego pierwotnie wybranego zestawu.
- Pytania „Poza zakresem” nie wchodzą do mianownika ani punktacji.
- Zakończenie ręczne wymaga potwierdzenia; timer kończy automatycznie.
- Nie wkładaj odpowiedzi do atrybutów DOM, etykiet ani podpowiedzi. Wynik lokalny nie jest zabezpieczeniem przed analizą źródła HTML.
- Interfejs musi działać z klawiaturą, mieć widoczny fokus, etykiety, semantyczne regiony i komunikaty dostępne dla czytników ekranu.

## Motywy
Dozwolone: `warm-sea` (domyślny), `olive-sunset`, `lime-garden`, `pistachio-cream`, `sage-modern`, `mediterranean-olive`, `eucalyptus-fresh`, `tropical-sand`, `forest-honey`, `golden-peach`. Zachowaj kanoniczny wygląd: jasna karta aplikacji z cieniem, turkusowy gradientowy baner, panel Preferencje z siatką palet, kompaktowe opcje startowe, dwie klikalne karty Nauka/Sprawdzian, nawigacja pytań i potwierdzający modal zakończenia.

## Przekazanie
Przekaż zwięzłe instrukcje uruchomienia, wymagane pliki, limit i motyw. Nie dołączaj zewnętrznych zależności ani linków CDN.
