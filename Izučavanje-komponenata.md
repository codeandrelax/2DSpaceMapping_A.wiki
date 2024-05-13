## IR Distance Click senzor

U sklopu zahtjeva projektnog zadatka neophodno je bilo da se pozabavimo sa ograničenjima i preprekama na koje autonomno vozilo nailazi na svojoj putanji.
Da bismo spriječili eventualne "sudare" i omogućili ispravno kretanje, koristili smo IR Distance Click senzor.

IR Distance Click senzor je kompaktna dodatna ploča koja aplikaciji dodaje mogućnost mjerenja udaljenosti na osnovu infracrvenog zračenja. Ova ploča sadrži GP2Y0A60SZ0F, Sharpovu senzorsku jedinicu za mjerenje udaljenosti.
To je senzor sastavljen od integrisane kombinacije PSD (detektor osjetljiv na položaj), IR LED (infracrvena dioda koja emituje svjetlost) i kruga za obradu signala.

![image](https://github.com/codeandrelax/2DSpaceMapping_A/assets/127949851/94230048-44d9-4606-bf91-7185fe0c071b)

Senzor može mjeriti udaljenost do objekta od 10 do 150 cm, koristeći metodu triangulacije za mjerenje udaljenosti.
IR Distance Click je podržan mikroSDK kompatibilnom bibliotekom, koja uključuje funkcije koje pojednostavljuju razvoj softvera.

Kako bismo testirali dati senzor, u kontekstu našeg projektnog zadatka, koristili smo LED diodu kojom smo signalizirali aktivnost senzora na datu udaljenost.
U videu datom ispod, prikazana je praktična realizacija i način testiranja senzora.


https://github.com/codeandrelax/2DSpaceMapping_A/assets/127949851/060bc77c-a67c-4905-b959-ab47bbbd9804

Datasheet IR Distance Click senzora je prikazan na sljedećem [linku](https://www.digikey.at/en/htmldatasheets/production/1847286/0/0/1/ir-distance-click-manual) .

## Servo High End Micro motor

Analogni servo motor sa plastičnim zupčanikom u mikro veličini.
Servo High End Micro je brz, precizan, pouzdan i nudi dobar omjer cijene i performansi. Zbog svoje visoke kvalitete izrade i upotrebe visokokvalitetnih komponenti, popularan je i među proizvođačima modela i u industriji. 
Kontrola rada servo motora vrši se kontrolnim PWM signalom koji generišemo sa upravljačke ploče. Frekvencija ovog PWM signala je 50Hz, a ugao zakretanja zavisi od faktora popune tog signala. Početnom uglu od 0 stepeni odgovara faktor popune od 2.5%, a maksimalnom uglu od 180 stepeni odgovara faktor popune od 12.5%.

![image](https://github.com/codeandrelax/2DSpaceMapping_A/assets/127949851/91d4d21e-7b47-45a7-b93f-77722c037a30)

Na sljedećem snimku prikazali smo praktični način realizacije i testiranje navedenog servo motora.

https://github.com/codeandrelax/2DSpaceMapping_A/assets/127949851/0c36e27c-0ad1-4302-996d-bce711930d2c

Datasheet servo motora je dat na sljedećem [linku](https://cdn-reichelt.de/documents/datenblatt/C160/033212_15_16_074420_SERVOS.pdf).


## Pokretanje motora na točkovima

Za kompletnu realizaciju i funkcionalnost autonomnog vozila, neophodno je da testiramo i pokrenemo motore na točkovima vozila. Naime, za pokretanje točkova potrebno je koristiti I2C interfejs. Da bismo pokrenuli točkove, treba da generišemo I2C signale koristeći mikrokontroler na našoj štampanoj  pločici, koja preko edge connector-a komunicira sa upravljačkom pločom samog vozila. Dalje, upravljačka ploča preko linija veze daje DC motorima točkova odgovarajuće upravljačke napone za kontrolu kretanja.  

Na sljedećoj slici prikazano je vozilo sa točkovima i motorima, i upravljačkom pločom samog vozila.

![viber_image_2024-04-17_15-21-24-826](https://github.com/codeandrelax/2DSpaceMapping_A/assets/127949851/27bcdff6-c9fd-4142-a071-775be83971fe)

Konfiguracija I2C interfejsa treba da bude takva da možemo da komuniciramo sa I2C drajverom PCA9633, koji onda na svoja 4 izlaza generiše PWM signal i na taj način pokreće [kontroler](https://www.ti.com/lit/ds/symlink/drv8833c.pdf?ts=1712659810953).

Kada je riječ o željenom načinu kretanja točkova, neophodno je podešavanje kroz konfiguraciju registara PCA9633 modula, preko I2C interfejsa, u skladu sa datim vrijednostima u tabeli:

![image](https://github.com/codeandrelax/2DSpaceMapping_A/assets/127949851/e5ea63fd-a14f-45b7-987c-e33670da7830)

U nastavku je dat gif sa prikazom kretanja vozila unaprijed i pri maksimalnoj brzini:


![l](https://github.com/codeandrelax/2DSpaceMapping_A/assets/127949851/f13ff904-0811-477a-a169-5b4e5ba01114)

## Wi-Fi modul - ESP8266-01

U dijelu implementacije  ovog projekta koristili smo Wi-Fi modul ESP8266-01. Kako bismo na adekvatan i što efikasniji način riješili naš problem, bilo je potrebno proučiti princip rada ovog modula. 

ESP8266-01 predstavlja bežični SoC koji se vrlo često koristi u kombinaciji sa mikrokontrolerom za potrebe bežične komunikacije. Sam modul omogućava mikrokontroleru da pristupi Wi-Fi mreži. Postoji više verzija modula ESP8266, a uglavnom se međusobno razlikuju po broju GPIO pinova. U slučaju modula ESP8266-01 postoje dva GPIO pina. Pored njih imamo pinove za napajanje i masu (VCC i GND), pin za reset modula aktivan na nizak logički nivo, CH_PD  pin za omogućenje modula (chip enable pin) aktivan na visok logički nivo, kao i TX i RX pinove za serijsku komunikaciju (komunikaciju putem UART-a).  Na slici ispod možemo vidjeti izgled modula, kao i raspored pinova.

![Capture1](https://github.com/codeandrelax/2DSpaceMapping_A/assets/128183905/636c93f6-029b-4ecd-9be9-8505cb048425)

![Capture](https://github.com/codeandrelax/2DSpaceMapping_A/assets/128183905/0f0e2bfd-90a0-46d6-ab35-484a812944f5)

Napon koji je potreban dovesti za ispravan rad modula kreće se od 3 do 3.6V. Dakle, modul koristi logiku od 3.3V i svi naponi iznad 3.6V bi doveli do oštećenja i neispravnog rada modula. Kao što smo već naveli, prednost korišćenja ovog modula jeste jednostavnost, male dimenzije i povoljna cijena, ali se nedostaci ogledaju u ograničenoj dostupnoj memoriji i broju GPIO pinova.  U svrhe ovog projekta modul zadovoljava sve potrebe i stoga je korišten. 

Što se tiče hardverskog pristupa, pored pinova za masu i napajanje, koristili smo pinove RX i TX koji su povezani sa predefinisanim pinovima na mikrokontroleru, a u svrhu ostvarenja serijske komunikacije putem UART protokola.

ESP8266-01 modul dolazi sa već instaliranim AT firmware-om. Time je podržana komunikacija modula sa mikrokontrolerom putem jednostavnih AT komandi. Komande se šalju modulu putem serijske veze (UART) kako bi se obavile neke akcije ili podesile odgovarajuće postavke. Slanjem komande AT modul šalje odgovor OK i time dobijamo potvrdu da je modul spreman za rad.

Ovaj modul može da radi u tri različita režima: 

1. Access Point (AP)
2. Station (STA)
3. Oboje istovremeno

Ukoliko se konfiguriše kao AP, ponaša se kao dostupna Wi-Fi mreža i omogućava drugim uređajima da se povežu. U suštini omogućava se komunikacija između Wi-Fi modula i uređaja koji se poveže. Ukoliko se konfiguriše u drugom režimu, tada se Wi-Fi modul može povezati na neku internet mrežu i svi uređaji koji su povezani na tu mrežu mogu komunicirati s modulom.

Primjer komande koja omogućava konfiguraciju modula u režimu AP:
AT+CWMODE=2  
Nakon što je odabran režim rada Wi-Fi modula, korisno bi bilo povezati se na neku mrežu, što činimo sljedećom komandom, pri čemu Wi-FiNetwork  i Password zamjenjujemo stvarnim nazivom i šifrom:
AT+CWJAP= “Wi-FiNetwork”,“Password” 

Neke od osnovnih AT komandi su date na sljedećem linku:
https://www.pridopia.co.uk/pi-doc/ESP8266ATCommandsSet.pdf

Dok je detaljan skup AT instrukcija dostupan na sljedećem linku:
https://www.espressif.com/sites/default/files/4a-esp8266_at_instruction_set_en_v1.5.4_0.pdf

U suštini, princip rada modula se zasniva na tome da putem serijske veze (UART protokol) ostvarujemo komunikaciju između mikrokontrolera i Wi-Fi modula, zatim slanjem AT komandi modulu omogućavamo njegovo podešavanje, ali i izvršavanje određenih akcija.
 
UART komunikacija se vrši između mikrokontrolera i Wi-Fi modula, na način da se TX linija na mikrokontroleru povezuje sa RX linijom Wi-Fi modula i obratno. Tipična brzina prenosa iznosi 115 200 bps, zato je potrebno uskladiti istu brzinu i na strani mikrokontrolera i modula. Mikrokonroler šalje AT komande modulu putem UART komunikacije, zatim modul nakon što primi komandu, izvršava određenu akciju i može da pošalje povratnu informaciju putem UART komunikacije. 

Na slici je prikazan način povezivanja mikrokontrolera i USB UART modula:

![usbbb](https://github.com/codeandrelax/2DSpaceMapping_A/assets/127949851/79966e0d-3021-43b6-8b09-84e7cc8d9cb7)

![wifi](https://github.com/codeandrelax/2DSpaceMapping_A/assets/127949851/339da221-b516-4cbd-b86a-adc051ad4924)

## Ultrazvučni senzor HC-SR04

Ultrazvučni senzor HC-SR04 koristi sonar za određivanje udaljenosti do objekta kao što to rade šišmiši ili delfini. HC-SR04 nudi izvrsnu beskontaktnu detekciju raspona sa visokom preciznošću i stabilnim očitavanjem u pakiranju jednostavnom za upotrebu. Od 2 cm do 400 cm domet. Na njegov rad ne utiču sunčeva svjetlost ili tamni materijal. Dolazi u kompletu sa modulom ultrazvučnog predajnika i prijemnika.
Koristi DC napajanje od +5 V i ima efektivni ugao koji je manji od 15 stepeni.

![image](https://github.com/codeandrelax/2DSpaceMapping_A/assets/127949851/83dae5e4-acba-4d29-9f01-d3358a01716a)

![image](https://github.com/codeandrelax/2DSpaceMapping_A/assets/127949851/0adcf104-eb9f-4678-99d1-a4ea15468b1a)

Specifikacije proizvoda i ograničenja su dati na slici ispod:
![image](https://github.com/codeandrelax/2DSpaceMapping_A/assets/127949851/79f91be8-1441-4942-8c17-629bf063ae12)

Na sljedećoj slici je prikazan  vremenski dijagram ultrazvučnog senzora HC-SR04. Za početak mjerenja, triger mora primiti impuls logičke jedinice u trajanju od najmanje 10us, što će dovesti do toga da senzor šalje 8 ciklusa ultrazvučnog praska na 40kHz i čeka reflektovani ultrazvučni prasak. Kada senzor detektuje ultarzvuk iz prijemnika, postaviće pin Echo na visok logički nivo (5V) i odgoditit za period (širinu) koji je proporcionalan udaljenosti.

![image](https://github.com/codeandrelax/2DSpaceMapping_A/assets/127949851/46e5a797-c3da-4a40-934e-cbe7937d3937)

Testiranje i način povezivanje senzora prikazan je na sljedećoj slici:

![viber_image_2024-05-13_11-43-52-027 (1)](https://github.com/codeandrelax/2DSpaceMapping_A/assets/127949851/4f14b24b-e260-4d4c-80bd-9c997e0c7426)


