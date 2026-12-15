# Plan testów użyteczności (Usability Testing Plan) – System URLOPY

**Wersja:** 1.0  
**Powiązane artefakty:** Prototyp klikalny (`docs/09-interfejs/README.md`), Macierz śledzenia (`v0.4`)

---

## 1. Cel badania
Celem testów użyteczności jest weryfikacja ergonomii, intuicyjności nawigacji oraz kompletności prototypu systemu **URLOPY** przed rozpoczęciem implementacji. Badanie ma wykazać, czy użytkownicy bez wcześniejszego szkolenia są w stanie samodzielnie zrealizować kluczowe scenariusze biznesowe (wnioskowanie o urlop, wyznaczanie zastępstw, akceptacja wniosków oraz zarządzanie limitami).

## 2. Profil uczestników i środowisko testowe
* **Liczba uczestników:** 3–5 osób (studenci wcielający się w role: *Pracownik*, *Przełożony*, *Administrator / HR*).
* **Metoda badania:** Moderowany test zadaniowy z głośnym myśleniem (*Think-Aloud Protocol*) na klikalnym prototypie.
* **Narzędzie / Środowisko:** Przeglądarka internetowa (desktop), prototyp interaktywny (Figma / eksport PDF).

---

## 3. Scenariusze zadań testowych

### Zadanie 1 (T-01): Sprawdzenie salda urlopowego i dostępności zespołu
* **Rola:** Pracownik
* **Powiązane wymagania / ekrany:** `US-01`, `US-02` (`FR-02`, `FR-10`) | `E-01`, `E-03`
* **Treść zadania dla uczestnika:**  
  *„Planujesz wyjazd w przyszłym miesiącu. Sprawdź, ile dni urlopu wypoczynkowego pozostało Ci do wykorzystania w bieżącym roku, a następnie przejdź do kalendarza zespołu, aby upewnić się, że nikt z Twojego działu nie ma w tym terminie zaplanowanej nieobecności.”*
* **Ścieżka oczekiwana:** `E-01 Dashboard pracownika` (odczyt salda) → przejście do `E-03 Kalendarz zespołu` (weryfikacja dat).
* **Kryterium sukcesu:** Uczestnik poprawnie odczytuje liczbę dostępnych dni i znajduje widok kalendarza zespołu w czasie poniżej 45 sekund bez pomocy moderatora.

---

### Zadanie 2 (T-02): Złożenie wniosku o urlop wypoczynkowy ze wskazaniem zastępcy
* **Rola:** Pracownik
* **Powiązane wymagania / ekrany:** `US-03`, `US-05` (`FR-03`, `FR-04`, `FR-05`) | `E-01`, `E-02`
* **Treść zadania dla uczestnika:**  
  *„Złóż wniosek o 5 dni urlopu wypoczynkowego (od poniedziałku do piątku w przyszłym miesiącu). Podczas wypełniania formularza wskaż współpracownika, który przejmie Twoje obowiązki podczas nieobecności, i wyślij wniosek do akceptacji.”*
* **Ścieżka oczekiwana:** `E-01 Dashboard pracownika` → przycisk *Nowy wniosek* → `E-02 Formularz wniosku` (wybór typu urlopu, dat, zastępcy) → zatwierdzenie i powrót na dashboard ze statusem *Oczekujący*.
* **Kryterium sukcesu:** Wniosek zostaje poprawnie wysłany z przypisanym zastępcą, a system wyświetla potwierdzenie złożenia.

---

### Zadanie 3 (T-03): Zgłoszenie urlopu na żądanie
* **Rola:** Pracownik
* **Powiązane wymagania / ekrany:** `US-08` (`FR-11`) | `E-01`, `E-02`
* **Treść zadania dla uczestnika:**  
  *„Rano okazało się, że z przyczyn nagłych nie możesz dziś pojawić się w pracy. Zgłoś w systemie jednodniowy urlop na żądanie na dzień dzisiejszy.”*
* **Ścieżka oczekiwana:** `E-01 Dashboard pracownika` → `E-02 Formularz wniosku` → wybór trybu *Urlop na żądanie* i dzisiejszej daty → wysłanie zgłoszenia.
* **Kryterium sukcesu:** Uczestnik bez problemu odnajduje opcję urlopu na żądanie i rejestruje nieobecność poniżej 30 sekund.

---

### Zadanie 4 (T-04): Weryfikacja zastępstwa i akceptacja wniosku podwładnego
* **Rola:** Przełożony
* **Powiązane wymagania / ekrany:** `US-04`, `US-06` (`FR-07`, `FR-08`, `FR-09`) | `E-04`
* **Treść zadania dla uczestnika:**  
  *„Otrzymałeś informację o nowym wniosku urlopowym od członka Twojego zespołu. Otwórz panel przełożonego, sprawdź, kogo pracownik wyznaczył na swoje zastępstwo, a następnie zaakceptuj wniosek.”*
* **Ścieżka oczekiwana:** `E-04 Panel przełożonego` (lista wniosków oczekujących) → podgląd szczegółów wniosku i osoby zastępującej → kliknięcie *Akceptuj*.
* **Kryterium sukcesu:** Przełożony odnajduje informację o zastępcy przed podjęciem decyzji i zmienia status wniosku na *Zatwierdzony*.

---

### Zadanie 5 (T-05): Aktualizacja rocznego limitu urlopowego pracownika
* **Rola:** Administrator / Kadry (HR)
* **Powiązane wymagania / ekrany:** `US-09`, `US-10` (`FR-13`, `FR-14`) | `E-05`
* **Treść zadania dla uczestnika:**  
  *„Nowy pracownik dostarczył dokumenty potwierdzające wyższy staż pracy, co uprawnia go do 26 dni urlopu zamiast 20. Odszukaj jego profil w panelu administracyjnym i zaktualizuj roczną pulę dni.”*
* **Ścieżka oczekiwana:** `E-05 Panel administracyjny / HR` → wyszukanie pracownika na liście → edycja wymiaru urlopu (zmiana z 20 na 26) → zapisanie zmian.
* **Kryterium sukcesu:** Zmiana limitu zostaje zapisana bez błędów nawigacji w czasie poniżej 60 sekund.

---

## 4. Mierzone metryki i kryteria zaliczenia
Podczas każdego zadania moderator odnotowuje następujące wskaźniki:
* **Skuteczność (Task Completion Rate):** czy zadanie zostało ukończone samodzielnie (Tak / Tak z podpowiedzią / Nie).
* **Czas wykonania zadania:** mierzony w sekundach od momentu przeczytania polecenia do osiągnięcia ekranu końcowego.
* **Liczba błędów / zbędnych kliknięć:** miejsca, w których użytkownik kliknął niewłaściwy element lub miał wątpliwości co do działania interfejsu.
* **Subiektywna ocena (1–5):** krótka ocena łatwości wykonania zadania po każdym scenariuszu.