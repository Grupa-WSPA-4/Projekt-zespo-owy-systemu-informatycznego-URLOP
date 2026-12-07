# Wymagania — System URLOPY

<<<<<<< Updated upstream
**Wersja:** 0.2  
**Data:** 2026-11-03  
**Autorzy:** Zespół projektowy URLOPY (Yevhenii, Mukhammed, Yauheni, Andrii, Aldiyar)

## 1. Potrzeby

| ID | Potrzeba (językiem klienta) | Kto zgłosił | Źródło |
|---|---|---|---|
| N-01 | Pracownik chce w jednym czytelnym miejscu sprawdzić swoje saldo urlopowe oraz kalendarz zespołu przed złożeniem wniosku. | Pracownik | wywiad-1, ustalenie U-01 |
| N-02 | System nie może dopuścić do sytuacji, w której wniosek zostanie złożony bez wyznaczonego i zaakceptowanego zastępcy (w przypadku planowanych urlopów). | Przełożony | wywiad-1, ustalenie U-03 |
| N-03 | „Wysyłanie maila z wnioskiem i czekanie na odpowiedź w morzu wiadomości” → potrzeba: cyfrowy przepływ wniosków z powiadomieniami w czasie rzeczywistym i szybką akceptacją przez przełożonego. | Pracownik | wywiad-1, cytat 1: „Wysyłam maila z wnioskiem do szefa, a on zapomina...” |
| N-04 | Urlop na żądanie w nagłych wypadkach musi zostać zgłoszony rano w dniu rozpoczęcia pracy, z natychmiastowym powiadomieniem przełożonego (zatwierdzenie ex post). | Pracownik | wywiad-1, ustalenie U-04 |
| N-05 | Pracownik potrzebuje możliwości zgłoszenia urlopu cyklicznego lub dłuższego wyprzedzenia planów urlopowych bez wielokrotnego powtarzania ręcznych czynności. | Pracownik | wywiad-1, ustalenie U-03 |
| N-06 | Dni wolne nie mogą przekraczać ustawowego rocznego limitu, a system musi automatycznie weryfikować poprawność salda przed przepuszczeniem wniosku. | Administrator | Karta Projektu / przepisy |
| N-07 | Pracownik chce mieć możliwość samodzielnego złożenia prośby o anulowanie zatwierdzonego wniosku urlopowego, bez konieczności pisania osobnych maili do kadr. | Pracownik | wywiad-1, rozstrzygnięcie Issue #12 |

## 2. Wymagania funkcjonalne (FR)

| ID | Treść | Źródło | Priorytet (MoSCoW) | Uwagi |
|---|---|---|---|---|
| FR-01 | System musi umożliwiać użytkownikom logowanie i uwierzytelnianie z podziałem na role (Pracownik, Kierownik, Administrator). | N-01, N-06 | **Must** | Podział uprawnień |
| FR-02 | System musi udostępniać pracownikowi panel podglądu bieżącego salda urlopowego (dni przysługujące, wykorzystane, pozostałe). | N-01, N-03 | **Must** | Widoczne po zalogowaniu |
| FR-03 | System musi umożliwiać pracownikowi składanie wniosku urlopowego z wyborem typu (wypoczynkowy, na żądanie, okolicznościowy) oraz przedziału dat. | N-01, N-03, N-05 | **Must** | Formularz wniosku |
| FR-04 | System musi wymuszać wskazanie pracownika zastępującego przy składaniu planowanego wniosku urlopowego. | N-02, N-05 | **Must** | Pole obowiązkowe |
| FR-05 | System musi automatycznie weryfikować po stronie serwera, czy pracownik posiada wystarczającą liczbę dni w saldie przed zapisaniem wniosku. | N-06 | **Must** | Walidacja biznesowa |
| FR-06 | System musi przesyłać powiadomienia e-mail do przełożonego o nowo złożonym wniosku urlopowym. | N-03 | **Must** | Serwer pocztowy |
| FR-07 | System musi umożliwiać kierownikowi przeglądanie listy wniosków podległych pracowników wraz z informacją o zastępstwach. | N-02, N-03 | **Must** | Panel kierownika |
| FR-08 | System musi umożliwiać kierownikowi zatwierdzenie lub odrzucenie wniosku urlopowego ze zmianą jego statusu. | N-03 | **Must** | Akceptacja / Odrzucenie |
| FR-09 | System musi automatycznie pomniejszać saldo urlopowe pracownika w momencie pozytywnego zatwierdzenia wniosku przez kierownika. | N-06 | **Must** | Aktualizacja salda |
| FR-10 | System musi udostępniać kalendarz nieobecności w ujęciu zespołowym i firmowym dla uprawnionych użytkowników. | N-01, N-03 | **Must** | Widok kalendarza |
| FR-11 | System musi obsługiwać tryb zgłaszania urlopu na żądanie w dniu jego wystąpienia z powiadomieniem priorytetowym dla kierownika. | N-04 | **Must** | Tryb natychmiastowy |
| FR-12 | System musi umożliwiać pracownikowi wysłanie prośby o anulowanie zatwierdzonego wniosku, wymagającą akceptacji kierownika. | N-07 | **Must** | Anulowanie wniosku |
| FR-13 | System musi umożliwiać administratorowi zarządzanie kontami użytkowników i strukturą organizacyjną firmy. | N-06 | **Must** | Panel administratora |
| FR-14 | System musi umożliwiać administratorowi/kadrom wprowadzanie oraz aktualizowanie rocznych limitów urlopowych dla pracowników. | N-06 | **Must** | Zarządzanie limitami |
| FR-15 | System musi generować podstawowe raporty i zestawienia nieobecności oraz historii urlopów w firmie. | N-01, N-03 | **Should** | Raporty kadrowe |

## 3. Wymagania niefunkcjonalne (NFR) — wg ISO/IEC 25010

| ID | Kategoria (ISO/IEC 25010) | Treść (mierzalna) | Źródło | Priorytet | Uwagi (sposób sprawdzenia) |
|---|---|---|---|---|---|
| NFR-01 | Wydajność (Performance Efficiency) | Czas ładowania głównych widoków (kalendarz, saldo, lista wniosków) nie powinien przekraczać 2 sekund przy standardowym obciążeniu. | N-01, N-03 | **Must** | test obciążeniowy |
| NFR-02 | Bezpieczeństwo (Security) | Wszystkie hasła użytkowników muszą być szyfrowane algorytmem bcrypt, a transmisja danych odbywać się przez HTTPS. | N-01, N-06 | **Must** | audyt bezpieczeństwa |
| NFR-03 | Użyteczność / Kompatybilność (Usability) | Interfejs systemu (UI) musi być w pełni responsywny i poprawnie działać na urządzeniach mobilnych oraz komputerach. | N-01, N-03, N-04 | **Must** | testy na urządzeniach mobilnych |
| NFR-04 | Niezawodność (Reliability) | Baza danych systemu musi posiadać mechanizm regularnych kopii zapasowych (backupów) wykonywanych co najmniej raz dziennie. | N-06 | **Must** | weryfikacja harmonogramu backupów |
| NFR-05 | Użyteczność (Usability) | Formularz składania wniosku urlopowego musi być intuicyjny i wymagać maksymalnie 3 kliknięć od otwarcia strony do przesłania zgłoszenia. | N-03, N-05 | **Should** | testy użyteczności (UX) |
| NFR-06 | Skalowabilidad (Maintainability) | Architektura systemowa musi umożliwiać bezproblemową rozbudowę o nowe role lub działy firmy bez przebudowy bazy danych. | N-06 | **Should** | przegląd architektury |
| NFR-07 | Zgodność (Compatibility / Compliance) | System musi uwzględniać polskie przepisy Kodeksu Pracy w zakresie naliczania limitów, urlopów na żądanie oraz rocznych rozliczeń. | N-06 | **Must** | weryfikacja prawna |
| NFR-08 | Utrzymaniowalność (Maintainability) | Kod źródłowy projektu musi być w pełni udokumentowany, a wersjonowanie zmian prowadzone w repozytorium GitHub zgodnie z ADR. | N-01 | **Must** | przegląd repozytorium |

## 4. Reguły biznesowe (BR)

| ID | Reguła | Źródło | Uwagi (których FR dotyczy) |
|---|---|---|---|
| **BR-01** | Suma dni wykorzystanych i zawnioskowanych nie może przekraczać przysługującego rocznego limitu urlopowego pracownika. | N-06 | FR-05, FR-09 |
| **BR-02** | Wniosek urlopowy o charakterze planowanym musi zawierać wskazane i zaakceptowane zastępstwo. | N-02 | FR-04, FR-07 |
| **BR-03** | Urlop na żądanie pomniejsza pulę urlopu wypoczynkowego i może być zgłoszony maksymalnie do 4 dni w roku kalendarzowym. | N-04 | FR-03, FR-11 |
| **BR-04** | Anulowanie zatwierdzonego wniosku wymaga ponownej akceptacji przez przełożonego w celu przywrócenia dni do salda pracownika. | N-07 | FR-12 |
| **BR-05** | Wniosek o urlop na żądanie musi zostać złożony najpóźniej w dniu rozpoczęcia pracy rano, przed godziną rozpoczęcia obowiązków. | N-04 | FR-11 |
=======
**Wersja:** 0.4  
**Data:** 07.12.2026  

## 1. Potrzeby

| ID   | Potrzeba (językiem klienta)                                                                                                                                                                                                    | Kto zgłosił        | Źródło                                                                    |
| ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------ | ------------------------------------------------------------------------- |
| N-01 | Pracownik chce w jednym czytelnym miejscu sprawdzić swoje saldo urlopowe oraz kalendarz zespołu przed złożeniem wniosku.                                                                                                       | Pracownik          | wywiad-1, ustalenie U-01                                                  |
| N-02 | System nie może dopuścić do sytuacji, w której wniosek dłuższy niż 3 dni zostanie złożony bez wyznaczonego zastępcy; zastępca musi potwierdzić zastępstwo przed decyzją przełożonego i nie może mieć wtedy własnego urlopu.    | Przełożony / Kadry | wywiad-1, ustalenie U-03; Karta zmiany — Temat 11                         |
| N-03 | „Wysyłanie maila z wnioskiem i czekanie na odpowiedź w morzu wiadomości” → potrzeba: cyfrowy przepływ wniosków z powiadomieniami w czasie rzeczywistym i szybką akceptacją przez przełożonego.                                 | Pracownik          | wywiad-1, cytat 1: „Wysyłam maila z wnioskiem do szefa, a on zapomina...” |
| N-04 | Urlop na żądanie w nagłych wypadkach musi zostać zgłoszony rano w dniu rozpoczęcia pracy, z natychmiastowym powiadomieniem przełożonego (zatwierdzenie ex post).                                                               | Pracownik          | wywiad-1, ustalenie U-04                                                  |
| N-05 | Pracownik potrzebuje możliwości zgłoszenia urlopu cyklicznego lub dłuższego wyprzedzenia planów urlopowych bez wielokrotnego powtarzania ręcznych czynności. **Poza zakresem wersji 1 (Won't)** — zob. rozdz. 5.                 | Pracownik          | wywiad-1, ustalenie U-03                                                  |
| N-06 | Dni wolne nie mogą przekraczać ustawowego rocznego limitu, a system musi automatycznie weryfikować poprawność salda przed przepuszczeniem wniosku.                                                                             | Administrator      | Karta Projektu / przepisy                                                 |
| N-07 | Pracownik chce mieć możliwość samodzielnego złożenia prośby o anulowanie zatwierdzonego wniosku urlopowego (oraz wycofania wniosku jeszcze nierozpatrzonego), bez pisania osobnych maili do kadr.                              | Pracownik          | wywiad-1, rozstrzygnięcie Issue #12; pytanie 6 z listy pytań do wywiadu   |

## 2. Wymagania funkcjonalne (FR)

| ID    | Treść                                                                                                                                                                                                                                                 | Źródło                    | Priorytet (MoSCoW) | Uwagi                                       |
| ----- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------- | ------------------ | ------------------------------------------- |
| FR-01 | System musi umożliwiać użytkownikom logowanie i uwierzytelnianie z podziałem na role (Pracownik, Przełożony, Administrator — w tym zadania Kadr).                                                                                                     | N-01, N-06                | **Must**           | Podział uprawnień                           |
| FR-02 | System musi udostępniać pracownikowi panel podglądu salda urlopowego (dni przysługujące, wykorzystane, zarezerwowane we wnioskach oczekujących, pozostałe) oraz historii jego wniosków, także z poprzednich lat.                                       | N-01, N-03                | **Must**           | Widoczne po zalogowaniu                     |
| FR-03 | System musi umożliwiać pracownikowi składanie wniosku urlopowego z wyborem typu (wypoczynkowy, na żądanie, okolicznościowy) oraz przedziału dat.                                                                                                       | N-01, N-03                | **Must**           | Formularz wniosku; BR-07, BR-08             |
| FR-04 | System musi wymuszać wskazanie pracownika zastępującego przy składaniu planowanego wniosku urlopowego trwającego dłużej niż 3 dni robocze oraz weryfikować, czy wskazany zastępca nie ma w tym okresie własnego zaplanowanego lub zatwierdzonego urlopu. | N-02, Karta zmiany (T-11) | **Must**           | Pole obowiązkowe > 3 dni; BR-02, BR-09      |
| FR-05 | System musi automatycznie weryfikować po stronie serwera, czy pracownik ma wystarczające saldo dostępne przed zapisaniem wniosku, a w razie braku salda zablokować zapis wniosku i wyświetlić komunikat o błędzie.                                    | N-06                      | **Must**           | Walidacja biznesowa; BR-01 (scalone FR-16) |
| FR-06 | System musi automatycznie wysyłać powiadomienie e-mail do bezpośredniego przełożonego w momencie złożenia nowego wniosku urlopowego (lub po potwierdzeniu zastępstwa, jeśli jest wymagane).                                                             | N-03                      | **Must**           | Serwer pocztowy (scalone FR-17); BR-10      |
| FR-07 | System musi umożliwiać przełożonemu przeglądanie listy wniosków podległych pracowników wraz z informacją o potwierdzonym zastępstwie.                                                                                                                 | N-02, N-03                | **Must**           | Panel przełożonego                          |
| FR-08 | System musi umożliwiać przełożonemu zatwierdzenie lub odrzucenie wniosku urlopowego ze zmianą jego statusu.                                                                                                                                           | N-03                      | **Must**           | Akceptacja / Odrzucenie                     |
| FR-09 | System musi automatycznie pomniejszać saldo urlopowe pracownika w momencie pozytywnego zatwierdzenia wniosku przez przełożonego.                                                                                                                      | N-06                      | **Must**           | Aktualizacja salda                          |
| FR-10 | System musi udostępniać kalendarz nieobecności w ujęciu zespołowym i firmowym dla uprawnionych użytkowników.                                                                                                                                          | N-01, N-03                | **Must**           | Widok kalendarza                            |
| FR-11 | System musi obsługiwać tryb zgłaszania urlopu na żądanie w dniu jego wystąpienia z powiadomieniem priorytetowym dla przełożonego; zgłoszenie podlega potwierdzeniu przez przełożonego ex post.                                                         | N-04                      | **Must**           | Tryb natychmiastowy; BR-03, BR-05           |
| FR-12 | System musi umożliwiać pracownikowi wysłanie prośby o anulowanie zatwierdzonego wniosku, wymagającą akceptacji przełożonego.                                                                                                                          | N-07                      | **Must**           | Anulowanie wniosku; BR-04                   |
| FR-13 | System musi umożliwiać administratorowi zarządzanie kontami użytkowników i strukturą organizacyjną firmy.                                                                                                                                             | N-06                      | **Must**           | Panel administratora                        |
| FR-14 | System musi umożliwiać administratorowi (w roli Kadr) wprowadzanie oraz aktualizowanie rocznych limitów urlopowych dla pracowników.                                                                                                                   | N-06                      | **Must**           | Zarządzanie limitami                        |
| FR-15 | System musi generować podstawowe raporty i zestawienia nieobecności oraz historii urlopów w firmie dla administratora (Kadr).                                                                                                                         | N-01, N-03                | **Should**         | Raporty kadrowe; US-08                      |
| FR-16 | ~~Blokowanie wniosku przy braku dni~~ — **scalone z FR-05** (treść przeniesiona do FR-05, Issue #29). Wiersz zachowano dla ciągłości numeracji.                                                                                                       | N-06                      | —                  | Nieużywane                                  |
| FR-17 | ~~Powiadomienie e-mail po złożeniu wniosku~~ — **scalone z FR-06**. Wiersz zachowano dla ciągłości numeracji.                                                                                                                                        | N-03                      | —                  | Nieużywane                                  |
| FR-18 | System musi umożliwiać pracownikowi anulowanie złożonego wniosku, który ma status „Oczekujący” lub „Oczekuje na zastępcę” (nie został jeszcze rozpatrzony), bez akceptacji przełożonego.                                                               | N-07                      | **Should**         | BR-06; zarezerwowane dni wracają do salda   |
| FR-19 | System musi wysyłać pracownikowi powiadomienie e-mail o decyzji przełożonego (zatwierdzenie, odrzucenie wniosku, decyzja w sprawie anulowania).                                                                                                       | N-03                      | **Should**         | Wynika z Karty projektu (funkcja nr 7)      |
| FR-20 | System musi powiadamiać wskazanego zastępcę oraz umożliwiać mu potwierdzenie albo odrzucenie przejęcia zastępstwa przed przekazaniem wniosku do przełożonego.                                                                                         | N-02, Karta zmiany (T-11) | **Must**           | BR-10; US-09                                |

## 3. Wymagania niefunkcjonalne (NFR) — wg ISO/IEC 25010

| ID     | Kategoria (ISO/IEC 25010)                        | Treść (mierzalna)                                                                                                                                                                                               | Źródło           | Priorytet  | Uwagi (sposób sprawdzenia)                  |
| ------ | ------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------- | ---------- | ------------------------------------------- |
| NFR-01 | Wydajność (Performance Efficiency)               | Czas ładowania głównych widoków (kalendarz, saldo, lista wniosków) musi wynosić nie więcej niż 2 s dla 95% żądań przy obciążeniu 50 jednoczesnych użytkowników (wartość do potwierdzenia z klientem).            | N-01, N-03       | **Must**   | test obciążeniowy                           |
| NFR-02 | Bezpieczeństwo (Security)                        | Hasła użytkowników muszą być przechowywane wyłącznie jako skrót algorytmem bcrypt (o ile przyjęto logowanie lokalne — zob. make-or-buy), a transmisja danych odbywać się przez HTTPS.                            | N-01, N-06       | **Must**   | audyt bezpieczeństwa                        |
| NFR-03 | Użyteczność (Usability)                          | Interfejs musi być responsywny: wszystkie funkcje dostępne i czytelne bez poziomego przewijania na ekranach o szerokości od 360 px oraz na komputerach.                                                          | N-01, N-03, N-04 | **Must**   | testy na urządzeniach mobilnych             |
| NFR-04 | Niezawodność (Reliability)                       | Baza danych systemu musi mieć mechanizm kopii zapasowych wykonywanych co najmniej raz dziennie.                                                                                                                 | N-06             | **Must**   | weryfikacja harmonogramu backupów           |
| NFR-05 | Użyteczność (Usability)                          | Złożenie wniosku urlopowego musi wymagać maksymalnie 3 kliknięć od ekranu głównego do wysłania zgłoszenia (nie licząc wypełniania pól formularza).                                                              | N-03             | **Should** | testy użyteczności (UX)                     |
| NFR-06 | Utrzymywalność (Maintainability)                 | Dodanie nowej roli lub działu firmy musi być możliwe zmianą danych konfiguracyjnych, bez zmiany schematu bazy danych.                                                                                           | N-06             | **Should** | przegląd architektury                       |
| NFR-07 | Przydatność funkcjonalna (Functional Suitability) | System musi poprawnie stosować przepisy Kodeksu pracy w zakresie rocznego limitu urlopu, urlopu na żądanie (4 dni w roku) i rozliczeń rocznych; reguły BR-01 i BR-03 pokryte testami.                          | N-06             | **Must**   | przegląd prawny + testy reguł               |
| NFR-08 | Utrzymywalność (Maintainability)                 | 100% zmian w gałęzi `main` musi wchodzić przez Pull Request z co najmniej jedną recenzją, zgodnie z ADR-001.                                                                                                    | N-01             | **Must**   | przegląd historii repozytorium              |
| NFR-09 | Użyteczność (Usability)                          | Formularz wniosku musi wyświetlać błędy walidacji (np. brak zastępcy, kolizja urlopu zastępcy, brak salda, zła kolejność dat) przed wysłaniem formularza, bez przeładowania strony.                            | N-03             | **Should** | testy UI formularza                         |

## 4. Reguły biznesowe (BR)

| ID        | Reguła                                                                                                                                                                   | Źródło                                    | Uwagi (których FR dotyczy) |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------- | -------------------------- |
| **BR-01** | Suma dni wykorzystanych (zatwierdzonych) i zarezerwowanych we wnioskach oczekujących, wraz z dniami nowego wniosku, nie może przekraczać rocznego limitu pracownika.     | N-06                                      | FR-05, FR-09, FR-14        |
| **BR-02** | Planowany wniosek urlopowy trwający dłużej niż 3 dni robocze musi zawierać wskazanego zastępcę; zastępstwo jest potwierdzane przez zastępcę i widoczne dla przełożonego. | N-02, Karta zmiany (Temat 11)             | FR-04, FR-07, FR-20        |
| **BR-03** | Urlop na żądanie pomniejsza pulę urlopu wypoczynkowego i może być zgłoszony maksymalnie do 4 dni w roku kalendarzowym.                                                    | N-04                                      | FR-03, FR-11               |
| **BR-04** | Anulowanie zatwierdzonego wniosku wymaga ponownej akceptacji przez przełożonego w celu przywrócenia dni do salda pracownika.                                              | N-07                                      | FR-12                      |
| **BR-05** | Wniosek o urlop na żądanie musi zostać złożony najpóźniej w dniu rozpoczęcia pracy rano, przed godziną rozpoczęcia obowiązków.                                            | N-04                                      | FR-11                      |
| **BR-06** | Wniosek w statusie „Oczekujący” lub „Oczekuje na zastępcę” może być anulowany przez pracownika bez akceptacji przełożonego; zarezerwowane dni wracają do salda dostępnego.| N-07                                      | FR-18                      |
| **BR-07** | Do liczby dni urlopu wlicza się wyłącznie dni robocze (bez weekendów i dni ustawowo wolnych od pracy).                                                                   | Karta projektu (ryzyka), NFR-07           | FR-03, FR-05               |
| **BR-08** | Urlop okolicznościowy nie pomniejsza puli urlopu wypoczynkowego i nie podlega weryfikacji salda z BR-01.                                                                  | Słownik (pojęcie: urlop okolicznościowy)  | FR-03, FR-05               |
| **BR-09** | Wskazany zastępca nie może posiadać w okresie wnioskowanego urlopu własnego zaplanowanego (oczekującego) ani zatwierdzonego urlopu.                                      | Karta zmiany (Temat 11)                   | FR-04, FR-20               |
| **BR-10** | Wniosek wymagający wskazania zastępcy trafia do akceptacji przełożonego dopiero po potwierdzeniu zastępstwa przez wskazanego pracownika.                                 | Karta zmiany (Temat 11)                   | FR-06, FR-07, FR-20        |
>>>>>>> Stashed changes

## 5. Ograniczenia

- **Ograniczenie technologiczne:** Wykorzystanie architektury trójwarstwowej oraz relacyjnej bazy danych (uzasadnienie: łatwość modelowania relacji użytkowników i wniosków).
- **Ograniczenie dziedzinowe:** Brak obsługi zwolnień lekarskich (L4), delegacji oraz list płac (uzasadnienie: przyjęty i zamknięty zakres OUT projektu).
- **Ograniczenie zasobów:** Prace zespołu realizowane są w ramach projektu akademickiego (uzasadnienie: wykorzystanie wyłącznie darmowych narzędzi open-source).

## 6. Historyjki użytkownika (dla wymagających „Must”)

### US-01: Podgląd salda i historii urlopów
**Jako** Pracownik, **chcę** widzieć moje aktualne saldo urlopowe oraz historię złożonych wniosków, **aby** wiedzieć, ile dni wolnych mogę jeszcze zaplanować.  
Wymagania: FR-01, FR-02, FR-15, NFR-01, NFR-03 · Priorytet: **Must**

Kryteria akceptacji:
- **Scenariusz 1: Pomyślne wyświetlenie salda**
  - **Given** pracownik jest zalogowany w systemie,
  - **When** przechodzi do zakładki „Moje saldo”,
  - **Then** widzi liczbę dni przysługujących, wykorzystanych oraz pozostałych do końca roku.
- **Scenariusz 2: Prędkość ładowania widoku**
  - **Given** baza danych zawiera historię wniosków użytkownika,
  - **When** użytkownik otwiera panel salda,
  - **Then** widok ładuje się w czasie poniżej 2 sekund.

### US-02: Przegląd kalendarza nieobecności
**Jako** Kierownik, **chcę** widzieć kalendarz nieobecności mojego zespołu, **aby** kontrolować obsadę i zapobiegać nakładaniu się urlopów.  
Wymagania: FR-01, FR-10, NFR-01, NFR-03 · Priorytet: **Must**

Kryteria akceptacji:
- **Scenariusz 1: Wyświetlenie grafiku zespołu**
  - **Given** kierownik jest zalogowany i wybiera widok kalendarza nieobecności,
  - **When** wskazuje bieżący miesiąc,
  - **Then** system prezentuje zatwierdzone urlopy wszystkich podwładnych w czytelnej formie siatki.

### US-03: Składanie wniosku urlopowego z zastępcą
<<<<<<< Updated upstream
**Jako** Pracownik, **chcę** złożyć wniosek urlopowy ze wskazaniem osoby zastępującej, **aby** formalnie zgłosić planowaną nieobecność.  
Wymagania: FR-03, FR-04, FR-05, BR-02 · Priorytet: **Must**

Kryteria akceptacji:
- **Scenariusz 1: Poprawne złożenie wniosku z zastępcą**
  - **Given** pracownik ma wystarczające saldo i wyznaczył pracownika zastępującego,
  - **When** wypełnia formularz wniosku i kliknie „Wyślij”,
  - **Then** wniosek trafia do przełożonego ze statusem „Oczekujący”.
- **Scenariusz 2: Blokada braku zastępstwa**
  - **Given** pracownik próbuje złożyć wniosek planowany bez wyboru zastępcy,
  - **When** klika przycisk wysłania wniosku,
  - **Then** system wyświetla komunikat o błędzie i uniemożliwia zapisanie wniosku.

### US-04: Zatwierdzanie wniosków przez przełożonego
**Jako** Kierownik, **chcę** akceptować lub odrzucać wnioski urlopowe podwładnych, **aby** zarządzać czasem pracy zespołu.  
Wymagania: FR-07, FR-08, FR-09, BR-01 · Priorytet: **Must**
=======

**Jako** Pracownik, **chcę** złożyć wniosek urlopowy (z obowiązkowym wskazaniem zastępcy dla wniosków dłuższych niż 3 dni robocze), **aby** formalnie zgłosić planowaną nieobecność.  
Wymagania: FR-03, FR-04, FR-05, FR-06, BR-01, BR-02, BR-07, BR-09 · Priorytet: **Must**

Kryteria akceptacji:

- **Scenariusz 1: Poprawne złożenie wniosku > 3 dni z dostępnym zastępcą**
  * **Given** pracownik ma wystarczające saldo dostępne, wybrał urlop na 5 dni roboczych oraz wskazał zastępcę, który nie ma urlopu w tym terminie,
  * **When** wypełnia formularz wniosku i kliknie „Wyślij”,
  * **Then** wniosek zapisuje się ze statusem „Oczekuje na zastępcę”, a wyznaczony zastępca otrzymuje powiadomienie z prośbą o potwierdzenie.
- **Scenariusz 2: Blokada braku zastępstwa dla wniosku > 3 dni**
  * **Given** pracownik próbuje złożyć planowany wniosek urlopowy dłuższy niż 3 dni robocze bez wyboru zastępcy,
  * **When** klika przycisk wysłania wniosku,
  * **Then** system wyświetla komunikat o błędzie i uniemożliwia zapisanie wniosku.
- **Scenariusz 3: Blokada wyboru zastępcy z kolidującym urlopem**
  * **Given** pracownik wybiera zastępcę, który w tym samym terminie ma już zatwierdzony lub oczekujący własny urlop,
  * **When** próbuje zatwierdzić wybór zastępcy lub wysłać wniosek,
  * **Then** system wyświetla komunikat o kolizji urlopowej zastępcy i blokuje zapis wniosku.
- **Scenariusz 4: Złożenie krótkiego wniosku (≤ 3 dni robocze)**
  * **Given** pracownik ma wystarczające saldo i składa planowany wniosek na 1–3 dni robocze bez wskazywania zastępcy,
  * **When** klika przycisk wysłania wniosku,
  * **Then** wniosek trafia bezpośrednio do przełożonego ze statusem „Oczekujący”.
- **Scenariusz 5: Blokada braku salda**
  * **Given** pracownik ma saldo dostępne 2 dni, a we wniosku wybrał 3 dni robocze,
  * **When** klika przycisk wysłania wniosku,
  * **Then** system wyświetla komunikat o braku wystarczającego salda i nie zapisuje wniosku.

### US-04: Zatwierdzanie wniosków przez przełożonego

**Jako** Przełożony, **chcę** akceptować lub odrzucać wnioski urlopowe podwładnych, **aby** zarządzać czasem pracy zespołu.  
Wymagania: FR-07, FR-08, FR-09, FR-19, BR-01, BR-10 · Priorytet: **Must**
>>>>>>> Stashed changes

Kryteria akceptacji:
- **Scenariusz 1: Zatwierdzenie wniosku i aktualizacja salda**
<<<<<<< Updated upstream
  - **Given** kierownik ma oczekujący wniosek na liście zadań,
  - **When** klika „Zatwierdź”,
  - **Then** status wniosku zmienia się na „Zatwierdzony”, a saldo pracownika zostaje automatycznie pomniejszone.
=======
  * **Given** przełożony ma oczekujący wniosek na liście zadań (po ewentualnym potwierdzeniu przez zastępcę),
  * **When** klika „Zatwierdź”,
  * **Then** status wniosku zmienia się na „Zatwierdzony”, a saldo pracownika zostaje automatycznie pomniejszone.
- **Scenariusz 2: Odrzucenie wniosku**
  * **Given** przełożony ma oczekujący wniosek na liście zadań,
  * **When** klika „Odrzuć”,
  * **Then** status wniosku zmienia się na „Odrzucony”, saldo pracownika nie zostaje pomniejszone, a zarezerwowane dni wracają do salda dostępnego.
- **Scenariusz 3: Powiadomienie pracownika o decyzji**
  * **Given** przełożony zatwierdził lub odrzucił wniosek,
  * **When** decyzja zostaje zapisana,
  * **Then** pracownik otrzymuje powiadomienie e-mail z informacją o decyzji.
>>>>>>> Stashed changes

### US-05: Obsługa urlopu na żądanie
**Jako** Pracownik, **chcę** zgłosić urlop na żądanie w trybie nagłym, **aby** poinformować pracodawcę o nieobecności w dniu jej wystąpienia.  
Wymagania: FR-03, FR-11, BR-03, BR-05 · Priorytet: **Must**

Kryteria akceptacji:
- **Scenariusz 1: Zgłoszenie rano w dniu pracy**
  - **Given** pracownik znajduje się w sytuacji nagłej i otwiera system rano,
  - **When** wybiera typ „Urlop na żądanie” i wysyła zgłoszenie,
  - **Then** system wysyła powiadomienie priorytetowe do kierownika, a wniosek trafia do akceptacji ex post.

### US-06: Anulowanie zatwierdzonego wniosku
**Jako** Pracownik, **chcę** poprosić o anulowanie zatwierdzonego wniosku urlopowego, **aby** odzyskać dni urlopowe w razie zmiany planów.  
Wymagania: FR-12, BR-04 · Priorytet: **Must**

Kryteria akceptacji:
<<<<<<< Updated upstream
- **Scenariusz 1: Wysłanie prośby o anulowanie**
  - **Given** pracownik posiada zatwierdzony wniosek, którego data jeszcze się nie rozpoczęła,
  - **When** wybiera opcję „Anuluj wniosek” i zatwierdza wybór,
  - **Then** wniosek zmienia status na oczekujący na anulowanie przez kierownika.
=======

- **Scenariusz 1: Wysłanie prośby o anulowanie zatwierdzonego wniosku**
  * **Given** pracownik posiada zatwierdzony wniosek, którego data jeszcze się nie rozpoczęła,
  * **When** wybiera opcję „Anuluj wniosek” i zatwierdza wybór,
  * **Then** wniosek zmienia status na „Oczekujący na anulowanie”.
- **Scenariusz 2: Akceptacja anulowania przez przełożonego**
  * **Given** wniosek ma status „Oczekujący na anulowanie”,
  * **When** przełożony wybiera „Zatwierdź anulowanie”,
  * **Then** status zmienia się na „Anulowany”, a dni wracają do salda pracownika.
- **Scenariusz 3: Odrzucenie anulowania przez przełożonego**
  * **Given** wniosek ma status „Oczekujący na anulowanie”,
  * **When** przełożony odrzuca prośbę,
  * **Then** wniosek pozostaje „Zatwierdzony”, a saldo się nie zmienia.
- **Scenariusz 4: Wycofanie wniosku nierozpatrzonego**
  * **Given** pracownik ma wniosek w statusie „Oczekujący” lub „Oczekuje na zastępcę”,
  * **When** wybiera „Anuluj wniosek”,
  * **Then** wniosek otrzymuje status „Anulowany” bez udziału przełożonego, a zarezerwowane dni wracają do salda dostępnego.
>>>>>>> Stashed changes

### US-07: Zarządzanie kontami i limitami przez administratora
**Jako** Administrator, **chcę** zarządzać kontami użytkowników oraz rocznymi limitami urlopowymi, **aby** utrzymać aktualność danych w systemie.  
Wymagania: FR-13, FR-14, NFR-02 · Priorytet: **Must**

Kryteria akceptacji:
- **Scenariusz 1: Zmiana limitu urlopowego pracownika**
  - **Given** administrator jest zalogowany w panelu administracyjnym,
  - **When** edytuje profil pracownika i zmienia roczny limit dni,
  - **Then** nowe saldo zostaje zapisane w bazie danych.

### US-09: Potwierdzenie lub odrzucenie zastępstwa

**Jako** Zastępca (pracownik wskazany we wniosku), **chcę** potwierdzić lub odrzucić prośbę o zastępstwo przed decyzją przełożonego, **aby** przełożony rozpatrywał wniosek dopiero po uzgodnieniu zastępstwa.  
Wymagania: FR-04, FR-20, BR-02, BR-09, BR-10 · Priorytet: **Must**

Kryteria akceptacji:

- **Scenariusz 1: Potwierdzenie zastępstwa**
  * **Given** pracownik został wskazany jako zastępca we wniosku o statusie „Oczekuje na zastępcę”,
  * **When** otwiera powiadomienie/panel zastępstw i klika „Potwierdź zastępstwo”,
  * **Then** status wniosku zmienia się na „Oczekujący” (na przełożonego), a przełożony otrzymuje powiadomienie e-mail do akceptacji.
- **Scenariusz 2: Odrzucenie zastępstwa**
  * **Given** pracownik został wskazany jako zastępca we wniosku o statusie „Oczekuje na zastępcę”,
  * **When** klika „Odrzuć zastępstwo” (z podaniem opcjonalnego powodu),
  * **Then** wniosek nie trafia do przełożonego, a wnioskodawca otrzymuje powiadomienie o odrzuceniu zastępstwa (dalsze postępowanie wg ustaleń Q-07).

## 7. Pytania otwarte

<<<<<<< Updated upstream
| Nr | Pytanie | Do kogo | Issue | Status |
|---|---|---|---|---|
| Q-01 | Czy urlop na żądanie wymaga formalnego zatwierdzenia przez kierownika w systemie? | Klient / Kierownik Kadr | #11 | Rozstrzygnięto (Tak, zatwierdzenie ex post) |
| Q-02 | Co się dzieje w przypadku nagłej rezygnacji z urlopu przez pracownika po jego zatwierdzeniu? | Klient | #12 | Rozstrzygnięto (Wniosek o anulowanie i akceptacja kierownika) |
=======
| Nr   | Pytanie                                                                                                                               | Do kogo                 | Issue | Status                                                         |
| ---- | ------------------------------------------------------------------------------------------------------------------------------------- | ----------------------- | ----- | -------------------------------------------------------------- |
| Q-01 | Czy urlop na żądanie wymaga formalnego zatwierdzenia przez przełożonego w systemie?                                                   | Klient / Kierownik Kadr | #11   | Rozstrzygnięto (Tak, zatwierdzenie ex post)                    |
| Q-02 | Co się dzieje w przypadku nagłej rezygnacji z urlopu przez pracownika po jego zatwierdzeniu?                                          | Klient                  | #12   | Rozstrzygnięto (Wniosek o anulowanie i akceptacja przełożonego) |
| Q-03 | Czy niewykorzystany urlop przechodzi na kolejny rok (urlop zaległy, termin 30 września)?                                              | Klient / Kadry          | —     | Otwarte                                                        |
| Q-04 | Kto rozpatruje wnioski, gdy przełożony jest nieobecny (ustalenie U-02 — delegacja uprawnień)?                                         | Klient                  | —     | Otwarte                                                        |
| Q-05 | Czy przełożony może odrzucić urlop na żądanie? (zgodnie z Kodeksem pracy co do zasady nie — do weryfikacji prawnej)                       | Klient / prawnik        | —     | Otwarte                                                        |
| Q-06 | W jakim formacie mają być eksportowane raporty (CSV, PDF)?                                                                            | Klient / Kadry          | —     | Otwarte                                                        |
| Q-07 | Co dzieje się z wnioskiem, gdy wskazany zastępca odrzuci zastępstwo lub nie odpowie w określonym czasie (np. zwrot do poprawy / anulowanie)? | Klient / Kadry          | —     | Otwarte (Karta zmiany — Temat 11)                              |
| Q-08 | Czy zmiana dotycząca potwierdzania zastępstwa dla wniosków powyżej 3 dni dotyczy także wniosków już złożonych i nierozpatrzonych?     | Klient / Kadry          | —     | Otwarte (Karta zmiany — Temat 11)                              |
>>>>>>> Stashed changes
