# Diagram kontekstu

System URLOPY pokazany jako jedna całość, z rolami użytkowników i elementami zewnętrznymi, z którymi wymienia informacje.

```mermaid
flowchart LR
    P([Pracownik])
    Z([Zastępca / Pracownik])
    K([Przełożony / Kierownik])
    A([Administrator])
    S[System URLOPY]
    E[Zewnętrzny serwer e-mail]
    B[Baza danych / Pamięć systemu]

    P -->|składa wniosek, sprawdza saldo i kalendarz| S
    Z -->|potwierdza lub odrzuca zastępstwo wniosku > 3 dni| S
    K -->|akceptuje lub odrzuca wniosek, przegląda kalendarz| S
    A -->|zarządza kontami i limitami urlopowymi| S
    S -->|wysyła powiadomienia e-mail o wnioskach i zastępstwach| E
    S -->|zapisuje i odczytuje dane wniosków, zastępstw oraz kont| B
```

## Opis

| Element | Rola w diagramie |
|---|---|
| Pracownik | Składa wnioski urlopowe (w tym wskazuje zastępcę dla wniosków > 3 dni), sprawdza dostępne saldo oraz przegląda kalendarz nieobecności. |
| Zastępca / Pracownik | Weryfikuje i potwierdza albo odrzuca propozycję przejęcia zastępstwa dla wniosków dłuższych niż 3 dni robocze przed przekazaniem ich do przełożonego. |
| Przełożony / Kierownik | Przegląda wnioski podwładnych (wraz z informacją o potwierdzonym zastępstwie), podejmuje decyzje (akceptacja/odmowa) oraz sprawdza kalendarz zespołu. |
| Administrator | Tworzy konta użytkowników, przydziela role (Pracownik, Zastępca, Kierownik, Admin) oraz zarządza limitami urlopowymi. |
| Zewnętrzny serwer e-mail | Wysyła automatyczne wiadomości e-mail o wnioskach, prośbach o zastępstwo oraz zmianie statusu wniosków. |
| Baza danych / Pamięć systemu | Miejsce bezpiecznego przechowywania danych użytkowników, wniosków, zastępstw, historii oraz limitów. |

## Zgodność z zakresem

Diagram jest w pełni zgodny z przyjętymi granicami projektu:
- Uwzględnia (IN): Rejestrację i role (Pracownik, Zastępca, Kierownik, Admin), składanie wniosków, sprawdzanie limitów i kolizji urlopów, potwierdzanie zastępstwa, akceptację/odrzucenie, historię, kalendarz oraz zarządzanie kontami i limitami.
- Nie zawiera (OUT): Integracji z ZUS/PIP, naliczania list płac, grafikach zmianowych oraz obsługi L4/delegacji.
