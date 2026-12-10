# Reguły biznesowe modułu wypożyczeń (MiniLibrary)

## 1. Akceptowanie i odrzucanie zgłoszeń (US08)
* **Uprawnienia:** Operacje akceptacji i odrzucenia może wykonać wyłącznie zalogowany użytkownik z rolą `librarian` (bibliotekarz). Próba wywołania przez czytelnika skutkuje błędem braku uprawnień (`PermissionDenied` / HTTP 403).
* **Warunek stanu początkowego:** Akceptować lub odrzucić można wyłącznie zgłoszenie wypożyczenia znajdujące się w statusie `PENDING` (oczekujące).
* **Akceptacja zgłoszenia:**
  * System sprawdza, czy dla danego fizycznego egzemplarza (`book_id`) nie istnieje już inne wypożyczenie w statusie `ACTIVE`.
  * Jeśli książka jest wolna: status zmienia się na `ACTIVE`, pole `loan_date` (`DateTimeField`) przyjmuje bieżącą datę i czas, a pole `due_date` (`DateField`) zostaje ustawione na `loan_date.date() + timedelta(days=14)`.
  * Jeśli książka została w międzyczasie wypożyczona innej osobie: system blokuje akceptację i wyświetla komunikat o niedostępności egzemplarza.
* **Odrzucenie zgłoszenia:**
  * Status zgłoszenia wypożyczenia zmienia się na `REJECTED`. Pola `loan_date`, `due_date` oraz `return_date` pozostają puste (`None`). Stan `REJECTED` jest stanem końcowym.

## 2. Rejestrowanie zwrotów książek (US09)
* **Uprawnienia:** Zwrot może zarejestrować wyłącznie zalogowany użytkownik z rolą `librarian`.
* **Warunek stanu początkowego:** Zwrócić można wyłącznie wypożyczenie w statusie `ACTIVE`. Próba zwrotu zgłoszenia w statusie `PENDING`, `REJECTED` lub już `RETURNED` jest blokowana.
* **Skutek rejestracji zwrotu:**
  * Status zmienia się na `RETURNED` (stan końcowy).
  * Pole `return_date` (`DateTimeField`) zostaje uzupełnione bieżącą datą i godziną.
  * Egzemplarz książki automatycznie odzyskuje status dostępnego w katalogu i może zostać ponownie wypożyczony.

## 3. Ustalanie terminów zwrotu i wykrywanie przeterminowań
* **Standardowy okres wypożyczenia:** Wynosi dokładnie **14 dni kalendarzowych** od daty akceptacji zgłoszenia (`due_date = loan_date.date() + timedelta(days=14)`).
* **Definicja wypożyczenia przeterminowanego (zaległego):**
  * Wypożyczenie uznaje się za przeterminowane wtedy i tylko wtedy, gdy spełnione są oba warunki:
    1. `status == 'ACTIVE'`
    2. `due_date < date.today()` (bieżąca data jest późniejsza niż planowany termin zwrotu; w dniu `due_date` książka nie jest jeszcze uznawana za zaległą).
* **Brak naliczania kar finansowych:** Zgodnie z zakresem MVP system jedynie oznacza i wyświetla wszystkie zaległe pozycje na liście bibliotekarza oraz wyłącznie własne zaległe pozycje w panelu czytelnika, bez naliczania opłat.

## 4. Blokowanie jednoczesnego wypożyczenia tej samej książki
* **Zasada jednego egzemplarza:** Każdy rekord w tabeli `Book` odpowiada jednemu fizycznemu egzemplarzowi. W jednym momencie dla danego `book_id` może istnieć maksymalnie jedno wypożyczenie w statusie `ACTIVE`.
* **Mechanizm ochrony przed wyścigiem (Concurrency Control):**
  * Operacja akceptacji wypożyczenia w warstwie `services` musi być objęta transakcją atomową (`@transaction.atomic`).
  * Wewnątrz transakcji rekord książki jest blokowany na poziomie bazy danych za pomocą `Book.objects.select_for_update().get(id=book_id)` przed sprawdzeniem istnienia aktywnego wypożyczenia (`Loan.objects.filter(book=book, status='ACTIVE').exists()`).
  * Gwarantuje to, że przy dwóch równoczesnych kliknięciach „Akceptuj” przez dwóch bibliotekarzy tylko pierwsza operacja zakończy się sukcesem, a druga otrzyma błąd walidacji.
* **Zgłoszenia oczekujące:** Wielu czytelników może złożyć zgłoszenie wypożyczenia (`PENDING`) na tę samą dostępną książkę, jednak akceptacja jednego z nich blokuje możliwość akceptacji pozostałych do czasu zwrotu książki (lub wymaga ich odrzucenia przez bibliotekarza).

## 5. Lista przeterminowanych wypożyczeń (US13)
* **Uprawnienia:** Dostęp do pełnej listy wszystkich zaległych wypożyczeń ma wyłącznie zalogowany użytkownik z rolą `librarian`.
* **Kryterium kwalifikacji:** Na liście wyświetlane są wyłącznie rekordy `Loan` spełniające warunek: `status == 'ACTIVE'` oraz `due_date < date.today()`.
* **Sortowanie i prezentacja:**
  * Domyślne sortowanie od najstarszego terminu zwrotu (`due_date` rosnąco), aby bibliotekarz w pierwszej kolejności widział najdłużej przetrzymane egzemplarze.
  * System wylicza liczbę dni opóźnienia jako `(date.today() - due_date).days`.

## 6. Przedłużanie wypożyczeń (US14)
* **Uprawnienia:** Przedłużenie wypożyczenia może zainicjować zalogowany czytelnik (`reader`) wyłącznie dla własnego aktywnego wypożyczenia (`loan.user == current_user`).
* **Warunki umożliwiające przedłużenie (wszystkie muszą być spełnione łącznie):**
  1. Wypożyczenie ma status `ACTIVE`.
  2. Wypożyczenie **nie jest przeterminowane** (`due_date >= date.today()`). Książek już zaległych nie można przedłużyć samodzielnie w systemie (wymagają kontaktu z bibliotekarzem).
  3. Wypożyczenie **nie było jeszcze wcześniej przedłużane** (limit: maksymalnie 1 przedłużenie na jedno wypożyczenie, kontrolowane wyłącznie polem logicznym `extended == False`).
  4. Na dany egzemplarz książki (`book_id`) **nie ma innych oczekujących zgłoszeń** (`Loan.objects.filter(book=loan.book, status='PENDING').exists() == False`). Jeśli w kolejce istnieje jakiekolwiek zgłoszenie `PENDING`, przedłużenie jest blokowane.
* **Skutek przedłużenia:**
  * Termin zwrotu (`due_date`) zostaje przesunięty o kolejne **14 dni** (`due_date = due_date + timedelta(days=14)`), a flaga `extended` przyjmuje wartość `True`.
  * Status pozostaje `ACTIVE`.
  