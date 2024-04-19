## Izbor programskog jezika i opšte informacije

Kao programski jezik za razvoj korisničke aplikacije odabran je jezik Python. Sve softverske komponente aplikacije razvijane su u datom programskom jeziku. Glavni razlog za izbor datog programskog jezika jeste jednostavnost jezika, efikasan i brz razvoj aplikacija kao i veliki broj dostupnih biblioteka koje su otvorenog koda, dobro dokumentovane i sa jasnim API-jem što omogućava još lakši razvoj aplikacija. 

Biblioteke koje su korištene u svim softverskim komponenatama, kao i linkovi ka njihovim zvaničnim stranicama dati su u nastavku:
* NumPy - https://numpy.org/
* PyGame - https://www.pygame.org/news
* websockets - https://websockets.readthedocs.io/en/stable/

Biblioteka NumPy koristi se u svrhu efikasnih proračuna udaljenosti i poziva trigonometrijskih funkcija koje se koriste prilikom iscrtavanja. Biblioteka PyGame je osnovna biblioteka koja obezbjeđuje razne metode za jednostavan razvoj grafičkih interfejsa i sam rad simulatora kao i prikaz 2D mape prostorije u glavnoj aplikaciji. Biblioteka websockets koristi se za realizaciju WiFi komunikacije glavne aplikacije sa autonomnim vozilom (i simulatorom) i koja nudi razne metode za održavanje i slanje poruka putem WiFi.

Sve softverske komponente projekta nalaze se u podfolderu _software_ glavnog foldera projekta (sa project grane), a one spadaju u jednu od dvije aplikacije - aplikacija simulatora LIDAR-a i aplikacija iscrtavanja prostora.

## Simulator LIDAR senzora
U svrhu razvoja i testiranja glavne korisničke aplikacije koja će vršiti mapiranje prostora oko autonomnog vozila prije realizacije samog vozila (hardware-a i firmware-a) bilo je potrebno razviti neku aplikaciju, koja će na visokom nivou simulirati kretanje vozila kroz zamišljenu prostoriju, te slanje podataka dobijenih od strane LIDAR senzora ka korisničkoj aplikaciji putem WiFi u svrhu prikaza istih na 2D mapi. Dakle, da bi se ubrzao razvoj i realizacija projekta, tokom čekanja na dostavljanje hardverskih komponenti, implementiran je simulator koji će omogućiti razvoj glavne korisničke aplikacije. Softverske komponente koje sačinjavaju aplikaciju simulatora sadržane su unutar _lidar_simulator_ podfoldera unutar software foldera. 

Dakle, aplikaciju čine tri fajla sa izvornim kodom:
* sensor.py
* env.py
* main.py

Unutar sensor.py fajla nalazi se izvorni kod koji opisuje komponentu LIDAR senzora na visokom nivou. Ovaj fajl sadrži jednu klasu (LaserSensor) koja opisuje LIDAR sa osnovnim atributima koji čine neki LIDAR, kao što su opseg udaljenosti mjerenja i broj obrtaja u sekundi. Pored tih atributa, postoje i atributi značajni za izvršavanje simulatora, kao što su trenutna pozicija vozila, mapa prostorije i njene dimenzije. Unutar ovog fajla nalaze se dvije metode. Glavna metoda je metoda _sense_obstacles_ koja na zadatoj mapi prostora vrši jednu punu rotaciju lidara i sa određenom rezolucijom vrši mjerenja udaljenosti od potencijalnih prepreka. Kada završi rad vraća sve pronađene prepreke kao niz uređenih parova (rastojanje_od_prepreke, ugao_detekcije). Za svoj rad koristi drugu metodu klase, a to je metoda _distance_ koja vraća udaljenost tačke proslijeđene kao argument od trenutne pozicije vozila.

Unutar env.py fajla nalazi se klasa buildEnviroment koja ima zadatak da upotrebom PyGame biblioteke izgradi GUI ekran na kojem će biti prikazana mapa prostorije koja se preslikava i kroz koju vozilo prolazi. Takođe sadrži neke bitne metode koje se tiču rada programa, a koje omogućavaju da se i u simulatoru primjeti rad LIDAR senzora, odnosno da se označe mjesta koje je LIDAR senzor skenirao tokom prolaska kroz prostoriju. Metoda _da_to_pos_ računa koordinate tačke prepreke u odnosu na njenu udaljenost i ugao detekcije, metoda _store_data_ čuva sve pronađene tačke prepreka i konačno metoda _show_data_ vrši njihovo iscrtavanje na isti ekran na kome je prikazana i mapa prostorije. Ono što je bitno napomenuti u ovom dijelu je, da bi simulator ispravno radio, korisnik mora da obezbjedi tlocrt prostorije koju zamišljeno obilazi autonomno vozilo kao sliku u .png formatu sa nazivom _map.png_. Ova slika kao što je rečeno treba da bude tlocrt neke željene prostorije, takav da su zidovi prostorije popunjeni crnom bojom (ovo je ključno za rad detekcije prepreka kod metode iz sensor.py fajla). Primjer prostorije koja se koristi u ovom slučaju data je na sljedećoj slici.

![map](https://github.com/codeandrelax/2DSpaceMapping_A/assets/117661784/505bd197-267e-4a42-ac49-77ef6df2e4d1)

Konačno, u fajlu main.py, nalazi se glavni program koji objedinjuje sam rad simulatora i implementaciju WiFi prenosa ka aplikaciji za iscrtavanje. Što se tiče WiFi komunikacije, neophodna nam je biblioteka websockets i njene dvije metode _connect_ i _send_. Metodom _connect_ se povezujemo sa host uređajem na kome se izvršava aplikacija za iscrtavanje prostora. Bitno je napomenuti da u varijablu IP_ADDRESS koja se nalazi na početku main.py skripte obavezno podesimo IP adresu datog hosta prije pokretanja simulatora. Nakon što se uspješno poveže, simulator na host šalje sve pronađene prepreke koje je dobio tokom trenutnog ciklusa skeniranja lidara. Unutar glavnog programa, sistem ciklično kupi podatke koje detektuje lidar pozivom metode _sense_obstacles_ i formatira ih u jedan string razdvajanjem svih podataka zapetom, radi jednostavnog parsiranja unutar aplikacije za iscrtavanje. Ovaj string se dalje proslijeđuje metodi za slanje ka udaljenom host uređaju kroz prethodno opisane funkcije. Pored toga unutar glavnog programa se vrši i prikupljanje pozicije zamišljenog autonomnog vozila, koje je u slučaju ovog simulatora kursor miša. Biblioteka PyGame nam nudi metode za uzimanje pozicije kao koordinata koje predstavljaju piksel na koji kursor pokazuje u datom trenutku. Da bi se simuliralo vrijeme jednog obrtaja lidara kao u stvarnosti, unutar glavnog programa ovaj proces se uspavljuje softverskim kašnjenjem koje zavisi od specificiranog broja obrtaja po sekundi modelovanog lidara. 
Konačno, primjer rada simulatora je kratko ilustrovan na sljedećem gif-u.

![lidar](https://github.com/codeandrelax/2DSpaceMapping_A/assets/117661784/61eeb513-02dd-42ce-9445-1d3b542ee193)

## Aplikacija iscrtavanja prostora

Nakon aplikacije koja simulira rad LIDAR-a, bilo je potrebno razviti aplikaciju koja će na odgovarajući način iscrtavati mapirani prostor na osnovu podataka koje šalje LIDAR. Aplikacija je sadržana u fajlu main.py koji se nalazi u folderu space_mapping.

Unutar main.py fajla nalazi se glavni program koji putem Wi-Fi komunikacije prima podatke od aplikacije koja simulira rad LIDAR-a. Iz tog razloga koristimo biblioteku websockets.  Koristimo funkciju receiver koja se izvršava kada stigne poruka preko websocket-a , zatim podatke pohranjujemo u varijablu lidar_data.

Funkcija da_to_pos pretvara podatke koje šalje LIDAR, a to su udaljenost i ugao u odgovarajuće prostorne koordinate. Zatim imamo funkciju screen_update koja služi za ažuriranje ekrana. Prvo se iscrta ekran bijele boje. Zatim se analiziraju podaci primljeni s LIDAR-a i iscrtava se kružnica za svaku detektovanu prepreku. 

Pored iscrtavanja prepreka na ekranu, omogućena su i dva dugmeta koja služe za kontrolu kretanja vozila - start i stop dugme. Oni se iscrtavaju u uglovima pomoću funkcije _draw_start_and_stop_. Provjera da li je pritisnuto neko od ovih dugmadi dešava se u funkciji _check_start_stop_, gdje se pomoću funkcija biblioteke pygame uzima pozicija kursora miša, ako se desio klik i ispituje da li se nalazi unutar granica u kojima su iscrtana dugmad. Ako je to slučaj, odgovarajuća komanda se šalje udaljenom autonomnom vozilu preko WiFi veze pomoću funkcija websocket biblioteke.

Da bi se smanjio računski udio sa strane firmware-a i mikrokontrolera, u ovoj aplikaciji omogućene su i transformacije "sirovih" podataka koje šalje autonomno vozilo tako da se one prilagode formatu udaljenost i ugao detekcije. Ove funkcije su _conv_voltage_to_distance_ koja pretvara napon dobijen sa AD konvertora u udaljenost i funkcija _get_angle_from_duty_cycle_ koja pretvara trenutni faktor popune u ugao. Ove funkcije koristi glavna funkcija _convert_data_ koja dobijene rezultate formatira u odgovarajući niz podataka koji se kasnije koristi. Ove funkcije su bile neophodne da bi se aplikacija prilagodila izmjenjenom projektnom zahtjevu koji postavlja korištenje servo motora i IR senzora umjesto LIDARA za detekciju prepreka.

Podešavanjem globalne varijable SIMULATOR obezbjeđuje se izbor režima rada (0 - podaci sa aut. vozila, 1 - korištenje simulatora). Takođe, ako se radi sa stvarnim autonomnim vozilom potrebno je podesiti i njegovu IP adresu, kroz globalnu varijablu ROBOT_IP_ADDR.

![app-ezgif com-video-to-gif-converter](https://github.com/codeandrelax/2DSpaceMapping_A/assets/117661784/c7a4f68b-f53d-4806-881d-30c056ad4fb0)
