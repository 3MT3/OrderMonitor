OrderMonitor – Case Study
1. Cel projektu
Celem projektu było stworzenie automatyzacji, która ogranicza ręczne monitorowanie niezrealizowanych zamówień i pomaga pracownikom szybciej identyfikować pozycje wymagające interwencji.
2. Problem biznesowy
W codziennej pracy magazynu i logistyki niezrealizowane zamówienia wymagają regularnego sprawdzania. Przyczyny opóźnień są często zapisane w komentarzach, które mogą być niejednoznaczne, nieaktualne lub różnie formułowane przez pracowników.
Ręczna analiza dużej liczby zamówień utrudnia ustalenie, które sprawy są najpilniejsze.
3. Zastosowane rozwiązanie
Zbudowałem workflow w n8n, który automatycznie:
•	pobiera zamówienia z Google Sheets,
•	analizuje komentarze przy użyciu reguł JavaScript,
•	klasyfikuje przyczyny niezrealizowania zamówień,
•	ocenia wiek zamówienia i czas od ostatniej aktualizacji,
•	nadaje priorytety i tworzy ranking,
•	generuje raport wymagających uwagi zamówień,
•	zapobiega wysyłaniu identycznych raportów,
•	zapisuje wyniki i wysyła powiadomienia e-mail.
4. Przykładowe kategorie
•	Do ponownej weryfikacji
•	Oczekiwanie na dostawę
•	Brak towaru
•	Problem z dostawcą
•	Problem z klientem
•	Niejasny komentarz
•	Zrealizowane
5. Technologie
n8n, JavaScript, Google Sheets, Gmail, JSON.
6. Bezpieczeństwo i kontrola
Automatyzacja nie zmienia samodzielnie statusów zamówień. Wskazuje sugerowane działania, a niejasne przypadki przekazuje do ręcznej weryfikacji przez pracownika.
7. Rezultat
Powstał działający prototyp, który łączy klasyfikację komentarzy, ocenę pilności, ranking zamówień, raportowanie i powiadomienia.
Projekt został przetestowany na zestawie siedmiu przykładowych zamówień, w tym zamówieniach zrealizowanych, wymagających ponownej weryfikacji i z niejasnymi komentarzami.
8. Możliwości rozwoju
•	Integracja z systemem ERP lub systemem obsługi zamówień.
•	Rozbudowa klasyfikacji o model AI.
•	Panel monitorowania i statystyki przyczyn opóźnień.
•	Historia zmian i analiza powtarzających się problemów.
