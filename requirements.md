# Analiza wymagań – MiniLibrary
Wersja robocza 0.1 | 02.12.2026 | Product Owner

## Problem i użytkownicy
Mała biblioteka potrzebuje wspólnej ewidencji książek i wypożyczeń zamiast rozproszonych notatek. Czytelnik chce znać dostępność i termin zwrotu, a bibliotekarz kontrolować obieg książek. Persony są fikcyjnymi założeniami projektowymi, nie wynikami badań.

## Persony
**Kasia, 21 lat – czytelniczka:** studentka, korzysta z biblioteki kilka razy w miesiącu. Chce szybko znaleźć dostępną książkę i sprawdzić termin zwrotu. Frustruje ją konieczność pytania o dostępność.

**Maria, 45 lat – bibliotekarka:** prowadzi małą bibliotekę, korzysta z komputera do ewidencji. Chce łatwo aktualizować katalog i rejestrować zwroty bez podwójnych wypożyczeń. Potrzebuje czytelnych formularzy i listy zaległości.

## Historyjki użytkownika
M = Must, S = Should, C = Could, W = Won’t. Estymacje robocze do Planning Poker. Funkcjonalności: M 29 SP (60,4%), S 9 SP (18,8%), C 10 SP (20,8%). Zadania techniczne i niefunkcjonalne wymagają osobnego oszacowania nakładu; nie są uwzględnione w tych proporcjach.

### US01 – Zalogować się (M, 3 SP)
Jako użytkownik chcę zalogować się, aby uzyskać dostęp do systemu.

**Uzasadnienie:** Dostęp do funkcji wymaga identyfikacji.

**Kryteria:** Given: istnieje aktywne konto. When: podaję poprawne dane. Then: system loguje mnie zgodnie z rolą; błędne dane wywołują komunikat.

### US02 – Wylogować się (M, 1 SP)
Jako użytkownik chcę wylogować się, aby zabezpieczyć konto.

**Uzasadnienie:** Bezpieczne zakończenie sesji.

**Kryteria:** Given: jestem zalogowany. When: wybieram wylogowanie. Then: sesja kończy się, a chronione strony wymagają logowania.

### US03 – Przeglądać katalog (M, 3 SP)
Jako czytelnik chcę przeglądać katalog, aby znaleźć książkę.

**Uzasadnienie:** Katalog jest podstawą wyboru książki.

**Kryteria:** Given: jestem zalogowany i istnieją książki. When: otwieram katalog. Then: widzę tytuł, autora i aktualną dostępność.

### US04 – Dodawać książki (M, 2 SP)
Jako bibliotekarz chcę dodawać książki, aby uzupełniać księgozbiór.

**Uzasadnienie:** Konieczne do prowadzenia katalogu.

**Kryteria:** Given: jestem bibliotekarzem. When: zapisuję poprawny formularz. Then: książka pojawia się w katalogu; puste wymagane pola są odrzucane.

### US05 – Edytować książki (M, 2 SP)
Jako bibliotekarz chcę edytować książki, aby aktualizować dane.

**Uzasadnienie:** Konieczne do utrzymania poprawności katalogu.

**Kryteria:** Given: książka istnieje. When: zapisuję poprawne zmiany. Then: katalog pokazuje nowe dane.

### US06 – Usuwać książki (M, 2 SP)
Jako bibliotekarz chcę usuwać książki, aby porządkować katalog.

**Uzasadnienie:** Zapewnia pełny CRUD bez utraty historii.

**Kryteria:** Given: książka nie ma powiązanych wypożyczeń. When: potwierdzam usunięcie. Then: książka znika; przy powiązaniach system blokuje usunięcie i wyjaśnia powód.

### US07 – Zgłaszać wypożyczenie (M, 5 SP)
Jako czytelnik chcę zgłaszać wypożyczenie, aby otrzymać książkę.

**Uzasadnienie:** Główna funkcja czytelnika.

**Kryteria:** Given: książka jest dostępna i jestem zalogowany. When: składam zgłoszenie. Then: powstaje oczekujące zgłoszenie; duplikat własnego oczekującego zgłoszenia jest blokowany.

### US08 – Akceptować lub odrzucać zgłoszenia (M, 5 SP)
Jako bibliotekarz chcę akceptować lub odrzucać zgłoszenia, aby kontrolować wypożyczenia.

**Uzasadnienie:** Zapewnia kontrolę dostępności.

**Kryteria:** Given: istnieje oczekujące zgłoszenie. When: podejmuję decyzję. Then: odrzucenie zapisuje status; akceptacja dostępnej książki tworzy aktywne wypożyczenie na 14 dni; druga aktywna pozycja jest blokowana.

### US09 – Rejestrować zwroty (M, 3 SP)
Jako bibliotekarz chcę rejestrować zwroty, aby ponownie udostępniać książki.

**Uzasadnienie:** Zamyka cykl wypożyczenia.

**Kryteria:** Given: istnieje aktywne wypożyczenie. When: potwierdzam zwrot. Then: zapisuje się data zwrotu i książka jest dostępna.

### US10 – Widzieć własne wypożyczenia i terminy (M, 3 SP)
Jako czytelnik chcę widzieć własne wypożyczenia i terminy, aby kontrolować zobowiązania.

**Uzasadnienie:** Umożliwia kontrolę statusu i terminu.

**Kryteria:** Given: mam zgłoszenia lub wypożyczenia. When: otwieram swój panel. Then: widzę wyłącznie własne rekordy, statusy i terminy aktywnych wypożyczeń.

### US11 – Wyszukiwać po tytule i autorze (S, 3 SP)
Jako czytelnik chcę wyszukiwać po tytule i autorze, aby szybciej znaleźć książkę.

**Uzasadnienie:** Ułatwia korzystanie z katalogu.

**Kryteria:** Given: katalog zawiera książki. When: wpisuję fragment tytułu lub autora. Then: widzę pasujące wyniki lub komunikat o ich braku.

### US12 – Filtrować według kategorii (S, 3 SP)
Jako czytelnik chcę filtrować według kategorii, aby zawężać wyniki.

**Uzasadnienie:** Ułatwia przeglądanie.

**Kryteria:** Given: istnieją książki różnych kategorii. When: wybieram kategorię. Then: widzę tylko pasujące książki.

### US13 – Widzieć zaległe wypożyczenia (S, 3 SP)
Jako bibliotekarz chcę widzieć zaległe wypożyczenia, aby kontrolować zwroty.

**Uzasadnienie:** Usprawnia obsługę biblioteki.

**Kryteria:** Given: istnieją aktywne wypożyczenia. When: otwieram listę zaległości. Then: widzę aktywne wypożyczenia z terminem wcześniejszym niż dzisiaj.

### US14 – Przedłużać wypożyczenie (C, 5 SP)
Jako czytelnik chcę przedłużać wypożyczenie, aby dokończyć książkę.

**Uzasadnienie:** Opcjonalna wygoda.

**Kryteria:** Do doprecyzowania przed realizacją.

### US15 – Widzieć statystyki (C, 3 SP)
Jako bibliotekarz chcę widzieć statystyki, aby analizować popularność książek.

**Uzasadnienie:** Opcjonalna analiza.

**Kryteria:** Do doprecyzowania przed realizacją.

### US16 – Anulować oczekujące zgłoszenie (C, 2 SP)
Jako czytelnik chcę anulować oczekujące zgłoszenie, aby zrezygnować z książki.

**Uzasadnienie:** Opcjonalna wygoda.

**Kryteria:** Do doprecyzowania przed realizacją.

### US17 – Otrzymywać sms (W, – SP)
Jako czytelnik chcę otrzymywać SMS, aby pamiętać o zwrotach.

**Uzasadnienie:** Wymaga zewnętrznej integracji.

**Kryteria:** Poza zakresem.

### US18 – Skanować kody kreskowe (W, – SP)
Jako bibliotekarz chcę skanować kody kreskowe, aby identyfikować książki.

**Uzasadnienie:** Wymaga dodatkowego sprzętu lub obsługi skanowania.

**Kryteria:** Poza zakresem.

### US19 – Płacić kary online (W, – SP)
Jako czytelnik chcę płacić kary online, aby rozliczać zaległości.

**Uzasadnienie:** Płatności zwiększają ryzyko i zakres.

**Kryteria:** Poza zakresem.

## Wymagania niefunkcjonalne
| ID | Priorytet | Kryterium weryfikacji | Uzasadnienie |
|---|---|---|---|
| NF01 | S | Katalog 1000 rekordów: czas odpowiedzi poniżej 2 s w 10 kolejnych lokalnych pomiarach. | Sprawne przeglądanie. |
| NF02 | M | Wszystkie hasła zapisane jako skróty Django; brak jawnych haseł i sekretów w repozytorium. | W10. |
| NF03 | M | Raport coverage wykazuje co najmniej 60% pokrycia logiki biznesowej. | Wymóg jakości. |
| NF04 | M | Wszystkie chronione operacje bibliotekarza odrzucają żądania czytelnika; testy autoryzacji przechodzą. | W4 i bezpieczeństwo. |
| NF05 | S | Cztery główne widoki przy szerokości 360 px nie wymagają przewijania poziomego. | Użyteczność. |
| NF06 | M | Dane testowe pozostają niezmienione po zatrzymaniu i ponownym uruchomieniu kontenerów. | W2. |
| NF07 | M | Aplikacja uruchamia się na czystym środowisku z Dockerem poleceniem docker compose up --build po konfiguracji opisanej w README. | W9. |
| NF08 | M | Każdy PR uruchamia CI z testami i linterem; minimum jedna akceptacja innej osoby. | W8 i Definition of Done. |

## Reguły biznesowe do zatwierdzenia
Jedna pozycja katalogu to jeden egzemplarz. Statusy: oczekujące, aktywne, odrzucone, zwrócone (anulowane tylko po wdrożeniu US16). Termin zwrotu = data akceptacji + 14 dni. Dostępność wynika z braku aktywnego wypożyczenia. Konta testowe tworzone zgodnie z README. Operacje administracyjne chronione po stronie serwera. Dane historyczne nie są usuwane wraz z książką.

## Diagram przypadków użycia
Do uzupełnienia przez osobę 4 w Sprincie 1. Powinien obejmować US01–US10, z aktorami Czytelnik i Bibliotekarz.

## Rejestr zmian priorytetów
| Data | Sprint | ID | Poprzedni priorytet | Nowy priorytet | Powód |
|---|---|---|---|---|---|
| — | — | — | — | — | Brak odnotowanych zmian; wersja początkowa. |
