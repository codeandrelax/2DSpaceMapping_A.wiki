## Mikrokontroler
Kao osnovnu komponentu koristili smo mikrokontroler PIC24FJ64GA002-E/SO iz familije mikrokontrolera PIC24FJ64GAxx proizvođača Microchip. Ovaj mikrokontroler je 16-bitni mikrokontroler koji dolazi u pakovanju sa 28 pinova. Ukupno ima 21 I/O pin, od čega je 16 moguće remapirati. Mikrokontroler ima 64KB trajne fleš memorije i 8KB RAM memorije. Pored mogućnosti povezivanja vanjskih oscilatora, sadrži interni oscilator koji obezbjeđuje taktni signal na frekvenciji od 8MHz, uz mogućnost povećanja takta upotrebom PLL-a do 32MHz. Mikrokontroler sadrži po 2 modula za UART, SPI i I2C, 10-bitni AD konvertor sa 10 kanala i frekvencijom odmjeravanja od 500 kHz kao i mnogim drugim naprednim periferijama. Datasheet mikrokontrolera se nalazi na sljedećem [linku](https://pdf1.alldatasheet.com/datasheet-pdf/view/515094/MICROCHIP/PIC24FJ64GA002.html). Odabrana komponenta mikrokontrolera je rađena SMD tehnologijom izrade.


![uc](https://github.com/codeandrelax/2DSpaceMapping_A/assets/117661784/46d4cd07-95ee-43e4-a08d-df79b935bfdd)

## WiFi modul
Komponenta koja služi za WiFi komunikaciju je WRL-17146 ploča proizvođača SparkFun Electronics čija je osnova ESP8266-01 WiFi modul. Ovaj modul se sastoji od WiFi antene, RF filtara i pojačavača koji omogućavaju bežičnu komunikaciju 802.11 b/g/n protokolom. Komunikacija sa komponentnom WRL-17146 sa strane mikrokontrolera obavlja se pomoću UART protokola. Pored pinova za RX i TX za UART komunikaciju komponenta sadrži pinove i za napajanje, masu, chip enable i reset. Preporučeni napon napajanja za ovu komponentu je 3.3V. Resetovanje se vrši dovođenjem niskog naponskog nivoa na reset pin, a omogućenje dovođenjem visokog naponskon nivoa na chip enable pin. Postoje još i dodatna dva GPIO pina koji u našoj primjeni nisu od interesa. Datasheet ove komponente koji opisuje sve pinove, načine povezivanja i komunikaciju dat je na sledećem [linku](https://www.microchip.ua/wireless/esp01.pdf). Ova komponenta rađena je _through hole_ tehnologijom izrade.

![slika2](https://www.robotbanao.com/cdn/shop/products/esp-01-esp8266-arduino-compatible-serial-esp01-wifi-wireless-transceiver-module-32482970173676.jpg?v=1634990558)

## Ostale komponente

### Prekidač sa dva stanja
Da bismo omogućili programiranje mikrokontrolera ujedno sa njegovim radom i resetovanjem, MCLR pin mikrokontrolera povezujemo sa različitim kolima pomoću komponente prekidača sa dva stanja SLW-1276864-4A-D (_single pole double throw_) proizvođača CUI Devices. Datasheet ovog prekidača dat je na sledećem [linku](https://eu.mouser.com/datasheet/2/670/slw_1276864_4a_d-3240930.pdf). Prekidač je rađen _through hole_ tehnologijom izrade.

![slika](https://www.cuidevices.com/products/image/getproductimage/694777?typecode=m)

### Taster za reset mikrokontrolera
Da bismo resetovali uredjaj tokom rada koristimo taster koji će kratko spojiti MCRL pin mikrokontrolera preko kondenzatora na masu. Taster koji smo odabrali je jednostavni taktilni taster COM-12992 od proizvođača SparkFun Electronic. Ovaj taster dolazi sa niskom cijenom, a od samog proizvođača je preporučen kao dobar izbor za funkcije resetovanja na štampanim pločama stoga je bio logičan izbor. Rađen je u SMD tehnologiji.

![btn](https://github.com/codeandrelax/2DSpaceMapping_A/assets/117661784/7d8c31ee-28a6-4b29-9450-302b9049485e)

### Kondenzatori
Za potrebe projektovanja električne šeme koristili smo tri kondenzatora od 100 nF i jedan kondenzator od 10 uF čija je glavna uloga bila da budu kondenzatori za razdvajanje između linija napajanja i mase. Pored navedenih kondenzatora imali smo i jedan već spomenuti sprežni kondenzator od 100 nF koji je imao ulogu kratkog spajanja MCLR pina na masu u slučaju pritiska tastera za reset. Svi korišteni kondenzatori su keramički kondenzatori (prema preporukama proizvođača mikrokontrolera) proizvođača KEMET i rađeni su u SMD tehnologiji.

![c1](https://github.com/codeandrelax/2DSpaceMapping_A/assets/117661784/179968d5-c93b-429d-a287-2977aec1cfbc)

### Otpornici
Korišteni otpornici su birani u svrhu _pull up_ ili _pull down_ uloga na električnoj šemi. Za potrebe I2C komunikacije izvršen je _pull up_ SDA i SCL linija otpornicima 4.7 kOma, a pošto koristimo oba I2C modula, potreban broj ovih otpornika je četiri. Linije koje služe da programiranje mikrokontrolera PGC i PGD moraju biti u _pull down_ režimu kada mikrokontroler radi (ne programira se) stoga su u tu svrhu korištena 2 _pull down_ otpornika otpornosti 10 kOma. Prema preporukama proizvođača mikrokontrolera, MCLR pin prilikom rada mikrokontrolera mora biti povezan na visok naponski nivo pomoću 2 _pull up_ otpornika vrijednost 330 Oma i 10 kOma pa su to još dva potrebna otpornika. Za potrebe WiFi komunikacije morali smo RST pin komponente povezati na visok naponski nivo pomoću _pull up_ otpornika otpornosti 10 kOma. Sve otpornike odabrali smo od strane proizvođača Panasonic rađene u SMD tehnologiji.

![r](https://github.com/codeandrelax/2DSpaceMapping_A/assets/117661784/b412b176-1a31-4ad1-a739-c2d362a9648d)

