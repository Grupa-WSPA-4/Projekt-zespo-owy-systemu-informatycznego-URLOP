# Lista kandydatów „Make or Buy”

**Wersja:** 0.2 (07.12.2026)

## Tabela kandydatów

| Funkcja / wymaganie | Gotowe rozwiązanie (kandydat) | Wstępnie | Uzasadnienie / pytanie |
|---|---|---|---|
| **FR-01: Logowanie i uwierzytelnianie** (NFR-02) | SSO uczelni (WSPA) / OAuth2 **albo** logowanie lokalne z bcrypt | **do decyzji** | SSO ogranicza przechowywanie haseł, ale wymaga dostępu do uczelnianego IdP. Przy logowaniu lokalnym obowiązuje NFR-02 (bcrypt + HTTPS). **Pytanie:** czy uczelnia udostępni SSO? Decyzja → ADR-002. |
| **FR-06, FR-19: Powiadomienia e-mail** | Serwer SMTP uczelni / usługa zewnętrzna (np. SendGrid) | **buy** | Brak uzasadnienia dla własnego serwera poczty. **Pytanie:** czy uczelnia udostępni dane SMTP? |
| **BR-07: Dni ustawowo wolne od pracy** (FR-03, FR-05) | Zewnętrzne API (np. Nager.Date) lub własna tabela świąt | **do decyzji** | API zmniejsza ryzyko błędów, ale uzależnia system od usługi zewnętrznej; tabela świąt jest prosta do utrzymania. |
| **FR-10: Widok kalendarza (UI)** | Biblioteka front-end (np. FullCalendar) | **do decyzji** | Przyspieszy budowę UI; wymaga sprawdzenia integracji z modelem danych. |
| **FR-15: Raporty (eksport)** | Biblioteka do CSV/PDF (np. ReportLab, WeasyPrint) | **buy** | Format eksportu do ustalenia (Q-06). Generowanie plików od zera jest nieefektywne. |
| **NFR-04: Przechowywanie danych i kopie zapasowe** | Relacyjna baza danych (PostgreSQL lub SQLite) | **buy** | Używamy sprawdzonego silnika DBMS. |
| **FR-03, FR-04, FR-05, FR-07, FR-08, FR-09, FR-12, FR-18: obsługa wniosków** | — | **make** | Rdzeń domeny: reguły BR-01…BR-08 wymagają autorskiej implementacji. |
| **BR-01: Obliczanie salda i salda dostępnego** | — | **make** | Reguły zależne od organizacji, które musimy zaimplementować i przetestować. |

## Podsumowanie

Komponenty infrastrukturalne (baza danych, e-mail, eksport plików) oprzemy na gotowych rozwiązaniach (**buy**), a rdzeń biznesowy — obsługę wniosków, reguły limitów i walidacje — napiszemy samodzielnie (**make**). Logowanie, kalendarz i dni wolne czekają na decyzję. Decyzje zapiszemy w rejestrze ADR.
