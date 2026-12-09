# Scenariusze testowe – US08, US09, US13 i US14

## US08: Akceptacja i odrzucanie zgłoszeń wypożyczenia

### TC-08-01: Poprawna akceptacja zgłoszenia przez bibliotekarza (Pozytywny)
* **Given:** Bibliotekarz jest zalogowany; w bazie istnieje książka bez aktywnych wypożyczeń oraz zgłoszenie czytelnika w statusie `PENDING`.
* **When:** Bibliotekarz wywołuje akcję akceptacji dla tego zgłoszenia.
* **Then:** Status wypożyczenia zmienia się na `ACTIVE`, `loan_date` jest ustawione na bieżącą datę i godzinę, `due_date` wynosi dokładnie `loan_date.date() + 14 dni`, a książka staje się niedostępna dla kolejnych wypożyczeń.

### TC-08-02: Poprawne odrzucenie zgłoszenia przez bibliotekarza (Pozytywny)
* **Given:** Bibliotekarz jest zalogowany; istnieje zgłoszenie w statusie `PENDING`.
* **When:** Bibliotekarz wywołuje akcję odrzucenia zgłoszenia.
* **Then:** Status zmienia się na `REJECTED`, wszystkie pola datowe (`loan_date`, `due_date`, `return_date`) pozostają `None`, a książka nadal jest dostępna w katalogu.

### TC-08-03: Próba akceptacji zgłoszenia na książkę już wypożyczoną (Negatywny – blokada podwójnego wypożyczenia)
* **Given:** Książka X ma już jedno wypożyczenie w statusie `ACTIVE` (u Czytelnika A), a w systemie widnieje drugie zgłoszenie `PENDING` na tę samą książkę (od Czytelnika B).
* **When:** Bibliotekarz próbuje zaakceptować zgłoszenie Czytelnika B.
* **Then:** System zgłasza błąd biznesowy (np. `ValidationError`), status zgłoszenia Czytelnika B pozostaje `PENDING`, a aktywne wypożyczenie Czytelnika A nie ulega zmianie.

### TC-08-04: Próba akceptacji lub odrzucenia przez czytelnika (Negatywny – brak uprawnień)
* **Given:** Zalogowany jest użytkownik z rolą `reader` (czytelnik); istnieje zgłoszenie `PENDING`.
* **When:** Czytelnik próbuje wywołać funkcję akceptacji lub odrzucenia zgłoszenia.
* **Then:** System odrzuca żądanie (błąd uprawnień / HTTP 403), a status zgłoszenia nie ulega zmianie.

### TC-08-05: Próba ponownej zmiany statusu zgłoszenia już rozpatrzonego (Negatywny – nieprawidłowy stan)
* **Given:** Wypożyczenie ma już status `ACTIVE` lub `REJECTED`.
* **When:** Bibliotekarz próbuje ponownie je zaakceptować lub odrzucić.
* **Then:** System blokuje operację i zwraca komunikat o nieprawidłowym statusie zgłoszenia.

### TC-08-06: Równoczesna próba akceptacji dwóch zgłoszeń na tę samą książkę (Brzegowy – wyścig / concurrency)
* **Given:** Książka X jest dostępna; w systemie istnieją dwa niezależne zgłoszenia `PENDING` na książkę X (od Czytelnika A i Czytelnika B).
* **When:** Dwóch bibliotekarzy jednocześnie wywołuje akcję akceptacji dla obu zgłoszeń (z użyciem blokady `select_for_update()`).
* **Then:** Jedna operacja kończy się sukcesem (`status = ACTIVE`), druga zostaje odrzucona błędem walidacji (`status` pozostaje `PENDING`), a w bazie istnieje dokładnie jedno wypożyczenie `ACTIVE` dla książki X.

---

## US09: Rejestrowanie zwrotów książek

### TC-09-01: Poprawna rejestracja zwrotu aktywnego wypożyczenia (Pozytywny)
* **Given:** Bibliotekarz jest zalogowany; istnieje wypożyczenie w statusie `ACTIVE` dla książki X.
* **When:** Bibliotekarz rejestruje zwrot tego wypożyczenia.
* **Then:** Status zmienia się na `RETURNED`, pole `return_date` zostaje wypełnione bieżącą datą i godziną, a książka X znów widnieje jako dostępna do wypożyczenia.

### TC-09-02: Rejestracja zwrotu wypożyczenia przeterminowanego (Pozytywny / Brzegowy)
* **Given:** Istnieje wypożyczenie w statusie `ACTIVE` z datą `due_date` sprzed 5 dni.
* **When:** Bibliotekarz rejestruje zwrot książki.
* **Then:** System poprawnie zapisuje zwrot (`status = RETURNED`, `return_date = now`), wypożyczenie znika z listy aktywnych i zaległych, a książka staje się dostępna.

### TC-09-03: Próba zwrotu książki, która nie jest aktywnie wypożyczona (Negatywny)
* **Given:** Zgłoszenie ma status `PENDING`, `REJECTED` lub `RETURNED`.
* **When:** Bibliotekarz próbuje zarejestrować zwrot dla tego rekordu.
* **Then:** System odrzuca operację i zgłasza błąd nieprawidłowego statusu wypożyczenia.

### TC-09-04: Próba rejestracji zwrotu przez czytelnika (Negatywny – brak uprawnień)
* **Given:** Zalogowany jest użytkownik z rolą `reader`; posiada aktywne wypożyczenie (`ACTIVE`).
* **When:** Czytelnik próbuje samodzielnie oznaczyć książkę jako zwróconą.
* **Then:** System blokuje operację (brak uprawnień), a wypożyczenie pozostaje w statusie `ACTIVE`.

---

## US13: Lista przeterminowanych wypożyczeń

### TC-13-01: Poprawne wyświetlanie wyłącznie zaległych wypożyczeń i obsługa granicy terminu (Pozytywny / Brzegowy)
* **Given:** Bibliotekarz jest zalogowany; w bazie istnieją:
  * Wypożyczenie A: `status = ACTIVE`, `due_date` = 3 dni temu (zaległe),
  * Wypożyczenie B: `status = ACTIVE`, `due_date` = dzisiaj (`due_date == today` – granica, jeszcze niezaległe),
  * Wypożyczenie C: `status = ACTIVE`, `due_date` = za 5 dni (niezaległe),
  * Wypożyczenie D: `status = RETURNED`, `due_date` = 10 dni temu (zwrócone).
* **When:** Bibliotekarz otwiera listę przeterminowanych wypożyczeń.
* **Then:** System zwraca wyłącznie Wypożyczenie A z informacją o 3 dniach opóźnienia (Wypożyczenie B z terminem na dzisiaj nie znajduje się na liście).

### TC-13-02: Brak dostępu do listy zaległych dla czytelnika (Negatywny – brak uprawnień)
* **Given:** Zalogowany jest użytkownik z rolą `reader`.
* **When:** Próbuje wywołać widok lub funkcję pobierającą pełną listę zaległych wypożyczeń.
* **Then:** System blokuje dostęp (błąd uprawnień / HTTP 403).

### TC-13-03: Poprawne sortowanie listy zaległych wypożyczeń (Pozytywny)
* **Given:** Bibliotekarz jest zalogowany; w bazie istnieją trzy zaległe wypożyczenia (`status = ACTIVE`):
  * Wypożyczenie X z `due_date` = 2 dni temu,
  * Wypożyczenie Y z `due_date` = 10 dni temu,
  * Wypożyczenie Z z `due_date` = 5 dni temu.
* **When:** Bibliotekarz pobiera listę przeterminowanych wypożyczeń.
* **Then:** Rekordy są posortowane rosnąco według `due_date` (od najstarszego terminu zwrotu), czyli w kolejności: Y (10 dni opóźnienia), Z (5 dni opóźnienia), X (2 dni opóźnienia).

---

## US14: Przedłużanie wypożyczeń

### TC-14-01: Poprawne przedłużenie aktywnego wypożyczenia przez czytelnika (Pozytywny)
* **Given:** Czytelnik ma aktywne wypożyczenie (`status = ACTIVE`), termin `due_date` przypada za 2 dni, książka nie była jeszcze przedłużana (`extended = False`), a na ten egzemplarz nie ma żadnych zgłoszeń `PENDING`.
* **When:** Czytelnik wywołuje akcję przedłużenia wypożyczenia.
* **Then:** Pole `due_date` zostaje wydłużone dokładnie o 14 dni, flaga `extended` zmienia się na `True`, a status pozostaje `ACTIVE`.

### TC-14-02: Próba przedłużenia wypożyczenia przeterminowanego (Negatywny – warunek terminu)
* **Given:** Czytelnik ma wypożyczenie ze statusem `ACTIVE`, ale jego `due_date` minął wczoraj (`due_date < today`).
* **When:** Czytelnik próbuje przedłużyć wypożyczenie.
* **Then:** System blokuje operację i wyświetla komunikat, że nie można przedłużyć przeterminowanego wypożyczenia.

### TC-14-03: Próba ponownego (drugiego) przedłużenia tego samego wypożyczenia (Negatywny – limit 1 przedłużenia)
* **Given:** Czytelnik ma aktywne, nieprzeterminowane wypożyczenie, które było już raz przedłużone (`extended = True`).
* **When:** Czytelnik próbuje przedłużyć je drugi raz.
* **Then:** System odrzuca żądanie i informuje o wykorzystanym limicie przedłużeń.

### TC-14-04: Próba przedłużenia książki, na którą istnieje oczekujące zgłoszenie w kolejce (Negatywny – kolejka)
* **Given:** Czytelnik A ma aktywne, nieprzeterminowane wypożyczenie książki X (`extended = False`), a w systemie istnieje zgłoszenie w statusie `PENDING` na książkę X (od innego czytelnika lub tego samego użytkownika).
* **When:** Czytelnik A próbuje przedłużyć wypożyczenie.
* **Then:** System blokuje przedłużenie z powodu istnienia oczekującego zgłoszenia `PENDING` na ten egzemplarz.

### TC-14-05: Próba przedłużenia wypożyczenia należącego do innego użytkownika (Negatywny – uprawnienia)
* **Given:** Zalogowany jest Czytelnik B; aktywne wypożyczenie należy do Czytelnika A.
* **When:** Czytelnik B próbuje wywołać przedłużenie dla identyfikatora wypożyczenia Czytelnika A.
* **Then:** System odrzuca operację (`PermissionDenied` / HTTP 403), a `due_date` nie ulega zmianie.

### TC-14-06: Próba przedłużenia wypożyczenia nieaktywnego (Negatywny – nieprawidłowy stan)
* **Given:** Zalogowany jest czytelnik posiadający rekord wypożyczenia w statusie `PENDING`, `REJECTED` lub `RETURNED` (sprawdzane osobno dla każdego z tych trzech statusów).
* **When:** Czytelnik próbuje wywołać przedłużenie dla tego rekordu.
* **Then:** System blokuje operację i zgłasza błąd walidacji (przedłużyć można wyłącznie wypożyczenie w statusie `ACTIVE`).

### TC-14-07: Próba przedłużenia wypożyczenia przez bibliotekarza (Negatywny – uprawnienia roli)
* **Given:** Zalogowany jest użytkownik z rolą `librarian`; istnieje aktywne, nieprzeterminowane wypożyczenie (`extended = False`, brak kolejki `PENDING`).
* **When:** Bibliotekarz próbuje wywołać funkcję przedłużenia wypożyczenia czytelnika.
* **Then:** System odrzuca żądanie (`PermissionDenied` / HTTP 403), ponieważ samodzielne przedłużenie przysługuje wyłącznie czytelnikowi.