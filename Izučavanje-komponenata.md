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

Za kompletnu realizaciju i funkcionalnost autonomnog vozila, neophodno je da testiramo i pokrenemo motore na tačkovima vozila. Naime, za pokretanje točkova potrebno je koristiti I2C interfejs. Da bismo pokrenuli točkove, treba da generišemo I2C signale koristeći mikrokontroler na našoj štampanoj  pločici, koja preko edge connector-a komunicira sa upravljačkom pločom samog vozila. Dalje, upravljačka ploča preko linija veze daje DC motorima točkova odgovarajuće upravljačke napone za kontrolu kretanja.  

Na sljedećoj slici prikazano je vozilo sa točkovima i motorima, i upravljačkom pločom samog vozila.

![viber_image_2024-04-17_15-21-24-826](https://github.com/codeandrelax/2DSpaceMapping_A/assets/127949851/27bcdff6-c9fd-4142-a071-775be83971fe)

Konfiguracija I2C interfejsa treba da bude takva da mozemo da komuniciramo sa I2C drajverom PCA9633, koji onda na svoja 4 izlaza generiše PWM signal i na taj način pokreće [kontroler](https://www.ti.com/lit/ds/symlink/drv8833c.pdf?ts=1712659810953).

Kada je riječ o željenom načinu kretanja točkova, neophodno je podešavanje kroz konfiguraciju registara PCA9633 modula, preko I2C interfejsa, u skladu sa datim vrijednostima u tabeli:

![image](https://github.com/codeandrelax/2DSpaceMapping_A/assets/127949851/e5ea63fd-a14f-45b7-987c-e33670da7830)

U nastavku je dat gif sa prikazom kretanja vozila unaprijed i pri maksimalnoj brzini:


![l](https://github.com/codeandrelax/2DSpaceMapping_A/assets/127949851/f13ff904-0811-477a-a169-5b4e5ba01114)


