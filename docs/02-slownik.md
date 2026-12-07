# Słownik pojęć (Wersja 0.4)

Niniejszy słownik zawiera kluczowe pojęcia biznesowe, statusy, role oraz pojęcia techniczne systemu **URLOPY**, uzupełnione o synonimy, homonimy i źródła pozyskania wiedzy (w tym wnioski z wywiadu z klientem).

## 1. Pojęcia biznesowe i dziedzinowe

### 1. Wniosek urlopowy
* **Nazwa pojęcia:** Wniosek urlopowy
* **Definicja:** Dokument cyfrowy składany przez pracownika w systemie, zawierający prośbę o udzielenie dni wolnych od pracy w określonym przedziale czasowym.
* **Typy / Warianty:** Urlop wypoczynkowy, urlop na żądanie, urlop okolicznościowy.
* **Synonim:** Podanie o urlop
* **Homonim:** —
* **Źródło:** Wymagania wstępne / Wywiad 1
* **Aktorzy / Relacje:** Składany przez **Pracownika**, weryfikowany i zatwierdzany przez **Przełożonego**.

### 2. Limit urlopowy (Pula dni)
* **Nazwa pojęcia:** Limit urlopowy
* **Definicja:** Roczna liczba dni wolnych przysługujących pracownikowi na mocy Kodeksu Pracy lub umowy, od której odejmowane są dni zatwierdzonych urlopów.
* **Synonim:** Pula urlopowa, wymiar urlopu
* **Homonim:** —
* **Źródło:** Karta Projektu / Wywiad 1
* **Zasady biznesowe:** Liczba dni jest wprowadzana lub aktualizowana przez **Administratora / Kadry** na początku roku kalendarzowego.

### 3. Saldo urlopowe
* **Nazwa pojęcia:** Saldo urlopowe
* **Definicja:** Aktualny stan dni urlopowych pracownika wyrażony wzorem: $\text{Limit przysługujący} - \text{Dni wykorzystane (zatwierdzone)}$. Saldo zmniejsza się dopiero po zatwierdzeniu wniosku przez przełożonego.
* **Synonim:** Stan konta urlopowego
* **Homonim:** —
* **Źródło:** Analiza wymagań funkcjonalnych (FR-02, FR-09)
* **Aktorzy / Relacje:** Widoczne dla **Pracownika**, **Przełożonego** oraz **Administratora (Kadr)**.

### 4. Saldo dostępne
* **Nazwa pojęcia:** Saldo dostępne (do wnioskowania)
* **Definicja:** Liczba dni, które pracownik może jeszcze zawnioskować: $\text{Saldo urlopowe} - \text{Dni zarezerwowane we wnioskach „Oczekujący”}$. Na jego podstawie system weryfikuje nowy wniosek (FR-05, BR-01).
* **Synonim:** Pula do zaplanowania
* **Homonim:** —
* **Źródło:** Doprecyzowanie BR-01 / FR-05 (Issue #29)
* **Zasady biznesowe:** Wniosek odrzucony lub anulowany zwalnia zarezerwowane dni.

### 5. Urlop na żądanie
* **Nazwa pojęcia:** Urlop na żądanie
* **Definicja:** Szczególna forma urlopu wypoczynkowego (maksymalnie 4 dni w roku kalendarzowym), zgłaszana w trybie natychmiastowym najpóźniej rano w dniu rozpoczęcia pracy.
* **Synonim:** Zgłoszenie rano / nagłe wolne
* **Homonim:** —
* **Źródło:** Wywiad 1 (U-04)
* **Zasady biznesowe:** Dni te są odejmowane z ogólnego limitu urlopu wypoczynkowego pracownika. Zgłoszenie jest rejestrowane od razu (status „Oczekujący”) z powiadomieniem priorytetowym, a przełożony potwierdza je ex post; dni odejmowane są z salda w momencie potwierdzenia (BR-03, BR-05).

### 6. Urlop okolicznościowy
* **Nazwa pojęcia:** Urlop okolicznościowy
* **Definicja:** Dodatkowe dni wolne przysługujące pracownikowi z tytułu szczególnych wydarzeń życiowych (np. ślub, narodziny dziecka, pogrzeb).
* **Synonim:** Wolne okolicznościowe
* **Homonim:** —
* **Źródło:** Standardy Kodeksu Pracy
* **Zasady biznesowe:** Nie pomniejsza podstawowej puli urlopu wypoczynkowego (BR-08).
* **Typowe wydarzenia:** ślub własny, ślub dziecka, narodziny dziecka, pogrzeb członka rodziny.

### 7. Opieka nad dzieckiem (art. 188 KP)
* **Nazwa pojęcia:** Zwolnienie od pracy z tytułu opieki nad dzieckiem
* **Definicja:** Płatne zwolnienie od pracy dla pracownika wychowującego dziecko w wieku do 14 lat — 2 dni lub 16 godzin w roku kalendarzowym (art. 188 Kodeksu pracy).
* **Synonim:** Opieka nad dzieckiem do 14 lat
* **Homonim:** —
* **Źródło:** Kodeks pracy; Issue #40
* **Zasady biznesowe:** W systemie traktowane jako wariant urlopu okolicznościowego — nie pomniejsza puli urlopu wypoczynkowego (BR-08).

### 8. Urlop wypoczynkowy
* **Nazwa pojęcia:** Urlop wypoczynkowy
* **Definicja:** Podstawowy, płatny urlop pracownika, którego roczny wymiar (limit) wynika z Kodeksu pracy; pomniejsza saldo urlopowe po zatwierdzeniu wniosku.
* **Synonim:** Urlop płatny, wypoczynek
* **Homonim:** —
* **Źródło:** Kodeks pracy / Karta projektu
* **Zasady biznesowe:** Wymaga wskazania zastępcy przy urlopie planowanym (BR-02).

### 9. Dzień roboczy
* **Nazwa pojęcia:** Dzień roboczy
* **Definicja:** Dzień, który nie jest sobotą, niedzielą ani dniem ustawowo wolnym od pracy. Tylko dni robocze są wliczane do liczby dni urlopu.
* **Synonim:** Dzień pracujący
* **Homonim:** —
* **Źródło:** Karta projektu (ryzyka), BR-07
* **Zasady biznesowe:** Liczbę dni we wniosku system liczy automatycznie (FR-03, FR-05).

### 10. Kalendarz nieobecności
* **Nazwa pojęcia:** Kalendarz nieobecności
* **Definicja:** Moduł wizualny prezentujący harmonogram zatwierdzonych oraz planowanych urlopów w ujęciu zespołu lub całej firmy.
* **Synonim:** Grafik zespołu, harmonogram nieobecności
* **Homonim:** Plan urlopów (w firmowym żargonie oznaczający sztywne roczne plany)
* **Źródło:** Wywiad 1
* **Aktorzy / Relacje:** Używany przez **Przełożonego** i **Pracowników** do planowania pracy i zapobiegania nakładaniu się nieobecności.

### 11. Zastępstwo
* **Nazwa pojęcia:** Zastępstwo
* **Definicja:** Wskazanie innego pracownika, który przejmuje kluczowe obowiązki służbowe osoby przebywającej na urlopie w wybranym okresie.
* **Synonim:** Osoba zastępująca, zastępca
* **Homonim:** —
* **Źródło:** Wywiad 1 (U-03)
* **Zasady biznesowe:** Przy planowanym urlopie pracownik samodzielnie wyznacza zastępcę, natomiast w sytuacjach nagłych (np. urlop na żądanie) osobę wspierającą wskazuje przełożony (rozstrzygnięcie Issue #12). Zastępstwo weryfikuje przełożony przy rozpatrywaniu wniosku (BR-02).

### 12. Rok rozliczeniowy
* **Nazwa pojęcia:** Rok rozliczeniowy
* **Definicja:** Okres 12 miesięcy (zgodny z rokiem kalendarzowym), w którym naliczany i rozliczany jest przysługujący limit urlopowy.
* **Synonim:** Rok kalendarzowy
* **Homonim:** —
* **Źródło:** Karta Projektu

---

## 2. Statusy i cykl życia wniosku

### 13. Status: Oczekujący
* **Nazwa pojęcia:** Status: Oczekujący
* **Definicja:** Początkowy stan wniosku urlopowego tuż po złożeniu go przez pracownika. Wniosek oczekuje na decyzję przełożonego.
* **Synonim:** Do akceptacji / Nowy wniosek
* **Homonim:** —
* **Źródło:** Projekt systemowy

### 14. Status: Zatwierdzony
* **Nazwa pojęcia:** Status: Zatwierdzony
* **Definicja:** Stan wniosku zaakceptowanego przez przełożonego. Oznacza formalne udzielenie urlopu i automatyczne odjęcie dni z salda pracownika.
* **Synonim:** Zaakceptowany / Przyjęty
* **Homonim:** —
* **Źródło:** Projekt systemowy

### 15. Status: Odrzucony
* **Nazwa pojęcia:** Status: Odrzucony
* **Definicja:** Stan wniosku, który nie został zaakceptowany przez przełożonego. Zarezerwowane dni wracają do salda dostępnego.
* **Synonim:** Odrzucone podanie
* **Homonim:** —
* **Źródło:** Projekt systemowy

### 16. Status: Anulowany
* **Nazwa pojęcia:** Status: Anulowany
* **Definicja:** Stan wniosku wycofanego przez pracownika przed jego rozpoczęciem: dla wniosku zatwierdzonego po akceptacji przełożonego (dni wracają do salda), dla wniosku „Oczekujący” bez udziału przełożonego (BR-06).
* **Synonim:** Wycofany
* **Homonim:** —
* **Źródło:** Wywiad 1 (Rozstrzygnięcie Issue #12)

### 17. Status: Oczekujący na anulowanie
* **Nazwa pojęcia:** Status: Oczekujący na anulowanie
* **Definicja:** Stan zatwierdzonego wniosku, dla którego pracownik złożył prośbę o anulowanie, a przełożony jeszcze nie podjął decyzji. Dni nadal są odjęte z salda.
* **Synonim:** Anulowanie w toku
* **Homonim:** —
* **Źródło:** US-06, BR-04, Issue #40

---

## 3. Aktorzy i uprawnienia (Systemowe)

### 18. Pracownik (Rola)
* **Nazwa pojęcia:** Pracownik
* **Definicja:** Podstawowa rola w systemie uprawniająca do składania wniosków, wyznaczania zastępców, podglądu własnego salda, historii oraz kalendarza zespołu.
* **Synonim:** Użytkownik podstawowy
* **Homonim:** —
* **Źródło:** Karta Projektu / Diagram Kontekstowy

### 19. Przełożony (Rola)
* **Nazwa pojęcia:** Przełożony
* **Definicja:** Rola uprawniająca do weryfikacji, akceptowania lub odrzucania wniosków złożonych przez podległych pracowników oraz podglądu grafiku zespołu.
* **Synonim:** Kierownik, Szef, Manager (w dokumentacji używamy terminu „Przełożony”)
* **Homonim:** —
* **Źródło:** Karta Projektu / Wywiad 1

### 20. Administrator (Rola)
* **Nazwa pojęcia:** Administrator (Kadry)
* **Definicja:** Rola posiadająca pełne uprawnienia techniczne i organizacyjne w systemie: zarządzanie kontami użytkowników, przydzielanie ról oraz zarządzanie rocznymi limitami urlopowymi oraz generowanie raportów nieobecności (zadania Kadr/HR). Kadry nie są osobną rolą systemową.
* **Synonim:** Admin, Kadry, HR
* **Homonim:** —
* **Źródło:** Aktualizacja diagramu kontekstowego (Zgodność z zakresem IN)

---

## 4. Pojęcia techniczne i architektoniczne

### 21. Architektura trójwarstwowa
* **Nazwa pojęcia:** Architektura trójwarstwowa
* **Definicja:** Wzorzec podziału aplikacji na trzy niezależne warstwy: warstwę prezentacji (interfejs użytkownika), warstwę logiki biznesowej (serwer) oraz warstwę danych (baza danych).
* **Synonim:** 3-tier architecture
* **Homonim:** —
* **Źródło:** Karta Projektu

### 22. Interfejs programistyczny aplikacji (API)
* **Nazwa pojęcia:** Interfejs programistyczny aplikacji
* **Definicja:** Zbiór reguł i protokołów umożliwiający bezpieczną komunikację i wymianę danych pomiędzy interfejsem użytkownika a serwerem.
* **Synonim:** API
* **Homonim:** —
* **Źródło:** Dokumentacja architektoniczna

### 23. Encja bazy danych
* **Nazwa pojęcia:** Encja bazy danych
* **Definicja:** Obiekt w bazie danych reprezentujący kluczową strukturę informacji w systemie (np. Użytkownik, Wniosek Urlopowy, Limit Urlopowy).
* **Synonim:** Tabela / Model danych
* **Homonim:** —
* **Źródło:** Dokumentacja bazy danych

### 24. Walidacja biznesowa
* **Nazwa pojęcia:** Walidacja biznesowa
* **Definicja:** Logika po stronie serwera sprawdzająca poprawność wprowadzonych danych przed zapisem (np. czy data zakończenia nie jest wcześniejsza niż data rozpoczęcia, czy pracownik posiada wystarczającą liczbę dni w saldie).
* **Synonim:** Reguła walidacyjna
* **Homonim:** —
* **Źródło:** Wymagania niefunkcjonalne / biznesowe

### 25. Repozytorium kodu
* **Nazwa pojęcia:** Repozytorium kodu
* **Definicja:** Centralne miejsce przechowywania kodu źródłowego, historii zmian oraz dokumentacji projektu na platformie programistycznej (GitHub).
* **Synonim:** Repo / Git repository
* **Homonim:** —
* **Źródło:** ADR-001
