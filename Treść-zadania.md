Stwórz prosty formularz HTML zbierający dane do do rezerwacji miejsca parkingowego (data startu, data zakończenia, numer miejsca parkingowego, numer telefonu, imię i nazwisko). Formularz powinien zawierać walidację, że data rozpoczęcia nie może być późniejsza niż data zakończenia. Odpowiednie pola powinny pozwolić tylko na wpisanie danych określonego typu (np. data). 

Po kliknięciu dane powinny być wysyłane na serwer, który sprawdza, czy w bazie istnieje już jakiś zapis dotyczący danego miejsca w danym terminie. Jeśli termin jest wolny, wpisuje go do bazy i wysyła potwierdzenie. Informacja o sukcesie lub jego braku powinna wyświetlić się klientowi. 

Sugerowane rozwiązania techniczne:

- frontend: jquery

- backend: Java lub C# 

- server: Tomcat

- baza danych: MySQL lub Postgress

Nie ma potrzeby dodawania żadnych mechanizmów uwierzytelniania. Wszystko jest publiczne.

Dodatkowo, nieobowiązkowe: wystawienie RESTful web service pozwalającego na pobranie listy rezerwacji dla danego miejsca parkingowego.