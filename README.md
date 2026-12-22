OrderMonitor – Monitoring niezrealizowanych zamówień
Opis projektu
OrderMonitor to prototyp automatyzacji monitorowania niezrealizowanych zamówień, zbudowany w n8n.
Projekt rozwiązuje problem ręcznego sprawdzania zamówień, których realizacja jest opóźniona. Analizuje komentarze dotyczące zamówień, klasyfikuje przyczyny opóźnień, ocenia pilność i przygotowuje raport z pozycjami wymagającymi uwagi pracownika.
Problem biznesowy
W firmach handlowych i magazynowych niezrealizowane zamówienia często wymagają wielokrotnego ręcznego sprawdzania. Informacje o przyczynach opóźnień znajdują się w komentarzach, które mogą być niejednoznaczne lub nieaktualne.
OrderMonitor automatyzuje wstępną analizę takich zamówień i pomaga ustalić, które z nich wymagają ponownej weryfikacji.
Główne funkcje
•	Pobieranie danych zamówień z Google Sheets.
•	Regułowa klasyfikacja komentarzy z wykorzystaniem JavaScript.
•	Rozpoznawanie zamówień zrealizowanych.
•	Wykrywanie zamówień wymagających ponownej weryfikacji.
•	Ocena wieku zamówienia i czasu od ostatniej aktualizacji.
•	Nadawanie priorytetów: krytyczny, wysoki, średni i niski.
•	Tworzenie rankingu pilności.
•	Generowanie raportów z zamówieniami wymagającymi uwagi.
•	Wykrywanie wcześniej zapisanych raportów.
•	Zapisywanie raportów w Google Sheets.
•	Wysyłanie powiadomień e-mail przez Gmail.
Technologie
•	n8n
•	JavaScript
•	Google Sheets
•	Gmail
•	JSON
Logika działania
1.	System pobiera listę zamówień.
2.	Analizuje komentarze i przypisuje kategorię.
3.	Sprawdza status oraz wiek zamówienia.
4.	Wyznacza priorytet i tworzy ranking.
5.	Przygotowuje raport dotyczący aktywnych zamówień.
6.	Sprawdza, czy taki raport został już zapisany.
7.	Zapisuje nowy raport i wysyła powiadomienie e-mail.
Bezpieczeństwo procesu
System nie zmienia automatycznie statusów zamówień ani nie podejmuje decyzji o ich realizacji. Przedstawia pracownikowi wyniki analizy i sugerowane działania. Niejasne komentarze kieruje do ręcznej weryfikacji.
Harmonogram
Workflow jest skonfigurowany do codziennego uruchamiania o godzinie 08:00 (Europe/Warsaw).
Status projektu
Prototyp portfolio – zbudowany i przetestowany na danych demonstracyjnych.
Obecna wersja wykorzystuje regułową klasyfikację komentarzy w JavaScript. Integracja z modelem AI może zostać dodana w przyszłości.
Możliwe kierunki rozwoju
•	Integracja z rzeczywistym systemem zamówień lub ERP.
•	Rozszerzenie reguł klasyfikacji.
•	Dodanie modułu AI do analizy niejednoznacznych komentarzy.
•	Historia zmian statusów i przyczyn opóźnień.
•	Panel podsumowujący sytuację zamówień.
## Screenshots

### 1. Workflow overview
![Workflow overview](Screenshots/01-workflow-overview.png)

### 2. Classification logic
![Classification logic](Screenshots/02-classification-logic.png)

### 3. Priority analysis
![Priority analysis](Screenshots/03-priority-analysis.png)

### 4. Report generation
![Report generation](Screenshots/04-report-generation.png)

### 5. Email notification
![Email notification](Screenshots/05-email-notification.png)
