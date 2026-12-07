# Aktorzy i katalog przypadków użycia – System URLOPY

## 1. Aktorzy

| Aktor | Typ aktora | Rola i opis w systemie |
| :--- | :--- | :--- |
| **Pracownik** | Główny (ludzki) | Składa wnioski urlopowe (zwykłe i na żądanie), wskazuje zastępcę, anuluje wnioski, sprawdza saldo i historię oraz przegląda kalendarz nieobecności zespołu. |
| **Przełożony** | Główny (ludzki) | Rozpatruje wnioski podwładnych (akceptuje lub odrzuca), potwierdza urlopy na żądanie ex post, decyduje o anulowaniu, weryfikuje zastępstwa i monitoruje dostępność w kalendarzu. (Synonimy: Kierownik, Manager.) |
| **Administrator (Kadry)** | Główny (ludzki) | Zarządza kontami, strukturą zespołów i rocznymi limitami urlopowymi oraz generuje raporty nieobecności. Zadania Kadr/HR realizuje ta sama rola — Kadry nie są osobną rolą systemową. |
| **Serwer e-mail** | Pomocniczy (system zewnętrzny) | Wysyła powiadomienia o wnioskach i decyzjach. |

## 2. Katalog przypadków użycia

| ID | Przypadek użycia | Główny aktor | Źródło (US / FR) | Cel biznesowy |
| :--- | :--- | :--- | :--- | :--- |
| **UC-00** | Logowanie do systemu | Pracownik, Przełożony, Administrator | warunek wstępny US-01–US-08 (FR-01) | Uwierzytelnienie i przydział uprawnień według roli. |
| **UC-01** | Podgląd salda i historii urlopów | Pracownik | US-01 (FR-02) | Szybkie sprawdzenie dostępnych dni i historii wniosków. |
| **UC-02** | Podgląd kalendarza nieobecności | Pracownik, Przełożony | US-02 (FR-10) | Wgląd w nieobecności zespołu, uniknięcie kolizji terminów. |
| **UC-03** | Złożenie planowanego wniosku urlopowego | Pracownik | US-03 (FR-03, FR-04, FR-05, FR-06) | Cyfrowe zgłoszenie urlopu z zastępcą i weryfikacją salda. |
| **UC-04** | Zgłoszenie urlopu na żądanie | Pracownik | US-05 (FR-11) | Szybkie zgłoszenie nagłej nieobecności z limitem 4 dni w roku. |
| **UC-05** | Anulowanie zatwierdzonego wniosku | Pracownik (pomocniczo Przełożony) | US-06 (FR-12) | Wycofanie zatwierdzonego urlopu i zwrot dni do salda. |
| **UC-06** | Rozpatrzenie wniosku urlopowego | Przełożony | US-04 (FR-07, FR-08, FR-09, FR-19) | Decyzja w sprawie wniosku i aktualizacja salda. |
| **UC-07** | Zarządzanie kontami i limitami | Administrator | US-07 (FR-13, FR-14) | Aktualna baza pracowników i limitów urlopowych. |
| **UC-08** | Anulowanie nierozpatrzonego wniosku | Pracownik | US-06 (FR-18) | Wycofanie wniosku „Oczekujący” bez udziału przełożonego. |
| **UC-09** | Generowanie raportów nieobecności | Administrator (Kadry) | US-08 (FR-15) | Zestawienia urlopów dla potrzeb kadr i księgowości. |
