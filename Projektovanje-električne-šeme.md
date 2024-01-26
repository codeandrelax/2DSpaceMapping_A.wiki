Tema projektnog zadatka je projektovanje autonomnog vozila, a prvi korak u izradi jeste izrada električne šeme i projektovanje štampane ploče. Električnu šemu i štampanu ploču smo realizovali u programskom alatu KiCad. Kompletna šema data je na sljedećoj slici, a njeni dijelovi će biti zasebno pojašnjeni u nastavku.

![sema](https://github.com/codeandrelax/2DSpaceMapping_A/assets/117661784/e15272f5-4569-447d-a5be-dd23a610b78d)

## Mikrokontroler
Kao glavnu komponentu naše upravljačke ploče smo koristili mikrokontroler PIC24FJ64GA002 čiji datasheet se nalazi na sljedećem [linku](https://www.google.com/aclk?sa=l&ai=DChcSEwjJ0rLBx-GDAxXfN9QBHQVQCA8YABAAGgJvYQ&ase=2&gclid=CjwKCAiA75itBhA6EiwAkho9ey0H5o7jWS6IP2-PbG3rBCxK1t1a2GHUjS_7Zb4GPZhemWuP1AG9cBoCtU0QAvD_BwE&ei=ekemZe_0EuuW9u8PxOaxqA8&sig=AOD64_1i-6gm9JBEB6JgMeamjpw_bkZMBA&q&sqi=2&nis=4&adurl&ved=2ahUKEwjvmajBx-GDAxVri_0HHURzDPUQ0Qx6BAgJEAE). Mikrokontroler se sastoji od 28 pinova od kojih je par ostalo neiskorišteno, kao na primjer pinovi za oscilator, jer nam je bila dovoljna realizacija sa internim oscilatorom koji osciluje na 8 MHz. Prvi korak u realizaciji električne šeme nakon dodavanja mikrokontrolera jeste povezivanje pinova za napajanje u skladu sa preporukama proizvođača. Pinovi 28 i 13, koji nose naziv VDD , predstavljaju pinove za napajanje između kojih smo povezali kondenzatore za razdvajanje sa masom, kapacitivnosti 100 nF. Pin broj 20 pod nazivom VCAP/VDDCORE vezujemo za masu preko kondenzatora od 10 uF, a pin 19 (DISVREG) vežemo na masu čime omogućujemo interne regulatore. Pinovi broj 8 i 27 pod nazivom VSS spojeni su na masu.

![napajanje](https://github.com/codeandrelax/2DSpaceMapping_A/assets/117661784/73648570-1801-4933-8b32-a13b195227d5)

## Resetovanje i programiranje

MCLR, pin broj 1, predstavlja pin za resetovanje uredjaja. S obzirom na to da je našu projektovanu pločicu potrebno naknadno testirati i programirati, MCLR pin spajamo na prekidač sa dva stanja. U prvom stanju povezujemo MCLR pin na 3.3 V preko otpornika od 330 Ohma i 10 kOhma što predstavlja nominalan režim rada mikrokontrolera, a sa druge strane preko kondenzatora i tastera na masu kako bi pritiskom tastera kratko spojili MCRL pin na masu u slučaju potrebe za resetovanjem. U drugom slučaju, MCLR pin spajamo na odgovarajući konektor koji služi za programiranje pomoću PICkit 3 programatora. Odabrani parametri otpornika i kondenzatora koji su korišteni takođe prate preporuke proizvođača. Ove preporuke prikazaćemo na sljedećoj slici.

![preporuka](https://github.com/codeandrelax/2DSpaceMapping_A/assets/117661784/08312611-eef0-4295-be2b-5bf9b7f8c9e3)

Da bismo programirali mikrokontroler pomoću PICkit 3 programatora moramo obezbjediti konektor sa 5 pinova koji povezuje programator sa mikrokontrolerom. Prvi i peti pin konektora vežemo na napajanje i masu respektivno. Drugi pin se preko prekidača sa dva stanja veže za MCLR pin mikrokontrolera tako da se, kada je prekidač u drugom stanju, omogući programatoru da kontroliše naponske nivoe na ovom pinu. Ono što je najbitnije jesu treći i četvrti pinovi konektora koji su spojeni sa pinom 4 i 5 mikrokontrolera (RB0 i RB1). Pin RB0 ima ulogu PGD pina koji služi kao linija za prenos podataka preko ICSP protokola kojim se vrši programiranje, a pin RB1 ima ulogu PGC pina koji služi kao linija zajedničkog takta između programatora i mikrokontrolera. Na sljedećoj slici prikazan je kompletan dio šeme koji obuhvata spajanje MCLR pina i sklopa za programiranje.

![prog](https://github.com/codeandrelax/2DSpaceMapping_A/assets/117661784/fdf0d916-b647-40a2-a968-57548c6d8ea7)

## Spajanje WiFi komponente

Kao što je opisano u dijelu dokumentacije o izboru komponenti, korištena komponenta za realizaciju Wireless prenosa podataka je WRL-17149 bazirana na ESP8266-01 modulu. Ova komponenta sastoji se od ukupno 8 pinova: GND (masa), IO2 i IO0 (pinovi opšte namjene), RX i TX (pinovi interfejsa UART komunikacije), EN (omogućenje rada komponente), RST (pin za reset) i VCC (napajanje). Preporučeno napajanje komponente je +3.3V stoga smo pin za napajanje tako i spojili, GND pin naravno ide na masu. Prema datasheet-u uređaja možemo pronaći da se omogućenje uređaja vrši kratkim spajanjem EN pina na visok naponski nivo. Reset uređaja je aktivan na nizak naponski nivo, ali pošto nam nije neophodan onda smo ga _pull up_ otpornikom povezali na visok naponski nivo prema preporukama iz datasheet-a. Pinovi opšte namjene nam takođe nisu od značaja te njih nismo povezivali. Ono što je od značaja jeste komunikacija ove komponente sa mikrokontrolerom što se obavlja preko UART protokola. U ovu svrhu sa mikrokontrolera smo rezervisali jedan UART modul, a pinove 23 i 24 (RB12 i RB13) smo odabrali kao pinove za TX i RX linije veze sa pinovima WiFi komponente. Ovi pinovi imaju mogućnost remapiranja, što je neophodno kako bi se u firmware-u definisali kao pinovi za UART komunikaciju. Sljedeća slika prikazuje dio šeme koji pokazuje povezivanje WiFi komponente sa mikrokontrolerom.

![wifi](https://github.com/codeandrelax/2DSpaceMapping_A/assets/117661784/dc0bfa11-a960-4eb9-bad0-339e1183a32e)

## Spajanje ivičnog konektora

U dijelu dokumentacije vezanog za ivični konektor smo prikazali kreirani simbol i dali objašnjenje o pinovima našeg konektora. Dakle, ono što nam nudi već postojeća štampana ploča je mogućnost napajanja naše upravljačke ploče koristeći se sklopovima i regulatorima postojeće, a koja svoje napajanje dobija sa eksternih baterija. Stoga su nam od značaja pinovi 2 i 7 ivičnog konektora koji nam obezbjeđuju referetne napone mase i napajanja za čitavu upravljačku ploču. Pored ova dva pina od značaja su nam i pinovi 4 i 5 ivičnog konektora koji predstavljaju pinove za I2C komunikaciju, SDA i SCL respektivno. Da bismo ostvarili ovu komunikaciju sa strane mikrokontrolera, moramo rezervisati jedan I2C modul. Pošto su pinovi mikrokontrolera za I2C komunikaciju predefinisani od strane proizvođača, onda njih koristimo za povezivanje. Ti pinovi su pin 17 (RB8) za SCL liniju i pin 18 (RB9) za SDA liniju. Ono što je bitno da I2C komunikaciju jeste da ove linije moramo povezati _pull up_ otpornicima na visok naponski nivo da bi obezbjedili ispravnu komunikaciju, pa je to učinjeno pomoću dva otpornika otpornosti 4.7 kOma. Ono što je još bitno napomenuti je da smo dodali dvije testne tačke povezane na linije napajanja, da bismo se uvjerili da je napajanje koje dobija naš mikrokontroler nakon povezivanja sa postojećom pločom korektno. Dio šeme koji prikazuje spajanje ivičnog konektora sa mikrokontrolerom je dat na sljedećoj slici.

![edge](https://github.com/codeandrelax/2DSpaceMapping_A/assets/117661784/b0ba29d7-26da-4242-b7f9-355224ab9b03)

Za komunikaciju mikrokontrolera sa ostalim periferijama koristićemo I2C, SPI i UART interfejse.
I2C pinovi su definisani kao SCL i SDA pinovi pod rednim brojem 17 i 18.
Linije komunikacije SDA i SCL smo spojili preko pullup otpornika na napajanje.
Za UART interfejs smo koristili predefinisane pinove RB10 i RB11, a na samoj ploči smo izveli konektore za TX i RX liniju.
Pinovi RB15, RB7, RB3 i RB2 su predefinisani i koristimo ih za SPI komunikaciju sa periferijama i njihova uloga je:
- SS (Slave select)
- CLK 
- SDI (Serial data input)
- SDO (Serial data output)

U svrhu kreiranja pristupnog porta za povezivanje sa postojećom pločom koristili smo predefinisane pinove RB5 i RB6 koji zapravo predstavljaju linije potrebne za I2C komunikaciju.