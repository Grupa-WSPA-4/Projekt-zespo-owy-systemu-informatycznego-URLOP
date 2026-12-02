
# Scenariusze szczegółowe — System URLOPY

## UC-03 — Złożenie planowanego wniosku urlopowego

**Aktor główny:** Pracownik

**Cel:** Złożenie wniosku o planowany urlop.

**Warunki wstępne:**
- Pracownik jest zalogowany w systemie.
- Pracownik posiada konto w systemie.

**Wyzwalacz:** Pracownik wybiera opcję „Nowy wniosek”.

**Scenariusz główny:**

1. Pracownik otwiera formularz nowego wniosku.
2. Wybiera typ urlopu.
3. Wprowadza datę rozpoczęcia i zakończenia urlopu.
4. Wskazuje pracownika zastępującego.
5. System sprawdza poprawność danych.
6. System sprawdza dostępne saldo urlopowe pracownika.
7. System sprawdza, czy wskazano zaakceptowane zastępstwo.
8. Pracownik wysyła wniosek.
9. System zapisuje wniosek ze statusem „Oczekujący”.
10. System wysyła powiadomienie e-mail do kierownika.

**Scenariusze alternatywne:**

- A1: Pracownik nie posiada wystarczającego salda. System wyświetla komunikat o błędzie i blokuje wysłanie wniosku.
- A2: Pracownik nie wskazał zastępcy. System wyświetla komunikat o błędzie i blokuje wysłanie wniosku.
- A3: Zastępstwo nie zostało zaakceptowane. System nie pozwala wysłać planowanego wniosku.

**Warunki końcowe:**
- Wniosek zostaje zapisany w systemie ze statusem „Oczekujący”.
- Kierownik otrzymuje powiadomienie e-mail.

**Wymagania powiązane:** FR-03, FR-04, FR-05, FR-06, FR-16, FR-17, BR-01, BR-02.

---

## UC-06 — Rozpatrzenie wniosku urlopowego

**Aktor główny:** Kierownik

**Cel:** Zatwierdzenie lub odrzucenie wniosku pracownika.

**Warunki wstępne:**
- Kierownik jest zalogowany w systemie.
- W systemie znajduje się wniosek ze statusem „Oczekujący”.

**Wyzwalacz:** Kierownik otwiera listę oczekujących wniosków.

**Scenariusz główny:**

1. Kierownik otwiera panel swoich zadań.
2. System wyświetla listę wniosków pracowników.
3. Kierownik wybiera konkretny wniosek.
4. System wyświetla szczegóły wniosku oraz informację o zastępstwie.
5. Kierownik wybiera opcję „Zatwierdź”.
6. System zmienia status wniosku na „Zatwierdzony”.
7. System automatycznie pomniejsza saldo urlopowe pracownika.

**Scenariusze alternatywne:**

- A1: Kierownik wybiera opcję „Odrzuć”. System zmienia status wniosku na „Odrzucony”.
- A2: Wniosek zostaje odrzucony. Saldo urlopowe pracownika nie zostaje pomniejszone.

**Warunki końcowe:**
- Wniosek ma odpowiedni status.
- W przypadku zatwierdzenia saldo pracownika zostaje pomniejszone.

**Wymagania powiązane:** FR-07, FR-08, FR-09, BR-01.

---

## UC-04 — Zgłoszenie urlopu na żądanie

**Aktor główny:** Pracownik

**Cel:** Zgłoszenie nagłej nieobecności w dniu rozpoczęcia pracy.

**Warunki wstępne:**
- Pracownik jest zalogowany w systemie.
- Pracownik znajduje się w sytuacji wymagającej nagłego urlopu.

**Wyzwalacz:** Pracownik wybiera opcję „Urlop na żądanie”.

**Scenariusz główny:**

1. Pracownik otwiera formularz wniosku.
2. Wybiera typ „Urlop na żądanie”.
3. Wskazuje dzień rozpoczęcia urlopu.
4. System sprawdza, czy zgłoszenie następuje rano, przed rozpoczęciem obowiązków pracownika.
5. System sprawdza limit czterech dni urlopu na żądanie w roku kalendarzowym.
6. Pracownik wysyła zgłoszenie.
7. System zapisuje wniosek.
8. System wysyła priorytetowe powiadomienie do kierownika.
9. Wniosek trafia do akceptacji ex post.

**Scenariusze alternatywne:**

- A1: Przekroczono limit czterech dni. System informuje o braku możliwości zgłoszenia urlopu w tym trybie.
- A2: Zgłoszenie następuje po rozpoczęciu obowiązków. Warunek zgłoszenia urlopu na żądanie nie jest spełniony.

**Warunki końcowe:**
- Zgłoszenie zostaje zapisane.
- Kierownik otrzymuje priorytetowe powiadomienie.

**Wymagania powiązane:** FR-03, FR-11, BR-03, BR-05.

---

## UC-05 — Anulowanie zatwierdzonego wniosku

**Aktor główny:** Pracownik

**Aktor pomocniczy:** Kierownik

**Cel:** Anulowanie wcześniej zatwierdzonego wniosku urlopowego.

**Warunki wstępne:**
- Pracownik jest zalogowany.
- Wniosek ma status „Zatwierdzony”.
- Data rozpoczęcia urlopu jeszcze nie nastąpiła.

**Wyzwalacz:** Pracownik wybiera opcję „Anuluj wniosek”.

**Scenariusz główny:**

1. Pracownik otwiera historię swoich wniosków.
2. Wybiera zatwierdzony wniosek.
3. Wybiera opcję „Anuluj wniosek”.
4. System zapisuje prośbę o anulowanie.
5. Status wniosku zmienia się na „Oczekujący na anulowanie”.
6. Kierownik otwiera prośbę o anulowanie.
7. Kierownik wybiera opcję „Zatwierdź anulowanie”.
8. System zmienia status wniosku na „Anulowany”.
9. System przywraca dni urlopowe do salda pracownika.

**Scenariusze alternatywne:**

- A1: Kierownik odrzuca prośbę o anulowanie. Wniosek pozostaje zatwierdzony, a saldo nie zostaje przywrócone.

**Warunki końcowe:**
- Wniosek zostaje anulowany albo pozostaje zatwierdzony.
- Saldo zostaje przywrócone tylko po zaakceptowaniu anulowania.

**Wymagania powiązane:** FR-12, BR-04.

---

## UC-07 — Zarządzanie kontami i limitami

**Aktor główny:** Administrator

**Cel:** Zarządzanie kontami użytkowników oraz rocznymi limitami urlopowymi.

**Warunki wstępne:**
- Administrator jest zalogowany w systemie.
- Administrator posiada dostęp do panelu administracyjnego.

**Wyzwalacz:** Administrator otwiera panel zarządzania użytkownikami.

**Scenariusz główny:**

1. Administrator otwiera panel administracyjny.
2. System wyświetla listę użytkowników.
3. Administrator wybiera pracownika.
4. System wyświetla dane pracownika.
5. Administrator edytuje dane konta lub roczny limit urlopowy.
6. Administrator zapisuje zmiany.
7. System aktualizuje dane w bazie danych.
8. Nowe informacje są dostępne w systemie.

**Scenariusze alternatywne:**

- A1: Administrator nie wprowadza żadnych zmian. Dane pozostają bez zmian.

**Warunki końcowe:**
- Dane użytkownika lub roczny limit zostają zaktualizowane w systemie.

**Wymagania powiązane:** FR-13, FR-14.

---
