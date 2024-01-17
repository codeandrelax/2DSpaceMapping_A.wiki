Tema projektnog zadatka je projektovanje autonomnog vozila, a prvi korak u izradi jeste projektovanje štampane ploče.
Štampanu ploču smo realizovali u programskom alatu KiCad.
Za izradu smo koristili mikrokontroler PIC24FJ64GA002 čiji datasheet se nalazi na sljedećem [linku](https://www.google.com/aclk?sa=l&ai=DChcSEwjJ0rLBx-GDAxXfN9QBHQVQCA8YABAAGgJvYQ&ase=2&gclid=CjwKCAiA75itBhA6EiwAkho9ey0H5o7jWS6IP2-PbG3rBCxK1t1a2GHUjS_7Zb4GPZhemWuP1AG9cBoCtU0QAvD_BwE&ei=ekemZe_0EuuW9u8PxOaxqA8&sig=AOD64_1i-6gm9JBEB6JgMeamjpw_bkZMBA&q&sqi=2&nis=4&adurl&ved=2ahUKEwjvmajBx-GDAxVri_0HHURzDPUQ0Qx6BAgJEAE).
Mikrokontroler se sastoji od 28 pinova od kojih je par ostalo neiskorišteno, kao na primjer pinovi za oscilator, jer nam je bila dovoljna realizacija sa internim oscilatorom koji osciluje na 8 MHz.
Pinovi 28 i 13, koji nose naziv VDD , predstavljaju pinove za napajanje koje smo povezali preko sprežnih kondenzatora kapacitivnosti 100 nF.
Pin broj 20 pod nazivom VCAP/VDDCORE vezujemo za masu preko kondenzatora, ako je regulator omogućen (DISVREG spojen na masu).

![image](https://github.com/codeandrelax/2DSpaceMapping_A/assets/127949851/2332457a-6f09-4a2b-bcdc-f8b36a5d1958)

MCLR, pin broj 1, predstavlja pin za resetovanje uredjaja.
S obzirom na to da je našu projektovanu pločicu potrebno naknadno testirati i programirati, MCLR pin spajamo na prekidač sa dva stanja.
U prvom stanju povezujemo MCLR pin na 3.3 V preko otpornika od 330 Ohma i 10 kOhma i na masu preko kondenzatora i jumpera kako bi odvojili kondenzatora od pina u slučaju potrebe za resetovanjem.
U drugom slučaju, MCLR pin spajamo na odgovarajući konektor koji služi za programiranje.

Pinovi RB0 i RB1  su predefinisani za programiranje štampane ploče.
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
Da bismo omogućili WiFi, koristili smo modul ESP8266 koji komunicira preko UART interfejsa.
Iz tog razloga, RX liniju navedenog modula povezujemo sa predefinisanim pinom RB13, a TX povezujemo sa pinom RB12.
Modul ESP8266 dovodimo na napajanje i masu, dok pinove RST i EN spajamo na visok logički nivo (3.3 V).