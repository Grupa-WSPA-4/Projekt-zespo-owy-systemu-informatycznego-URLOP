# Rejestr ryzyk

**Wersja:** 0.1 (07.12.2026)

Skala: prawdopodobieństwo i wpływ — Niskie / Średnie / Wysokie.

| ID | Ryzyko | Dlaczego jest problemem | Prawdop. | Wpływ | Reakcja (zapobieganie / plan B) | Właściciel | Status |
|---|---|---|---|---|---|---|---|
| R-01 | Błędy w logice kalendarza i liczeniu dni roboczych | Nakładanie się urlopów lub błędne liczenie dni z pominięciem weekendów i świąt (BR-07) | Średnie | Wysokie | Testy jednostkowe reguł BR-01/BR-07; tabela świąt lub API świąt | Andrii (logika i testy) | Otwarte |
| R-02 | Zbyt złożone uprawnienia i akceptacja | Wielopoziomowa akceptacja (np. zastępca przełożonego, ustalenie U-02) skomplikuje kod | Średnie | Średnie | Uprościć do jednego przełożonego; delegację odłożyć (Q-04) | Mukhammed (analiza) | Otwarte |
| R-03 | Rozbieżności między dokumentami | Różne numeracje US/UC, role i statusy w plikach powodują błędy w implementacji i ocenie | Wysokie | Średnie | Macierz śledzenia jako źródło prawdy; lista kontrolna w PR (zgodność ID, ról, słownika) | Yevhenii (koordynacja) | Otwarte |
| R-04 | Brak dostępu do SSO uczelni lub SMTP | Logowanie i powiadomienia e-mail mogą nie działać (Q-07) | Średnie | Wysokie | Plan B: logowanie lokalne z bcrypt, własny serwer testowy SMTP | Yauheni (architektura) | Otwarte |
| R-05 | Niejasne przepisy (urlop na żądanie, zaległy, proporcjonalny) | Błędne reguły naliczania mogą być niezgodne z Kodeksem pracy | Średnie | Wysokie | Weryfikacja prawna (NFR-07), pytania Q-03, Q-05, Q-08 do klienta | Mukhammed (analiza) | Otwarte |
| R-06 | Konflikty przy scalaniu zmian w Markdown | Równoległa praca nad tymi samymi plikami (ADR-001) | Średnie | Niskie | Małe PR, krótkie gałęzie, podział plików między osoby | Yevhenii (koordynacja) | Otwarte |
| R-07 | Niewystarczająca wydajność widoku kalendarza | Kalendarz firmowy z wieloma wnioskami może przekroczyć 2 s (NFR-01) | Niskie | Średnie | Paginacja, indeksy w bazie, test obciążeniowy | Yauheni (baza danych) | Otwarte |
