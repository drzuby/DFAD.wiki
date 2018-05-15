# Opis Rozwiązania oraz Architektury

## Możliwości implementacyjne:

* Wykrywanie obrazu: wykrywanie twarzy, oczu, ust, kierunku patrzenia. Możliwość wykrywania koncentracji kierowcy (TODO: zbadać możliwości ML dla Android):
    * https://blog.mindorks.com/android-tensorflow-machine-learning-example-ff0e9b2654cc
    * https://docs.aws.amazon.com/aws-mobile/latest/developerguide/how-to-android-machine-learning.html - obliczenia dla ML są kosztowne; wykorzystanie architektury _thin-client_; obliczenia w chmurze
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

### Warstwy systemu
![](https://i.imgur.com/oT1MyrT.png)

### Opis

W środowisku przewidziano miejsce na użytkownika oraz system. Użytkownik jest jednocześnie źródłem danych dla systemu oraz odbiorcą przetworzonych informacji. System składa się z trzech warstw: 
* zasobów - obejmuje zbiór sensorów, modeli danych oraz pamięci dyskowej udostępniony przez system operacyjny aplikacji do monitorowania anomalii. W skład tego zbioru, oprócz przestrzeni dyskowej, wchodzą m.in. żyroskop, akcelerometr, dane z GPS, ruch GSM, kamera frontowa.
* przetwarzającej - zakres funkcjonalności tej warstwy obejmuje wykorzystanie danych zbieranych w warstwie zasobów, w celu wykonania określonych obliczeń. Dane dostarczane jako _input_ mają charakter _real-time_, co stanowi znaczące wyzwanie. W związku z tym nie wyklucza się oddelegowanie części zadań tej warstwy (które nie muszą być przetworzone natychmiast) zewnętrznemu serwerowi zdolnego wykonywać złożone operacje. Mogłoby to być uzasadnione gdyby wykorzystanie energii na obliczenia przewyższało wykorzystanie jej na komunikację. Obliczenia wykonywane na danych przetwarzane byłyby częściowo równolegle przez moduły odpowiedzialne za sztuczną inteligencję (np. uczenie maszynowe; detekcja oczu), wykrywanie anomalii (np. nietypowe odczyty z akcelerometru) czy moduły matematyczne (parsowanie wchodzących danych). 
* rezultatów - odpowiada za udostępnienie warunków środowiskowych (np. ustawień aplikacji) oraz wytworzonych rezultatów, w określonej formie, klientowi. Takie wyniki mogą być zarówno eksportowane do sieci (w celu późniejszej analizy przez klienta bądź administratora), na ekran smartphone'a do wglądu graficznego, jak również w postaci określonych sygnałów ostrzegawczych (w czasie rzeczywistym) w celu ostrzeżenia klienta o wykrytej sytuacji nietypowej. 


## Stos technologiczny

Projekt tworzony jest w IDE Android Studio 3. Implementacja oparta jest o język programowania Java w wersji 8, dodatkowo do budowy aplikacji wykorzystano następujący zbiór narzędzi, technologii i bibliotek:

* Android Camera API;
* Android Sensors;
* Gradle;
* Git; 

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

_Ostatnia aktualizacja schematu: 15.05.2018; 13:46_