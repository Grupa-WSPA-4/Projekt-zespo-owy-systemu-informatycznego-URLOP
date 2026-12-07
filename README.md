# System Zarządzania Urlopami (URLOPY)

Krótki opis: System rozwiązuje problem ręcznego i chaotycznego zgłaszania urlopów w firmie poprzez cyfryzację procesu wnioskowania. Zapewnia automatyczne weryfikowanie limitów dni wolnych oraz umożliwia przełożonym szybkie akceptowanie wniosków i podgląd nieobecności zespołu w czytelnym kalendarzu.

## Zespół

| Osoba | Główna odpowiedzialność | Login |
|---|---|---|
| Yevhenii  | koordynacja projektu | @mageka1 |
| Mukhammed | analiza wymagań | @kapeshonx |
| Yauheni | baza danych i architektura | @HappyChoper |
| Andrii | logika biznesowa i testy | @abgzs |
| Aldiyar | interfejs użytkownika (UI/UX) | @p1pop |

## Dokumentacja

| Nr | Dokument | Opis |
|---|---|---|
| 01 | [Karta projektu](docs/01-karta-projektu.md) | problem, cel, zakres IN/OUT, założenia |
| 02 | [Słownik](docs/02-slownik.md) | pojęcia, statusy, role |
| 03 | [Wymagania](docs/03-wymagania.md) | potrzeby, FR, NFR, BR, historyjki, pytania otwarte |
| 04 | [Procesy (BPMN AS-IS / TO-BE)](docs/04-procesy/README.md) | modele procesów |
| 05 | [Przypadki użycia](docs/05-przypadki-uzycia/README.md) | diagram PU, scenariusze szczegółowe |
| 06 | [Architektura](docs/06-architektura/diagram-kontekstu.md) | diagram kontekstu, [make-or-buy](docs/06-architektura/make-or-buy.md) |
| — | [Macierz śledzenia](docs/macierz-sledzenia.md) | potrzeba → FR → US → proces → PU |
| — | [Backlog produktu](docs/backlog.md) | historyjki użytkownika (zgodne z GitHub Projects) |
| — | [Aktorzy i katalog PU](docs/aktorzy-i-przypadki-uzycia.md) | aktorzy i lista przypadków użycia |
| 12 | [Otwarte kwestie](docs/12-otwarte-kwestie.md) | pytania do klienta |
| 13 | [Rejestr ryzyk](docs/13-ryzyka.md) | ryzyka projektu |
| — | [Decyzje projektowe (ADR)](docs/adr/ADR-001.md) | narzędzia i konwencje |
| — | [Notatki ze spotkań](docs/spotkania/wywiad.md) | wywiad z klientem, lista pytań |

## Narzędzia

Zob. [ADR-001](docs/adr/ADR-001.md).

## Kamienie milowe dokumentacji

| Tag | Zawartość |
|---|---|
| v0.5 | M1 — specyfikacja wymagań (karta, słownik, wymagania, procesy, macierz, architektura, ryzyka) |
| v0.6 | poprawki po przeglądzie M1 (`M1-poprawka`), diagram PU i scenariusze szczegółowe |

## Konwencje identyfikatorów

| Prefiks | Artefakt | Przykład |
|---|---|---|
| N- | potrzeba | N-03 |
| FR- / NFR- / BR- | wymaganie funkcjonalne / niefunkcjonalne / reguła biznesowa | FR-05 |
| US- | historyjka użytkownika | US-03 |
| P- | proces biznesowy | P-01 |
| UC- | przypadek użycia | UC-03 |
| ADR- | decyzja projektowa | ADR-001 |

## Status

Wersja dokumentacji: 0.6
