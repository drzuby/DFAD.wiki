# Opis Rozwiązania oraz Architektury

## Możliwości implementacyjne:

* Wykrywanie obrazu: wykrywanie twarzy, oczu, ust, kierunku patrzenia. Możliwość wykrywania koncentracji kierowcy (TODO: zbadać możliwości ML dla Android):
    * https://blog.mindorks.com/android-tensorflow-machine-learning-example-ff0e9b2654cc
    * https://docs.aws.amazon.com/aws-mobile/latest/developerguide/how-to-android-machine-learning.html - obliczenia dla ML są kosztowne; wykorzystanie architektury _thick-client_; obliczenia w chmurze
    * https://software.intel.com/en-us/blogs/2013/10/28/implementing-face-detection-in-android - face detection
    * http://onlinepresent.org/proceedings/vol92_2015/15.pdf - concentration detection
    * można badać ile czasu oczy pozostają zamknięte (wykorzystanie openCV lub mobileVision; filtr Kalmana)
    * https://developers.google.com/vision/

* Wykrywanie dźwięku: wykrywanie rozmów, dźwięków. Skorelowanie np. trąbienia i pewnej akcji pojazdu za pomocą akcelerometru (np. nagły skręt). 
* Analizowanie przeciążeń,  określenie czy mamy do czynienia z sytuacją anomalną. Nagłe hamowanie lub przyśpieszanie, ostre wchodzenie w zakręt - istnieją możliwości rozpoznania tego. Zazwyczaj takie zachowanie kierowcy jest reakcją na pewne zdarzenie. Ponadto anomalne może być jazda i brak lub minimalne drgania - jazda jest monotonna i kierowca może zasnąć.
Wykorzystanie sensorów w Android:
    * https://developer.android.com/guide/topics/sensors/sensors_overview.html
    * https://code.tutsplus.com/tutorials/using-the-accelerometer-on-android--mobile-22125
* Analizowanie ruchu np. GSM. Stwierdzenie czy kierowca w czasie jazdy korzysta z telefonu.
    * TODO: znaleźć API 
* Informacje o ruchu i trasie (GPS) - istotne w celu stwierdzenia ruchu pojazdu (informacja z akcelerometru jest niewystarczająca - brak prędkości) 
    * https://developer.android.com/guide/topics/location/strategies.html
    * https://developer.here.com/documentation/map-feedback/topics/resource-type-road-properties.html - informacja o kategorii drogi którą pojazd się porusza. Pozwala to stwierdzić czy prędkość pojazdu skorelowana z prędkością odczytaną z GPS jest odpowiednia dla tego kategorii. Znaczące przekroczenie prędkości może oznaczać sytuację nietypową. 

## Podgląd architektury
![](https://i.imgur.com/oT1MyrT.png)

## Etapy prac nad rozwiązaniem

Poniższe listowanie ma charakter ciągły - jest modyfikowane w zależności od aktualnych warunków i stanu prac. 

* I faza - wstęp: 
    * zapoznanie się z tematyką (sota, dostępne rozwiązania programowe),
    * analiza problemu 
    * nakreślenie celu, kierunku prac
    * **wytworzenie**: dokumentacja, wiki, repozytorium, wnioski z przeglądu literatury
* II faza - prototyp:
    * faza w której powstaje prototyp rozwiązania, 
    * zapoznanie się z możliwościami sprzętowymi dla dalszych prac nad projektem
    * **wytworzenie**: aplikacji dla Android, która wykrywa stan oczu (zamknięte/otwarte)

_Ostatnia aktualizacja schematu: 03.04.2018; 18:25_