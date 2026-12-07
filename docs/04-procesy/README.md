# Modele procesów biznesowych (BPMN)

| ID | Proces | Plik BPMN | Eksport | Realizuje |
|---|---|---|---|---|
| P-00 | Obieg papierowy wniosku urlopowego (AS-IS) | `as-is-obieg-papierowy.bpmn` | `.svg` | notatki: `P-00-as-is-notatki.md` |
| P-01 | Składanie i rozpatrzenie wniosku (TO-BE) | `to-be-skladanie-wniosku.bpmn` | `.svg` | FR-03–FR-09, FR-19; UC-03, UC-06 |
| P-02 | Anulowanie zatwierdzonego wniosku (TO-BE) | `to-be-anulowanie-wniosku.bpmn` | `.svg` | FR-12, FR-19; UC-05 |
| P-03 | Zgłoszenie urlopu na żądanie (TO-BE) | `to-be-urlop-na-zadanie.bpmn` | `.svg` | FR-11; UC-04 |
| P-04 | Anulowanie wniosku nierozpatrzonego (TO-BE) | do zamodelowania (`to-be-anulowanie-nierozpatrzonego.bpmn`) | — | FR-18; UC-08 |

Funkcje proste (podgląd salda, kalendarz, panel administratora, raporty) nie mają osobnych modeli BPMN.

## Ustalenia obowiązujące w modelach TO-BE (zgodne z wymaganiami)

**P-01 Składanie i rozpatrzenie wniosku**
1. Pracownik wypełnia formularz **i wskazuje zastępcę** (FR-04, BR-02).
2. System weryfikuje saldo dostępne; przy braku dni wniosek nie jest zapisany (FR-05).
3. System zapisuje wniosek (status „Oczekujący”) i wysyła e-mail do przełożonego (FR-06).
4. Przełożony **weryfikuje zastępstwo i kalendarz zespołu**, po czym zatwierdza lub odrzuca wniosek (FR-07, FR-08).
5. Po zatwierdzeniu system pomniejsza saldo (FR-09); w obu przypadkach wysyła powiadomienie do pracownika (FR-19).

**P-02 Anulowanie zatwierdzonego wniosku**
1. Pracownik wybiera zatwierdzony wniosek i „Anuluj”; system sprawdza, czy urlop się nie rozpoczął.
2. System ustawia status „Oczekujący na anulowanie” i powiadamia przełożonego.
3. **Przełożony podejmuje decyzję** (bramka „Zatwierdzić anulowanie?”): TAK → status „Anulowany”, zwrot dni do salda; NIE → wniosek pozostaje „Zatwierdzony”. (BR-04)
4. System powiadamia pracownika o decyzji (FR-19).

**P-03 Urlop na żądanie**
1. Pracownik wybiera „Urlop na żądanie” na dziś; system weryfikuje godzinę zgłoszenia (BR-05) i limit 4 dni (BR-03).
2. System zapisuje zgłoszenie (status „Oczekujący”) i wysyła pilne powiadomienie do przełożonego.
3. **Przełożony potwierdza ex post** → status „Zatwierdzony” i pomniejszenie salda (nie ma automatycznego zatwierdzenia).

**P-04 Anulowanie wniosku nierozpatrzonego**
1. Pracownik wybiera wniosek „Oczekujący” i „Anuluj”.
2. System ustawia status „Anulowany” i zwalnia zarezerwowane dni (BR-06); przełożony zostaje poinformowany.

## Co zmienić w plikach `.bpmn` (modele wymagają korekty)

| Plik | Obecnie | Ma być |
|---|---|---|
| `to-be-skladanie-wniosku.bpmn` | brak kroku zastępcy; brak weryfikacji zastępstwa i powiadomienia pracownika | dodać zadanie „Wskazanie osoby zastępującej” (tor Pracownik, po formularzu), zadanie „Weryfikacja zastępstwa i kalendarza” (tor Przełożony, przed decyzją), zadanie „Wysyłka powiadomienia e-mail do pracownika” (tor System, po decyzji) |
| `to-be-urlop-na-zadanie.bpmn` | „Automatyczne zatwierdzenie wniosku i pomniejszenie salda” | zastąpić: „Zapisanie zgłoszenia (Oczekujący)” → tor Przełożony „Potwierdzenie urlopu ex post” → tor System „Zmiana statusu na Zatwierdzony i pomniejszenie salda” |
| `to-be-anulowanie-wniosku.bpmn` | przełożony tylko „odbiera informację”, anulowanie następuje automatycznie | dodać zadanie „Zapisanie prośby (Oczekujący na anulowanie)”, w torze Przełożony zadanie „Decyzja o anulowaniu” i bramkę „Zatwierdzić anulowanie?”; zwrot dni tylko na gałęzi TAK |
| (nowy) `to-be-anulowanie-nierozpatrzonego.bpmn` | brak | utworzyć wg opisu P-04 |
