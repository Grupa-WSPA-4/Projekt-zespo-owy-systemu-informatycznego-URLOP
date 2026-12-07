# P-01: Składanie i rozpatrywanie planowanego wniosku urlopowego (TO-BE)

**Wersja:** 0.2 · **Właściciel:** @login · **Powiązane:** P-00 (AS-IS), P-02, P-03, P-04

## Cel procesu
Umożliwienie pracownikowi cyfrowego złożenia wniosku o urlop planowany wraz z automatyczną weryfikacją salda, uzgodnieniem zastępstwa (dla wniosków > 3 dni) oraz akceptacją przez przełożonego.

## Wyzwalacz (zdarzenie początkowe)
Potrzeba złożenia wniosku o urlop planowany (wypoczynkowy lub okolicznościowy) przez pracownika.

## Uczestnicy (tory i pule)
- **Pula: Organizacja (System URLOPY):**
  - Tor: **Pracownik** (wnioskodawca)
  - Tor: **System URLOPY**
  - Tor: **Zastępca** (pracownik wyznaczony do zastępstwa — aktywny dla wniosków > 3 dni)
  - Tor: **Przełożony**
- **Pula zewnętrzna:** Serwer poczty (SMTP)

## Wyniki (zdarzenia końcowe)
- Wniosek zatwierdzony (saldo pomniejszone)
- Wniosek odrzucony przez przełożonego
- Zastępstwo odrzucone przez zastępcę
- Rezygnacja pracownika przed zapisaniem wniosku

## Diagram (podgląd Mermaid)

> Uwaga: Plik źródłowy BPMN 2.0 należy zaktualizować w narzędziu modelującym (np. bpmn.io) zgodnie z poniższym przepływem i wyeksportować obok jako `P-01-wniosek-urlopowy.bpmn` oraz `P-01-wniosek-urlopowy.svg`.

```mermaid
flowchart TB
    subgraph PRAC["Pracownik"]
        S0(("Start: potrzeba urlopu"))
        A1["P-01.1 Sprawdź saldo i kalendarz zespołu"]
        A2["P-01.2 Wypełnij wniosek (daty, typ, ew. zastępca)"]
        G2{"Poprawić dane?"}
        E1((("Koniec: rezygnacja")))
    end

    subgraph SYS["System URLOPY"]
        A3["P-01.3 Zweryfikuj saldo, dni robocze i kolizję urlopu zastępcy"]
        G1{"Dane i reguły spełnione?"}
        G3{"Wniosek > 3 dni robocze?"}
        A4["P-01.4 Zapisz wniosek (Oczekuje na zastępcę) i powiadom zastępcę"]
        A6["P-01.6 Zapisz/zmień status na Oczekujący i powiadom przełożonego"]
        A7["P-01.7 Zmień status na Odrzucony (zastępstwo) i powiadom pracownika"]
        A9["P-01.9 Zmień status na Zatwierdzony, pomniejsz saldo i powiadom"]
        A10["P-01.10 Zmień status na Odrzucony, zwolnij rezerwację i powiadom"]
        E2((("Koniec: zastępstwo odrzucone")))
        E3((("Koniec: wniosek zatwierdzony")))
        E4((("Koniec: wniosek odrzucony")))
    end

    subgraph ZAST["Zastępca"]
        A5["P-01.5 Rozpatrz prośbę o zastępstwo"]
        G4{"Potwierdza zastępstwo?"}
    end

    subgraph PRZEL["Przełożony"]
        A8["P-01.8 Rozpatrz wniosek i potwierdzone zastępstwo"]
        G5{"Zatwierdzić wniosek?"}
    end

    MAIL["Pula: Serwer poczty (SMTP)"]

    S0 --> A1 --> A2 --> A3 --> G1
    G1 -->|"nie: komunikat błędu"| G2
    G2 -->|"tak"| A2
    G2 -->|"nie"| E1
    G1 -->|"tak"| G3
    G3 -->|"tak (BR-02, BR-10)"| A4 --> A5 --> G4
    G4 -->|"tak"| A6
    G4 -->|"nie"| A7 --> E2
    G3 -->|"nie (≤ 3 dni)"| A6
    A6 --> A8 --> G5
    G5 -->|"tak"| A9 --> E3
    G5 -->|"nie"| A10 --> E4

    A4 -.->|"e-mail"| MAIL
    A6 -.->|"e-mail"| MAIL
    A7 -.->|"e-mail"| MAIL
    A9 -.->|"e-mail"| MAIL
    A10 -.->|"e-mail"| MAIL
```

## Kroki procesu

| Krok | Tor | Typ zadania | Opis | Wymagania / BR |
|---|---|---|---|---|
| start | Pracownik | zdarzenie | Potrzeba złożenia planowanego wniosku urlopowego | — |
| P-01.1 | Pracownik | użytkownika | Sprawdzenie własnego salda oraz kalendarza nieobecności zespołu | FR-02, FR-10 |
| P-01.2 | Pracownik | użytkownika | Wypełnienie formularza wniosku (typ, daty, wskazanie zastępcy dla urlopu > 3 dni) | FR-03, FR-04, BR-02 |
| P-01.3 | System URLOPY | usługi | Walidacja salda dostępnego, liczenie dni roboczych oraz sprawdzenie, czy zastępca nie ma własnego urlopu w tym okresie | FR-04, FR-05, BR-01, BR-07, BR-08, BR-09 |
| bramka | System URLOPY | XOR | Dane i reguły spełnione? (nie → komunikat błędu i możliwość poprawy lub rezygnacji) | FR-05, NFR-09 |
| bramka | System URLOPY | XOR | Czy wniosek trwa dłużej niż 3 dni robocze? | BR-02, BR-10 |
| P-01.4 | System URLOPY | usługi | Zapis wniosku ze statusem `Oczekuje na zastępcę` i wysłanie powiadomienia do wskazanego zastępcy | FR-20, BR-10 |
| P-01.5 | Zastępca | użytkownika | Przegląd prośby o zastępstwo oraz decyzja (potwierdzenie lub odrzucenie) | FR-20, BR-10 |
| bramka | Zastępca | XOR | Czy zastępca potwierdza zastępstwo? | BR-10 |
| P-01.6 | System URLOPY | usługi | Zapis/zmiana statusu wniosku na `Oczekujący` i wysłanie powiadomienia e-mail do przełożonego | FR-06, FR-20, BR-10 |
| P-01.7 | System URLOPY | usługi | Obsługa odmowy zastępstwa i powiadomienie wnioskodawcy (szczegóły w Q-07) | FR-20 |
| P-01.8 | Przełożony | użytkownika | Przegląd wniosku wraz z informacją o potwierdzonym zastępstwie i podjęcie decyzji | FR-07, FR-08, BR-02 |
| bramka | Przełożony | XOR | Czy przełożony zatwierdza wniosek? | FR-08 |
| P-01.9 | System URLOPY | usługi | Zmiana statusu na `Zatwierdzony`, pomniejszenie salda urlopowego i powiadomienie pracownika | FR-08, FR-09, FR-19, BR-01 |
| P-01.10 | System URLOPY | usługi | Zmiana statusu na `Odrzucony`, zwolnienie zarezerwowanych dni i powiadomienie pracownika | FR-08, FR-19 |

## Wyjątki i ścieżki alternatywne

| Wyjątek | Gdzie | Reakcja | Wymaganie / BR |
|---|---|---|---|
| Brak wystarczającego salda | P-01.3 | Blokada zapisu wniosku, komunikat błędu, możliwość zmiany terminu | FR-05, BR-01 |
| Brak wskazanego zastępcy przy urlopie > 3 dni | P-01.3 | Blokada zapisu wniosku, komunikat o wymaganym zastępcy | FR-04, BR-02 |
| Wskazany zastępca ma własny urlop w tym terminie | P-01.3 | Blokada wyboru/zapisu, komunikat o kolizji urlopowej zastępcy | FR-04, BR-09 |
| Zastępca odrzuca zastępstwo | P-01.5 | Wniosek nie trafia do przełożonego; powiadomienie pracownika | FR-20, BR-10, Q-07 |
| Przełożony odrzuca wniosek | P-01.8 | Status `Odrzucony`, dni wracają do salda dostępnego, e-mail do pracownika | FR-08, FR-19 |
| Wycofanie wniosku przez pracownika przed decyzją | P-01.4 / P-01.6 | Obsługiwane przez osobny proces P-04 (anulowanie nierozpatrzonego wniosku) | FR-18, BR-06 |

## Zmiany względem AS-IS
- **Automatyzacja kontroli salda i kolizji:** System automatycznie wylicza dni robocze, sprawdza limit oraz weryfikuje, czy zastępca nie ma własnego urlopu (w AS-IS sprawdzały to ręcznie Kadry i Przełożony).
- **Nowy krok i rola (Zastępca):** Formalne potwierdzenie zastępstwa w systemie dla urlopów > 3 dni przed przekazaniem wniosku do przełożonego (w AS-IS ustalane nieformalnie ustnie lub na komunikatorze).
- **Eliminacja obiegu papierowego:** Powiadomienia e-mail i zmiana statusów w czasie rzeczywistym zastępują ręczne noszenie dokumentów między pracownikiem, przełożonym a kadrami.

## Otwarte pytania
- **Q-07:** Co dzieje się z wnioskiem po odrzuceniu zastępstwa lub braku odpowiedzi ze strony zastępcy w określonym czasie (automatyczne anulowanie czy powrót do edycji)?
- **Q-08:** Czy wymóg potwierdzania zastępstwa dla wniosków > 3 dni obejmuje wnioski już złożone przed wejściem zmiany w życie?
