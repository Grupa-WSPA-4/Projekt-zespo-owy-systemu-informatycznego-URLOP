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
