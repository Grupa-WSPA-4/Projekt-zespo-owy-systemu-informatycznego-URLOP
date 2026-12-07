# Scenariusze szczegółowe — System URLOPY

**Wersja:** 0.3 (07.12.2026)

---

## UC-03 — Złożenie planowanego wniosku urlopowego

**Aktor główny:** Pracownik  
**Aktor pomocniczy:** Serwer e-mail  
**Cel:** Złożenie wniosku o planowany urlop (ze wskazaniem zastępcy dla wniosków dłuższych niż 3 dni robocze).

**Warunki wstępne:**
- Pracownik jest zalogowany w systemie (UC-00).
- Pracownik ma przypisanego bezpośredniego przełożonego.

**Wyzwalacz:** Pracownik wybiera opcję „Nowy wniosek”.

**Scenariusz główny (wniosek > 3 dni robocze):**
1. Pracownik otwiera formularz nowego wniosku.
2. Wybiera typ urlopu (wypoczynkowy lub okolicznościowy).
3. Wprowadza datę rozpoczęcia i zakończenia urlopu.
4. Dla wniosku trwającego dłużej niż 3 dni robocze wskazuje pracownika zastępującego (BR-02).
5. System sprawdza poprawność dat i liczy dni robocze (BR-07).
6. System sprawdza saldo dostępne pracownika (BR-01) — dla urlopu okolicznościowego krok pomijany (BR-08).
7. System weryfikuje, czy wskazano zastępcę oraz czy zastępca nie ma w tym okresie własnego zaplanowanego lub zatwierdzonego urlopu (BR-02, BR-09).
8. Pracownik wysyła wniosek.
9. System zapisuje wniosek ze statusem „Oczekuje na zastępcę” i rezerwuje dni w saldzie dostępnym.
10. System wysyła powiadomienie e-mail do wskazanego zastępcy z prośbą o potwierdzenie (FR-20, BR-10).

**Scenariusze alternatywne:**
- A1 (krok 6): Saldo dostępne jest mniejsze niż liczba żądanych dni. System wyświetla komunikat o błędzie i blokuje zapis wniosku.
- A2 (krok 7): Wniosek trwa dłużej niż 3 dni robocze, a pracownik nie wskazał zastępcy. System wyświetla komunikat o błędzie i blokuje zapis wniosku.
- A3 (krok 7): Wskazany zastępca posiada w tym samym okresie własny zaplanowany (oczekujący) lub zatwierdzony urlop (BR-09). System wyświetla komunikat o kolizji urlopowej zastępcy i blokuje zapis wniosku.
- A4 (krok 4–10): Wniosek trwa 3 dni robocze lub krócej. Wskazanie zastępcy nie jest wymagane; system zapisuje wniosek bezpośrednio ze statusem „Oczekujący” i wysyła powiadomienie e-mail do przełożonego (FR-06).
- A5 (krok 5): Data zakończenia jest wcześniejsza niż data rozpoczęcia lub termin pokrywa się z innym wnioskiem pracownika. System wyświetla komunikat i prosi o poprawę dat.

**Warunki końcowe:**
- Sukces (> 3 dni): wniosek zapisany ze statusem „Oczekuje na zastępcę”, dni zarezerwowane, zastępca powiadomiony.
- Sukces (≤ 3 dni): wniosek zapisany ze statusem „Oczekujący”, dni zarezerwowane, przełożony powiadomiony.
- Porażka (A1–A3, A5): wniosek nie jest zapisany, saldo bez zmian.

**Wymagania powiązane:** FR-03, FR-04, FR-05, FR-06, FR-20, BR-01, BR-02, BR-07, BR-08, BR-09, BR-10, NFR-09.

---

## UC-04 — Zgłoszenie urlopu na żądanie

**Aktor główny:** Pracownik  
**Aktor pomocniczy:** Serwer e-mail, Przełożony (potwierdzenie ex post w UC-06)  
**Cel:** Zgłoszenie nagłej nieobecności w dniu rozpoczęcia pracy.

**Warunki wstępne:**
- Pracownik jest zalogowany w systemie.
- Pracownik nie wykorzystał jeszcze 4 dni urlopu na żądanie w roku kalendarzowym.

**Wyzwalacz:** Pracownik wybiera opcję „Urlop na żądanie”.

**Scenariusz główny:**
1. Pracownik otwiera formularz wniosku i wybiera typ „Urlop na żądanie” (data początkowa = dzisiaj).
2. System sprawdza, czy zgłoszenie następuje przed godziną rozpoczęcia obowiązków pracownika (BR-05).
3. System sprawdza limit 4 dni w roku kalendarzowym (BR-03) i saldo dostępne (BR-01).
4. Pracownik wysyła zgłoszenie.
5. System zapisuje wniosek ze statusem „Oczekujący” (tryb na żądanie).
6. System wysyła priorytetowe powiadomienie e-mail do przełożonego (FR-11).
7. Przełożony potwierdza zgłoszenie ex post (UC-06); wtedy status zmienia się na „Zatwierdzony” i saldo zostaje pomniejszone.

**Scenariusze alternatywne:**
- A1 (krok 3): Przekroczono limit 4 dni na żądanie. System informuje, że zgłoszenie w tym trybie jest niemożliwe, i nie zapisuje wniosku.
- A2 (krok 2): Zgłoszenie następuje po godzinie rozpoczęcia obowiązków. System odmawia trybu „na żądanie” i proponuje złożenie zwykłego wniosku (UC-03).
- A3 (krok 3): Saldo dostępne jest zbyt niskie. System wyświetla komunikat i blokuje zgłoszenie.

**Warunki końcowe:**
- Sukces: zgłoszenie zapisane jako „Oczekujący”, przełożony powiadomiony priorytetowo.
- Porażka (A1–A3): zgłoszenie niezapisane.

**Wymagania powiązane:** FR-03, FR-06, FR-11, BR-01, BR-03, BR-05.

---

## UC-05 — Anulowanie zatwierdzonego wniosku

**Aktor główny:** Pracownik  
**Aktor pomocniczy:** Przełożony, Serwer e-mail  
**Cel:** Anulowanie wcześniej zatwierdzonego wniosku urlopowego i odzyskanie dni.

**Warunki wstępne:**
- Pracownik jest zalogowany.
- Wniosek ma status „Zatwierdzony”.
- Data rozpoczęcia urlopu jeszcze nie nastąpiła.

**Wyzwalacz:** Pracownik wybiera opcję „Anuluj wniosek”.

**Scenariusz główny:**
1. Pracownik otwiera historię swoich wniosków.
2. Wybiera zatwierdzony wniosek i opcję „Anuluj wniosek”.
3. System zapisuje prośbę o anulowanie i zmienia status na „Oczekujący na anulowanie”.
4. System powiadamia przełożonego.
5. Przełożony otwiera prośbę i wybiera „Zatwierdź anulowanie”.
6. System zmienia status na „Anulowany” i przywraca dni do salda pracownika (BR-04).
7. System wysyła pracownikowi powiadomienie o decyzji (FR-19).

**Scenariusze alternatywne:**
- A1 (krok 5): Przełożony odrzuca prośbę. Wniosek pozostaje „Zatwierdzony”, saldo bez zmian, pracownik otrzymuje powiadomienie.
- A2 (krok 2): Urlop już się rozpoczął. System nie udostępnia opcji anulowania i wyświetla komunikat.

**Warunki końcowe:**
- Wniosek jest „Anulowany” (dni przywrócone) albo pozostaje „Zatwierdzony”.
- Saldo jest przywrócone wyłącznie po zaakceptowaniu anulowania.

**Wymagania powiązane:** FR-12, FR-19, BR-04.

---

## UC-06 — Rozpatrzenie wniosku urlopowego

**Aktor główny:** Przełożony  
**Aktor pomocniczy:** Serwer e-mail  
**Cel:** Zatwierdzenie lub odrzucenie wniosku pracownika (w tym potwierdzenie urlopu na żądanie ex post).

**Warunki wstępne:**
- Przełożony jest zalogowany w systemie.
- W systemie jest wniosek ze statusem „Oczekujący” pracownika podległego temu przełożonemu (dla wniosków > 3 dni — po wcześniejszym potwierdzeniu przez zastępcę).

**Wyzwalacz:** Przełożony otwiera listę oczekujących wniosków.

**Scenariusz główny:**
1. Przełożony otwiera panel swoich zadań.
2. System wyświetla listę wniosków podwładnych (FR-07).
3. Przełożony wybiera wniosek.
4. System wyświetla szczegóły wniosku wraz z informacją o potwierdzonym zastępstwie (jeśli dotyczy); przełożony może sprawdzić kalendarz zespołu (UC-02).
5. Przełożony wybiera „Zatwierdź”.
6. System zmienia status wniosku na „Zatwierdzony”.
7. System pomniejsza saldo urlopowe pracownika (FR-09).
8. System wysyła pracownikowi powiadomienie o decyzji (FR-19).

**Scenariusze alternatywne:**
- A1 (krok 5): Przełożony wybiera „Odrzuć”. Status zmienia się na „Odrzucony”, saldo nie jest pomniejszone, a zarezerwowane dni wracają do salda dostępnego; pracownik otrzymuje powiadomienie.
- A2 (krok 3): Wniosek został w międzyczasie anulowany przez pracownika (UC-08). System informuje przełożonego i nie pozwala podjąć decyzji.
- A3 (krok 5): Wniosek dotyczy urlopu na żądanie. Przełożony potwierdza go ex post; możliwość odrzucenia takiego zgłoszenia czeka na rozstrzygnięcie Q-05.

**Warunki końcowe:**
- Wniosek ma status „Zatwierdzony” lub „Odrzucony”.
- Po zatwierdzeniu saldo pracownika jest pomniejszone; pracownik został powiadomiony.

**Wymagania powiązane:** FR-07, FR-08, FR-09, FR-11, FR-19, BR-01, BR-02, BR-10.

---

## UC-07 — Zarządzanie kontami i limitami

**Aktor główny:** Administrator (Kadry)  
**Cel:** Zarządzanie kontami użytkowników, strukturą zespołów i rocznymi limitami urlopowymi.

**Warunki wstępne:**
- Administrator jest zalogowany i ma dostęp do panelu administracyjnego.

**Wyzwalacz:** Administrator otwiera panel zarządzania użytkownikami.

**Scenariusz główny:**
1. Administrator otwiera panel administracyjny.
2. System wyświetla listę użytkowników.
3. Administrator wybiera pracownika (lub dodaje nowego).
4. System wyświetla dane pracownika.
5. Administrator edytuje dane konta (rola, przełożony, dział) lub roczny limit urlopowy.
6. Administrator zapisuje zmiany.
7. System waliduje dane (BR-01) i zapisuje je w bazie danych.
8. Zmiany są od razu widoczne w systemie.

**Scenariusz alternatywne:**
- A1 (krok 7): Nowy limit jest mniejszy niż suma dni wykorzystanych i zarezerwowanych. System odrzuca zmianę i wyświetla komunikat.
- A2 (krok 7): Login lub e-mail nowego konta już istnieje. System odrzuca zapis i prosi o poprawę.
- A3 (krok 6): Administrator anuluje edycję. Dane pozostają bez zmian.

**Warunki końcowe:**
- Sukces: dane konta lub limit zaktualizowane.
- Porażka (A1–A3): dane niezmienione.

**Wymagania powiązane:** FR-13, FR-14, BR-01, NFR-02.

---

## UC-10 — Potwierdzenie lub odrzucenie zastępstwa

**Aktor główny:** Zastępca (Pracownik wskazany we wniosku)  
**Aktor pomocniczy:** Serwer e-mail  
**Cel:** Potwierdzenie lub odrzucenie prośby o zastępstwo przed przekazaniem wniosku urlopowego (> 3 dni) do akceptacji przełożonego.

**Warunki wstępne:**
- Zastępca jest zalogowany w systemie (UC-00).
- W systemie istnieje wniosek ze statusem „Oczekuje na zastępcę”, w którym użytkownik został wskazany jako zastępca.

**Wyzwalacz:** Zastępca otwiera sekcję próśb o zastępstwo (lub przechodzi z powiadomienia e-mail).

**Scenariusz główny:**
1. Zastępca otwiera listę oczekujących próśb o zastępstwo.
2. System wyświetla szczegóły wniosku (wnioskodawca, przedział dat, liczba dni).
3. Zastępca wybiera opcję „Potwierdź zastępstwo”.
4. System ponownie weryfikuje brak kolizji terminu z urlopem zastępcy (BR-09).
5. System zmienia status wniosku z „Oczekuje na zastępcę” na „Oczekujący” (na decyzję przełożonego).
6. System wysyła powiadomienie e-mail do przełożonego wnioskodawcy (FR-06, BR-10).

**Scenariusze alternatywne:**
- A1 (krok 3): Zastępca wybiera opcję „Odrzuć zastępstwo” (z opcjonalnym podaniem powodu). Wniosek nie trafia do przełożonego, a system powiadamia wnioskodawcę o odrzuceniu zastępstwa (dalsza obsługa statusu według rozstrzygnięcia Q-07).
- A2 (krok 4): W międzyczasie zastępca złożył lub uzyskał zatwierdzenie własnego urlopu kolidującego z terminem zastępstwa. System blokuje potwierdzenie i informuje o kolizji (BR-09).
- A3 (krok 2): Wnioskodawca w międzyczasie wycofał wniosek (UC-08). System informuje, że prośba jest nieaktualna.

**Warunki końcowe:**
- Sukces: status wniosku zmieniony na „Oczekujący”, przełożony powiadomiony.
- Odrzucenie (A1): wniosek nie jest przekazywany do przełożonego, wnioskodawca otrzymał powiadomienie.

**Wymagania powiązane:** FR-04, FR-06, FR-20, BR-02, BR-09, BR-10.
