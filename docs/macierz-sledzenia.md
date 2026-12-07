# Macierz śledzenia

<<<<<<< Updated upstream
**Wersja:** 0.1

| Potrzeba | Wymaganie | Historyjka | Priorytet |
|---|---|---|---|
| N-01 | FR-02 Podgląd salda urlopowego i historii | US-01 | Must |
| N-01 | FR-10 Dostęp do kalendarza nieobecności | US-02 | Must |
| N-01 | NFR-01 Wydajność głównych widoków (< 2 s) | US-01, US-02 (kryterium) | Must |
| N-02 | FR-04 Wymuszenie wskazania zastępcy | US-03 | Must |
| N-02 | FR-07 Przegląd zastępstw przez kierownika | US-04 | Must |
| N-03 | FR-03 Składanie wniosku urlopowego | US-05 | Must |
| N-03 | FR-06 Powiadomienia e-mail dla przełożonego | US-05 (kryterium) | Must |
| N-03 | FR-08 Akceptacja lub odrzucenie wniosku | US-06 | Must |
| N-04 | FR-11 Obsługa trybu urlopu na żądanie | US-08 | Must |
| N-05 | FR-03 Składanie wniosku (z wyprzedzeniem) | US-05 | Must |
| N-06 | FR-05 Automatyczna weryfikacja salda | US-05 (kryterium) | Must |
| N-06 | FR-09 Automatyczne pomniejszenie salda | US-06 (kryterium) | Must |
| N-06 | FR-13 Zarządzanie kontami i strukturą | US-09 | Must |
| N-06 | FR-14 Zarządzanie rocznymi limitami | US-10 | Must |
| N-06 | NFR-07 Zgodność z Kodeksem Pracy | przekrojowe | Must |
| N-07 | FR-12 Anulowanie zatwierdzonego wniosku | US-07 | Must |
=======
**Wersja:** 0.6 (07.12.2026)

Legenda: **US** — historyjka (`03-wymagania.md`, rozdz. 6); **P** — proces TO-BE (`04-procesy/README.md`); **UC** — przypadek użycia (`05-przypadki-uzycia/`). Znak „—” przy procesie oznacza, że funkcja jest prosta i nie ma osobnego modelu BPMN.

## 1. Wymagania funkcjonalne

| Potrzeba | Wymaganie | Historyjka | Priorytet | Reguły (BR) | Proces (P) | PU (UC) |
|---|---|---|---|---|---|---|
| N-01, N-06 | FR-01 Logowanie, uwierzytelnianie i role | US-01–US-09 (warunek wstępny) | Must | — | — | UC-00 |
| N-01, N-03 | FR-02 Podgląd salda i historii wniosków | US-01 | Must | BR-01 | — | UC-01 |
| N-01, N-03 | FR-03 Składanie wniosku urlopowego | US-03, US-05 | Must | BR-03, BR-07, BR-08 | P-01, P-03 | UC-03, UC-04 |
| N-02 | FR-04 Wymuszenie wskazania zastępcy (> 3 dni) i brak kolizji urlopów | US-03, US-09 | Must | BR-02, BR-09, BR-10 | P-01 | UC-03 |
| N-06 | FR-05 Weryfikacja salda i blokada wniosku (scalone FR-16) | US-03 | Must | BR-01, BR-07, BR-08 | P-01 | UC-03, UC-04 |
| N-03 | FR-06 Powiadomienie e-mail dla przełożonego (scalone FR-17) | US-03, US-05 | Must | BR-10 | P-01, P-03 | UC-03, UC-04 |
| N-02, N-03 | FR-07 Przegląd wniosków i zastępstw przez przełożonego | US-04 | Must | BR-02, BR-10 | P-01 | UC-06 |
| N-03 | FR-08 Akceptacja lub odrzucenie wniosku | US-04 | Must | — | P-01 | UC-06 |
| N-06 | FR-09 Automatyczne pomniejszenie salda | US-04, US-05 | Must | BR-01 | P-01, P-03 | UC-06 |
| N-01, N-03 | FR-10 Kalendarz nieobecności | US-02 | Must | — | — | UC-02 |
| N-04 | FR-11 Obsługa urlopu na żądanie | US-05 | Must | BR-03, BR-05 | P-03 | UC-04 |
| N-07 | FR-12 Anulowanie zatwierdzonego wniosku | US-06 | Must | BR-04 | P-02 | UC-05 |
| N-06 | FR-13 Zarządzanie kontami i strukturą | US-07 | Must | — | — | UC-07 |
| N-06 | FR-14 Zarządzanie rocznymi limitami | US-07 | Must | BR-01 | — | UC-07 |
| N-01, N-03 | FR-15 Raporty i zestawienia nieobecności | US-08 | Should | — | — | UC-09 |
| N-06 | ~~FR-16~~ scalone z FR-05 | — | — | — | — | — |
| N-03 | ~~FR-17~~ scalone z FR-06 | — | — | — | — | — |
| N-07 | FR-18 Anulowanie wniosku nierozpatrzonego („Oczekujący” / „Oczekuje na zastępcę”) | US-06 | Should | BR-06 | P-04 | UC-08 |
| N-03 | FR-19 Powiadomienie pracownika o decyzji | US-04, US-06 | Should | — | P-01, P-02 | UC-05, UC-06 |
| N-02, N-03 | FR-20 Potwierdzenie lub odrzucenie zastępstwa przed przełożonym | US-09 | Must | BR-09, BR-10 | P-01 | UC-10 |

## 2. Wymagania niefunkcjonalne

| Wymaganie | Kategoria | Historyjka (kryterium) | Priorytet | PU (UC) |
|---|---|---|---|---|
| NFR-01 Wydajność głównych widoków (≤ 2 s) | Performance Efficiency | US-01, US-02 | Must | UC-01, UC-02 |
| NFR-02 Hasła (bcrypt) i HTTPS | Security | US-07 | Must | UC-00, UC-07 |
| NFR-03 Responsywność interfejsu | Usability | US-01, US-02 | Must | wszystkie UC |
| NFR-04 Kopie zapasowe bazy | Reliability | — (przekrojowe) | Must | — |
| NFR-05 Złożenie wniosku w ≤ 3 kliknięciach | Usability | US-03 | Should | UC-03 |
| NFR-06 Rozbudowa o role/działy bez zmiany schematu | Maintainability | — (przekrojowe) | Should | UC-07 |
| NFR-07 Zgodność z Kodeksem pracy | Functional Suitability | US-03, US-05 | Must | UC-03, UC-04 |
| NFR-08 Zmiany przez PR z recenzją | Maintainability | — (przekrojowe) | Must | — |
| NFR-09 Walidacja formularza w czasie rzeczywistym | Usability | US-03, US-09 | Should | UC-03, UC-10 |

## 3. Reguły biznesowe

| Reguła | Wymagania | Historyjka | PU (UC) |
|---|---|---|---|
| BR-01 Limit rocznych dni | FR-02, FR-05, FR-09, FR-14 | US-03, US-04, US-07 | UC-03, UC-06, UC-07 |
| BR-02 Zastępca przy planowanym wniosku (> 3 dni) | FR-04, FR-07, FR-20 | US-03, US-09 | UC-03, UC-06, UC-10 |
| BR-03 Max 4 dni na żądanie w roku | FR-03, FR-11 | US-05 | UC-04 |
| BR-04 Anulowanie zatwierdzonego wymaga akceptacji | FR-12 | US-06 | UC-05 |
| BR-05 Zgłoszenie na żądanie rano w dniu pracy | FR-11 | US-05 | UC-04 |
| BR-06 Anulowanie „Oczekującego” / „Oczekuje na zastępcę” bez akceptacji | FR-18 | US-06 | UC-08 |
| BR-07 Liczenie wyłącznie dni roboczych | FR-03, FR-05 | US-03 | UC-03, UC-04 |
| BR-08 Okolicznościowy nie pomniejsza puli | FR-03, FR-05 | US-03 | UC-03 |
| BR-09 Brak własnego urlopu u wskazanego zastępcy | FR-04, FR-20 | US-03, US-09 | UC-03, UC-10 |
| BR-10 Potwierdzenie zastępstwa przed akceptacją przełożonego | FR-06, FR-07, FR-20 | US-04, US-09 | UC-06, UC-10 |

## 4. Pokrycie potrzeb

| Potrzeba | Pokryta przez |
|---|---|
| N-01 | FR-01, FR-02, FR-03, FR-10, FR-15 |
| N-02 | FR-04, FR-07, FR-20 |
| N-03 | FR-03, FR-06, FR-07, FR-08, FR-10, FR-15, FR-19, FR-20 |
| N-04 | FR-11 |
| N-05 | brak — poza zakresem wersji 1 (Won't) |
| N-06 | FR-01, FR-05, FR-09, FR-13, FR-14 |
| N-07 | FR-12, FR-18 |
>>>>>>> Stashed changes
