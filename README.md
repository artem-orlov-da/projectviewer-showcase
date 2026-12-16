# ProjectViewer

Aplikacja desktopowa do zarządzania dokumentacją
techniczną, projektami oraz modelami 3D.

## 1. Informacje o projekcie

| Informacja | Szczegóły |
|---|---|
| Autor | Artem Orlov |
| Typ projektu | Desktop Application |
| Forma prezentacji | Project Showcase |
| Status | W trakcie rozwoju |
| Platforma docelowa | Windows x64 |
| Metoda tworzenia | AI-Assisted Development |

## 2. Problem biznesowy

Dokumentacja techniczna projektów może obejmować
wiele dokumentów PDF, modeli przestrzennych oraz
plików przechowywanych w różnych katalogach.

Rozproszenie tych materiałów utrudnia nawigację,
przeglądanie dokumentacji oraz dostęp do informacji
dotyczących konkretnego projektu.

ProjectViewer ma na celu połączenie tych elementów
w ramach jednej aplikacji desktopowej.

## 3. Cele projektu

- Centralizacja dokumentacji technicznej.
- Uproszczenie nawigacji pomiędzy projektami.
- Integracja dokumentacji PDF i modeli 3D.
- Umożliwienie interaktywnego przeglądania modeli.
- Zapewnienie spójnego interfejsu użytkownika.
- Ograniczenie konieczności korzystania
  z wielu oddzielnych aplikacji.

## 4. Architektura funkcjonalna

    ProjectViewer
    |
    +-- Biblioteka projektów
    |
    +-- Dokumentacja techniczna
    |   +-- Przeglądarka PDF
    |   +-- Adnotacje
    |
    +-- Modele 3D
    |   +-- Przeglądarka interaktywna
    |   +-- Drzewo elementów
    |   +-- Narzędzia wizualizacji
    |
    +-- Galeria modeli
        +-- Miniatury
        +-- Podgląd modeli
        +-- Automatyczna rotacja

Schemat przedstawia architekturę funkcjonalną,
a nie pełną strukturę kodu źródłowego.

## 5. Zakres funkcjonalny

### Biblioteka projektów

- Organizacja dokumentacji według projektów.
- Wybór zewnętrznych katalogów i archiwów.
- Nawigacja pomiędzy obszarami aplikacji.
- Dostęp do dokumentacji i modeli.

### Dokumentacja techniczna

- Przeglądanie dokumentów PDF.
- Nawigacja po dokumentacji.
- Obsługa adnotacji w zakresie rozwoju projektu.

### Modele 3D

- Interaktywne przeglądanie modeli przestrzennych.
- Obsługa modeli osadzonych w dokumentach PDF.
- Obsługa formatów U3D oraz PRC w testowanym zakresie.
- Obracanie, przesuwanie i przybliżanie modeli.
- Organizacja elementów modelu.
- Konfiguracja sposobu wyświetlania.

### Galeria modeli

- Prezentacja miniatur.
- Podgląd modeli przestrzennych.
- Automatyczne obracanie modelu.
- Zatrzymywanie i wznawianie rotacji.
- Regulacja prędkości rotacji.

Zakres funkcjonalny obejmuje zarówno elementy
rozwijane, jak i funkcje, które przeszły już
wybrane testy akceptacyjne.

## 6. Metodyka realizacji projektu

Rozwój aplikacji opiera się na etapowym podejściu
do zarządzania wymaganiami i funkcjonalnościami.

Proces obejmuje:

1. Identyfikację potrzeb użytkownika.
2. Definiowanie wymagań funkcjonalnych.
3. Projektowanie rozwiązania.
4. Dekompozycję projektu na zadania.
5. Implementację przy wsparciu AI.
6. Testowanie funkcjonalności.
7. Analizę i usuwanie błędów.
8. Weryfikację kryteriów akceptacyjnych.
9. Dalszy rozwój aplikacji.

## 7. Zarządzanie jakością

W ramach projektu stosowane są:

- kryteria akceptacyjne,
- scenariusze testowe,
- kontrola realizacji wymagań,
- analiza błędów,
- testowanie integracji funkcjonalności,
- weryfikacja zmian,
- testowanie aplikacji na różnych komputerach.

## 8. Wybrane wyniki testów

### Testy akceptacyjne

21 listopada 2026 roku zakończono jeden z etapów
testów akceptacyjnych aplikacji.

| Wskaźnik | Wynik |
|---|---|
| Scenariusze testowe | 10 |
| Zakończone pozytywnie | 10 |
| Zakończone negatywnie | 0 |

Zakres testów obejmował między innymi:

- obsługę modeli U3D i PRC,
- generowanie miniatur,
- działanie galerii modeli,
- automatyczną rotację,
- regulację prędkości rotacji,
- nawigację pomiędzy obszarami aplikacji,
- wybór zewnętrznych materiałów projektowych.

Wyniki dotyczą konkretnego etapu rozwoju,
a nie kompletnej aplikacji.

### Test na drugim komputerze

23 listopada 2026 roku przeprowadzono test
uruchomienia aplikacji na drugim komputerze
z systemem Windows x64.

Rezultat:

- poprawne uruchomienie aplikacji,
- stabilne działanie w testowanym zakresie,
- brak zaobserwowanych błędów podczas testu.

Testy zostały przeprowadzone i zweryfikowane
przez autora projektu.

## 9. Mój zakres odpowiedzialności

Projekt powstał z mojej własnej inicjatywy.

Mój zakres odpowiedzialności obejmuje:

- określenie wizji produktu,
- analizę potrzeb użytkownika,
- definiowanie wymagań funkcjonalnych,
- projektowanie architektury funkcjonalnej,
- projektowanie interfejsu użytkownika,
- zarządzanie zadaniami projektowymi,
- kierowanie pracą asystentów AI,
- weryfikację implementacji,
- przeprowadzanie testów akceptacyjnych,
- identyfikację i dokumentowanie błędów,
- podejmowanie decyzji dotyczących rozwoju.

## 10. Wykorzystanie generatywnej AI

Generatywna AI stanowi istotny element procesu
tworzenia aplikacji.

Jej zastosowanie obejmuje:

- wsparcie projektowania architektury technicznej,
- generowanie i modyfikowanie kodu,
- analizę problemów technicznych,
- proponowanie rozwiązań,
- przygotowywanie scenariuszy testowych,
- tworzenie dokumentacji technicznej.

Za kierunek rozwoju produktu, wymagania,
decyzje funkcjonalne i akceptację wyników
odpowiadam osobiście.

Projekt nie jest przedstawiany jako aplikacja
napisana całkowicie samodzielnie bez wsparcia AI.

## 11. Aktualny stan projektu

ProjectViewer pozostaje aktywnym projektem
w trakcie rozwoju.

Wybrane moduły i funkcjonalności zostały
zaimplementowane oraz przetestowane.

Aplikacja nie osiągnęła jeszcze końcowego
etapu rozwoju i nie jest prezentowana
jako gotowy produkt komercyjny.

## 12. Dalszy rozwój

Planowane obszary prac obejmują:

- dalsze rozwijanie funkcjonalności,
- poprawę stabilności aplikacji,
- optymalizację wydajności,
- rozwój interfejsu użytkownika,
- rozszerzenie scenariuszy testowych,
- przygotowanie kompletnej dokumentacji,
- końcową weryfikację aplikacji.

## 13. Zakres publikacji

Repozytorium ma charakter prezentacyjny
(Project Showcase).

Na obecnym etapie nie zawiera pełnego
kodu źródłowego ani instalatora aplikacji.

Dokumentacja przedstawia koncepcję projektu,
architekturę funkcjonalną, sposób realizacji,
wybrane wyniki testów oraz zakres odpowiedzialności
autora.

## 14. Demonstracja wideo

Demonstracja działania ProjectViewer w połączeniu
z Medical Data Extractor.

### Prezentowane funkcjonalności

- zarządzanie i przeglądanie dokumentacji PDF,
- przeglądanie rysunków technicznych i ich rewizji,
- interaktywna wizualizacja modeli 3D (U3D),
- automatyczny obrót modeli i generowanie miniatur,
- obsługa wielu modeli 3D w jednym pliku PDF,
- wykrywanie błędów w plikach PDF.

[▶ Zobacz demonstrację wideo](https://drive.google.com/file/d/1Y46jP-OhAit5jt2ahH9pVVMHhucb-VSI/view?usp=sharing)

Dane medyczne są syntetyczne. Modele 3D oraz
dokumentacja techniczna pochodzą z zestawu testowego.

## 15. Dokumentacja techniczna

[Dokumentacja techniczna i scenariusze testowe (PDF)](docs/Technical_Documentation_PL.pdf)

## 16. Autor

**Artem Orlov**

Data Analytics Student | Business Process Automation |
AI-Assisted Development

GitHub: https://github.com/artem-orlov-da