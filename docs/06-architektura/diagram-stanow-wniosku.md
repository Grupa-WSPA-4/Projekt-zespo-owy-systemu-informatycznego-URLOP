# Diagram stanów wniosku urlopowego

**Wersja:** 0.1 (07.12.2026)  
**Powiązane:** Karta zmiany — Temat 11 (`03-wymagania.md`, `P-01-wniosek-urlopowy.md`)

```mermaid
stateDiagram-v2
    [*] --> OczekujeNaZastepce : złożenie wniosku > 3 dni robocze (BR-02, BR-10)
    [*] --> Oczekujacy : złożenie wniosku ≤ 3 dni lub na żądanie

    OczekujeNaZastepce --> Oczekujacy : zastępca potwierdza zastępstwo (FR-20)
    OczekujeNaZastepce --> OdrzuconyZastepstwo : zastępca odrzuca zastępstwo (FR-20)
    OczekujeNaZastepce --> Anulowany : pracownik wycofuje wniosek (FR-18, BR-06)

    Oczekujacy --> Zatwierdzony : przełożony zatwierdza (FR-08, FR-09)
    Oczekujacy --> Odrzucony : przełożony odrzuca (FR-08)
    Oczekujacy --> Anulowany : pracownik wycofuje wniosek (FR-18, BR-06)

    Zatwierdzony --> OczekujacyNaAnulowanie : prośba o anulowanie (FR-12, BR-04)
    OczekujacyNaAnulowanie --> Anulowany : przełożony zatwierdza anulowanie (BR-04)
    OczekujacyNaAnulowanie --> Zatwierdzony : przełożony odrzuca anulowanie

    OdrzuconyZastepstwo --> [*]
    Odrzucony --> [*]
    Anulowany --> [*]
```

## Opis stanów

| Stan | Znaczenie |
|---|---|
| `Oczekuje na zastępcę` | Wniosek dłuższy niż 3 dni robocze został zapisany, ale oczekuje na potwierdzenie przez wskazanego zastępcę przed przekazaniem do przełożonego (BR-10). |
| `Oczekujący` | Wniosek oczekuje na decyzję przełożonego (wniosek ≤ 3 dni, urlop na żądanie lub wniosek > 3 dni po potwierdzeniu zastępstwa). |
| `Odrzucony (zastępstwo)` | Wskazany zastępca odrzucił prośbę o zastępstwo; wniosek nie trafił do przełożonego (dalsze postępowanie wg Q-07). |
| `Zatwierdzony` | Wniosek został zatwierdzony przez przełożonego, a saldo pracownika pomniejszone (FR-09). |
| `Odrzucony` | Wniosek został odrzucony przez przełożonego; zarezerwowane dni wróciły do salda dostępnego. |
| `Oczekujący na anulowanie` | Pracownik poprosił o anulowanie zatwierdzonego wniosku; wymagana akceptacja przełożonego (BR-04). |
| `Anulowany` | Wniosek został wycofany przez pracownika przed decyzją albo anulowany po akceptacji przełożonego. |
