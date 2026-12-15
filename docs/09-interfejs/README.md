# Projekt interfejsu i prototypowanie (UI/UX) – System URLOPY

**Wersja:** 0.8  
**Powiązane dokumenty:** `docs/macierz-sledzenia.md` (`v0.4`), `docs/09-interfejs/test-uzytecznosci-plan.md`

---

## 1. Link do prototypu klikalnego
* **Prototyp interaktywny (Figma):** `[Wklej tutaj link do prototypu Figma]`

---

## 2. Zestawienie ekranów systemu
* **E-01 Dashboard pracownika** — widok główny pracownika z aktualnym saldem dni urlopowych, historią wniosków oraz opcją anulowania zatwierdzonego urlopu.
* **E-02 Formularz wniosku urlopowego** — kreator składania wniosku (urlop wypoczynkowy oraz urlop na żądanie) z automatyczną weryfikacją limitu i polem wyboru zastępcy.
* **E-03 Kalendarz zespołu** — widok współdzielonego harmonogramu zatwierdzonych nieobecności w dziale.
* **E-04 Panel przełożonego** — lista oczekujących wniosków podwładnych z podglądem wyznaczonych zastępstw oraz przyciskami akceptacji/odrzucenia.
* **E-05 Panel administracyjny / HR** — zarządzanie kontami użytkowników, strukturą zespołów oraz rocznymi limitami dni wolnych.

---

## 3. Kluczowe scenariusze objęte prototypem
1. **Złożenie wniosku o urlop ze wskazaniem zastępcy** (`E-01` → `E-02` → `E-01`).
2. **Zgłoszenie jednodniowego urlopu na żądanie** (`E-01` → `E-02`).
3. **Rozpatrzenie wniosku pracownika przez przełożonego** (`E-04`).

---

## 4. Zawartość katalogu `docs/09-interfejs/`
* `README.md` — dokumentacja przeglądowa modułu UI oraz link do prototypu.
* `mapa-ekranow-i-przeplywy.md` — mapa nawigacji oraz przepływy użytkownika (User Flows).
* `test-uzytecznosci-plan.md` — scenariusz i zadania do testów użyteczności.
* `wireframes-eksport.pdf` *(lub pliki `.png`)* — statyczny eksport ekranów prototypu.