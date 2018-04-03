# Przegląd literatury
Częścią zadania projektowego jest zrobienie przeglądu literatury pod względem istniejących już rozwiązań. 
W celu wykonania tego zadania, przejrzane zostały publikacje naukowe traktujące o tej tematyce. W niniejszej sekcji zostaną one wymienione oraz krótko opisane. 
Wykonany został również przegląd obecnie dostępnych źródeł danych o ruchu drogowym.

# Publikacje
- Effect model of urban traffic congestion on driver’s lane-changing behavior<sup>[[1]](#ref1)</sup>
    - Badany jest wpływ ruchu na akcję serca kierowcy oraz skłonności do ryzykownych manewrów (agresywna zmiana pasów)
    - Wyróżnione cechy kierowcy które mają wpływ na kierowanie:
        - wiek
        - płeć
        - doświadczenie w kierowania (w latach)
    - Na wejściu modelu jest:
        - akcja serca kierowcy w odniesieniu do zagęszczenie ruchu
        - stan kierowcy (kamera, GPS) w odniesieniu do zagęszczenie ruchu
- Pattern Analysis of Driver’s ‘‘Pressure-State-Response’’ in Traffic Congestion<sup>[[2]](#ref2)</sup>
    - Mierzony jest stan kierowcy na podstawie stanu jego oczu, brane pod uwagę są:
        - częstość mrugania
        - szybkość poruszania się oka
        - średni czas skupienia na obiekcie
        - inne
- Driver behavior profiling: An investigation with different smartphone sensors and machine learning<sup>[[3]](#ref3)</sup>
    - Wykorzystane sensorów telefonów z androidem do profilowania zachowania kierowcy
    - Potencjalne zastosowania takiego profilowania:
        - wykrywanie anomalii (zapobieganie sytacjom krytycznym)
        - zmniejszenie zużycia paliwa
        - w branży ubezpieczeń komunikacyjnych
    - Przykładową anomalią może być zbyt ostre/agresywne wykonanie zakrętu
    - Istniejące już rozwiązania:
        - https://www.aviva.co.uk/car-insurance/drive/ - personalny użytek, smartfony
        - https://greenroad.com/ - zastoswanie we flotach
        - https://www.ingenie.com/ - wykorzystywane jest “czarne pudełko” które zbiera dane
        - https://www.progressive.com/auto/discounts/snapshot/
        - https://www.seeingmachines.com/industry-applications/automotive/ - rozwiązanie zintegrowane z pojazdem
        - https://www.microsoft.com/en-us/research/project/nericell/ - windows phone, np. używa mikrofonu do wykrywania trąbienia
        - http://vehicularlab.uni.lu/projects/sensefleet/
- Driving Style Recognition Using a Smartphone as a Sensor Platform<sup>[[4]](#ref4)</sup>
    - Autorzy proponują system klasyfikujący styl jazdy kierowcy jako agresywny lub typowy (nieagresywny).
    - Już sama wiedza kierowcy o monitorowaniu jego jazdy przez urządzenie wpływa pozytywnie na bezpieczeństwo jazdy.
    - Proponowane rozwiązanie działa w całym zakresie na urządzeniu mobilnym. Nie są używane zewnętrzne dane oraz zasoby obliczeniowe.
    - Dzwiękowe powiadomienie o agresywnej jeździe. Udostępnione są dane z czujników na podstawie których ogłoszono alarm oraz te z okresu przed takim wykryciem.
    - Na podstawie danych z żyroskopu, akcelerometru oraz kątów Eulera orientacji urządzenia wykrywane są fragmenty sygnału które odpowiadają za wykonanie manewru. Następnie te fragmenty są porównywane z wcześniej przygotowanymi wzorcami w celu ich klasyfikacji jako agresywne lub nie.
- WreckWatch: Automatic Traffic Accident Detection and Notification with Smartphones<sup>[[5]](#ref5)</sup>
    - Proponowany jest system wykrywający wypadki drogowe oraz automatycznie powiadamiający odpowiednie służby.
    - Zapobieganie fałszywym alarmom jest kluczowym wyzwaniem w tego typu systemach.
    - System może przekazywać również podstawowe informacje na temat sceny zdarzenia do służb (ratownikom), np. dane z kamery urządzenia oraz mikrofonu.
- Safe Driving Using Mobile Phones<sup>[[6]](#ref6)</sup>
    - Analiza skuteczności wykorzystania urządzeń mobilnych do asystowania kierowcy w celu zwiększenia bezpieczeństwa.
    - Rozważana jest czułość przyrządów pomiarowych czy wpływ położenia urządzenia w pojeździe na rozpoznawanie manewrów.
    - Autorzy sugerują mierzenie stanu pojazdu (np. wykrywanie wczesnych zmian biegów a automatycznych skrzyniach biegów), analizę wzorców zachowania kierowcy oraz analizę stanu drogi (stan nawierzchni np. dziury).
- Survey of smartphone-based sensing in vehicles for intelligent transportation system applications<sup>[[7]](#ref7)</sup>
    - Przegląd literatury traktującej o zastosowaniu urządzeń mobilnych w inteligentnych systemach transportowych (ITS).
    
    

    
## Referencje

<small><a name="ref1">[1]</a> - Qi, W., Wen, H., Wu, Y., & Qin, L. (2017). Effect model of urban traffic congestion on driver’s lane-changing behavior. Advances in Mechanical Engineering, 9(9), 1687814017724087.</small>
<br>
<small><a name="ref2">[2]</a> - Weiwei Qi, Yulong Pei, Mo Song, and Yiming Bie, “Pattern Analysis of Driver’s “Pressure-State-Response” in Traffic Congestion,” Discrete Dynamics in Nature and Society, vol. 2013, Article ID 853845, 11 pages, 2013. doi:10.1155/2013/853845</small>
<br>
<small><a name="ref3">[3]</a> - Ferreira, J., Carvalho, E., Ferreira, B. V., de Souza, C., Suhara, Y., Pentland, A., & Pessin, G. (2017). Driver behavior profiling: An investigation with different smartphone sensors and machine learning. PLoS ONE, 12(4), e0174959. http://doi.org/10.1371/journal.pone.0174959</small>
<br>
<small><a name="ref4">[4]</a> - D. A. Johnson and M. M. Trivedi, "Driving style recognition using a smartphone as a sensor platform," 2011 14th International IEEE Conference on Intelligent Transportation Systems (ITSC), Washington, DC, 2011, pp. 1609-1615. doi: 10.1109/ITSC.2011.6083078</small>
<br>
<small><a name="ref5">[5]</a> - Jules White, Chris Thompson, Hamilton Turner, Brian Dougherty, and Douglas C. Schmidt. 2011. WreckWatch: Automatic Traffic Accident Detection and Notification with Smartphones. Mob. Netw. Appl. 16, 3 (June 2011), 285-303. DOI=http://dx.doi.org/10.1007/s11036-011-0304-8</small>
<br>
<small><a name="ref6">[6]</a> - M. Fazeen, B. Gozick, R. Dantu, M. Bhukhiya and M. C. González, "Safe Driving Using Mobile Phones," in IEEE Transactions on Intelligent Transportation Systems, vol. 13, no. 3, pp. 1462-1468, Sept. 2012. doi: 10.1109/TITS.2012.2187640</small>
<br>
<small><a name="ref7">[7]</a> - J. Engelbrecht, M. J. Booysen, G. J. van Rooyen and F. J. Bruwer, "Survey of smartphone-based sensing in vehicles for intelligent transportation system applications," in IET Intelligent Transport Systems, vol. 9, no. 10, pp. 924-935, 12 2015. doi: 10.1049/iet-its.2014.0248</small>
<br>