# Motywacja

Pomimo dużego postępu technologicznego na polskich drogach nadal co roku giną tysiące osób<sup>[[1]](#ref1)</sup>. Istnieje zatem potrzeba zwiększenia bezpieczeństwa kierujących pojazdami oraz ich pasażerów czy przechodniów. Istnieją już systemy badania stanu kierowcy oraz pojazdu, jednakże są one zintegrowane z pojazdem oraz ich montaż wiąże się z dodatkowymi kosztami. Normą w dzisiejszych czasach jest posiadanie urządzenia mobilnego (np. smartfony).
Czujniki zamontowane w tych urządzeniach mogą służyć do profilowania sposobu zmiany ich położenia. Daje to możliwość rozpoznawania negatywnych wzorców poruszania się związanych z nieprawidłowym sposobem kierowania samochodem. Jest zatem nisza rynkowa, która stanowi motywację tego projektu.


# Cel projektu

Celem projektu jest utworzenie aplikacji na urządzenia mobilne wykorzystujące system Android. 
Aplikacja ta powinna wykrywać oraz powiadamiać o anomaliach związanych ze stanem kierującego pojazdem lub stanem pojazdu.

# Założenia
* Aplikacja powinna działać bez ingerencji prowadzącego poza jej uruchomieniem
* Głównym źródłem danych jest typowe urządzenie mobilne:
    * Akcelerometr
    * GPS
    * Kamera
    * Ruch GSM (rozmowy, SMS)
    * Monitorowanie maili oraz komunikatorów
* Dozwolone jest użycie danych o natężeniu ruchu
* Wykrycie anomalii powinno być sygnalizowane, możliwości zawierają:
    * Wiadomość dźwiękowa
    * Poczta elektroniczna
    * Wyświetlenie ostrzeżenia
    * SMS
    * Zawiadomienie służb


# Anomalia

Jako anomalię definiujemy:
 * Anomalny stan pojazdu, objawiami mogą być:
    * Szarpnięcia
    * Wstrząsy
    * Brak płynności jazdy
 * Anomalny stan osoby kierującej pojazdem, sygnalizowany przez następujące czynniki:
    * Brak akcji
    * Zmęczenie
        * Zmiana pozy
        * Opadanie głowy
        * Wyraz twarzy
        * Stan oczu
    * Zasypianie




## Referencje

<small><a name="ref1">[1]</a> - http://statystyka.policja.pl/st/ruch-drogowy/76562,Wypadki-drogowe-raporty-roczne.html</small>
<br>