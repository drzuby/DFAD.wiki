# Opis Rozwiązania oraz Architektury

## Możliwości implementacyjne:

* Wykrywanie obrazu: można wykrywać twarz, oczy, usta, na co się ktoś patrzy. Na tej podstawie wykrywać koncentrację kierowcy (TODO: zbadać możliwości ML dla Android):
    * https://blog.mindorks.com/android-tensorflow-machine-learning-example-ff0e9b2654cc
    * https://docs.aws.amazon.com/aws-mobile/latest/developerguide/how-to-android-machine-learning.html
    * https://software.intel.com/en-us/blogs/2013/10/28/implementing-face-detection-in-android - face detection
    * http://onlinepresent.org/proceedings/vol92_2015/15.pdf - concentration detection
    * można badać ile czasu oczy pozostają zamknięte (może jakiś filtr Kalmana wykorzystać do wykrywania oczu - jak zamknięte to filtr nie wykrywa ich ;p) 
    * https://developers.google.com/vision/

* Wykrywanie dźwięku: można wykrywać to czy ktoś rozmawia, skorelować np. trąbienie i jakąś nagłą akcję wykrytą za pomocą akcelerometru. 
* Analizowanie przeciążeń i na tej podstawie określenie czy mamy do czynienia z sytuacją anomalną. Nagłe hamowanie lub przyśpieszanie, ostre wchodzenie w zakręt - można to wykryć. Zazwyczaj takie zachowanie kierowcy jest reakcją na pewne zdarzenie. Anomalne może być też to, że jedziemy i nie ma żadnych drgań - jazda jest monotonna i kierowca może zasnąć? 
Wykorzystanie sensorów w Android:
    * https://developer.android.com/guide/topics/sensors/sensors_overview.html
    * https://code.tutsplus.com/tutorials/using-the-accelerometer-on-android--mobile-22125
* Analizowanie ruchu np. GSM. Czy kierowca w czasie jazdy korzysta z telefonu.
    * TODO: znaleźć API 
* Informacje o ruchu i trasie (GPS) - dość istotne bo pozwala stwierdzić czy w ogóle się poruszamy (chociaż w sumie z akceleromentru też to wiemy w pewnym ograniczonym stopniu - nie daje nam np. naszej prędkości poruszania się) 
    * https://developer.android.com/guide/topics/location/strategies.html
    * https://developer.here.com/documentation/map-feedback/topics/resource-type-road-properties.html - informacja jakiej kategorii droga to jest, i wtedy wiemy czy nasza prędkośc z GPS jest odpowiednia. Jak jedziemy 120 na 50 to jest coś być może nie w porządku. 

## Podgląd architektury
![](https://i.imgur.com/oT1MyrT.png)

## Etapy prac nad rozwiązaniem

Poniższe listowanie ma charakter ciągły - jest modyfikowane w zależności od aktualnych warunków i stanu prac. 

* I faza - wstęp: 
    * zapoznanie się z tematyką (sota, dostepne rozwiązania programowe),
    * analiza problemu 
    * nakreślenie celu, kierunku prac
    * **wytworzenie**: dokumentacja, wiki, repozytorium, wnioski z przeglądu literatury
* II faza - prototyp:
    * faza w której powstaje prototyp rozwiązania, 
    * zapoznanie się z możliwościami sprzętowymi dla dalszych prac nad projektem
    * **wytworzenie**: aplikacji dla Android, która wykrywa stan oczu (zamknięte/otwarte)

_Ostatnia aktualizacja schematu: 03.04.2018; 18:25_