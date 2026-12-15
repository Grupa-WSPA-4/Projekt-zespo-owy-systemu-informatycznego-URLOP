# Mapa ekranów i przepływy użytkownika (User Flows) – System URLOPY

**Wersja:** 0.8  
**Powiązane dokumenty:** `docs/09-interfejs/README.md`, `docs/macierz-sledzenia.md` (`v0.4`), `docs/09-interfejs/test-uzytecznosci-plan.md`

---

## 1. Mapa ekranów i nawigacja (Information Architecture)

Po poprawnym uwierzytelnieniu system kieruje użytkownika do widoku głównego (`E-01 Dashboard pracownika`), z którego dostępna jest nawigacja boczna (menu główne) dopasowana do uprawnień roli:

| ID Ekranu | Nazwa ekranu | Dostępne role | Główne elementy interfejsu | Możliwe przejścia (nawigacja) |
| :--- | :--- | :--- | :--- | :--- |
| **E-01** | Dashboard pracownika | Pracownik, Przełożony, HR | Karta z aktualnym saldem dni urlopowych, tabela historii wniosków, przycisk *Nowy wniosek*, akcja *Anuluj wniosek* | → `E-02`, `E-03`, `E-04` *(dla Przełożonego)*, `E-05` *(dla HR)* |
| **E-02** | Formularz wniosku urlopowego | Pracownik, Przełożony, HR | Wybór typu urlopu (*Wypoczynkowy* / *Na żądanie*), kalendarz dat od–do, licznik dni, lista wyboru zastępcy, przycisk *Wyślij wniosek* | → `E-01` (po wysłaniu lub anulowaniu) |
| **E-03** | Kalendarz zespołu | Pracownik, Przełożony, HR | Siatka miesięczna z zaznaczonymi zatwierdzonymi nieobecnościami współpracowników w dziale, filtr działu | → `E-01`, `E-02` |
| **E-04** | Panel przełożonego | Przełożony | Lista oczekujących wniosków podwładnych, podgląd wyznaczonego zastępcy oraz salda pracownika, przyciski *Akceptuj* i *Odrzuć* | → `E-01`, `E-03` |
| **E-05** | Panel administracyjny / HR | Administrator / HR | Lista pracowników i struktura działów, formularz edycji rocznego limitu dni urlopowych, zarządzanie rolami | → `E-01`, `E-03` |

---

## 2. Przepływy użytkownika (User Flows)

### Przepływ 1: Złożenie wniosku o urlop wypoczynkowy ze wskazaniem zastępcy
**Powiązane wymagania:** `US-03`, `US-05` (`FR-03`, `FR-04`, `FR-05`, `FR-06`)

1. **[E-01 Dashboard pracownika]** Użytkownik weryfikuje dostępną pulę dni i klika przycisk **Nowy wniosek**.
2. **[E-02 Formularz wniosku urlopowego]** Wybiera rodzaj urlopu (*Urlop wypoczynkowy*) oraz zakres dat (od–do).
3. **[E-02 Formularz wniosku urlopowego]** System automatycznie przelicza liczbę dni roboczych i sprawdza, czy mieści się w dostępnym limicie.
   * *Ścieżka alternatywna (brak limitu):* System blokuje przycisk wysyłki i wyświetla komunikat o przekroczeniu dostępnej puli dni.
4. **[E-02 Formularz wniosku urlopowego]** Użytkownik wybiera z listy rozwijanej osobę zastępującą (pole obowiązkowe) i klika **Wyślij wniosek**.
5. **[E-01 Dashboard pracownika]** System zapisuje wniosek ze statusem *Oczekujący*, wysyła powiadomienie e-mail do przełożonego i wyświetla potwierdzenie na ekranie głównym.

---

### Przepływ 2: Zgłoszenie urlopu na żądanie
**Powiązane wymagania:** `US-08` (`FR-11`)

1. **[E-01 Dashboard pracownika]** Użytkownik klika **Nowy wniosek**.
2. **[E-02 Formularz wniosku urlopowego]** Przełącza typ wniosku na **Urlop na żądanie** (system automatycznie podpowiada bieżącą datę oraz weryfikuje limit 4 dni w roku kalendarzowym).
3. **[E-02 Formularz wniosku urlopowego]** Użytkownik potwierdza zgłoszenie przyciskiem **Wyślij wniosek**.
4. **[E-01 Dashboard pracownika]** Wniosek zostaje zarejestrowany w trybie pilnym, a powiadomienie trafia natychmiast do przełożonego.

---

### Przepływ 3: Weryfikacja zastępstwa i akceptacja wniosku przez przełożonego
**Powiązane wymagania:** `US-04`, `US-06` (`FR-07`, `FR-08`, `FR-09`)

1. **[E-01 Dashboard pracownika]** Przełożony przechodzi z menu głównego do zakładki **Panel przełożonego**.
2. **[E-04 Panel przełożonego]** Wybiera z listy wniosek ze statusem *Oczekujący* i otwiera jego szczegóły.
3. **[E-04 Panel przełożonego]** Sprawdza termin nieobecności oraz osobę wskazaną jako zastępca (w razie potrzeby może podejrzeć obłożenie zespołu w `E-03 Kalendarz zespołu`).
4. **[E-04 Panel przełożonego]** Klika przycisk **Akceptuj** (lub **Odrzuć** z podaniem powodu).
5. **[E-04 Panel przełożonego]** System zmienia status wniosku na *Zatwierdzony*, automatycznie pomniejsza saldo urlopowe pracownika oraz nanosi nieobecność na `E-03 Kalendarz zespołu`.