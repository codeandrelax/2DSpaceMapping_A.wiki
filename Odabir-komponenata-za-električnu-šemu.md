## Mikrokontroler
Kao osnovnu komponentu koristili smo mikrokontroler PIC24FJ64GA002 iz familije mikrokontrolera PIC24FJ64GAxx. Ovaj mikrokontroler je 16-bitni mikrokontroler koji dolazi u pakovanju sa 28 pinova. Ukupno ima 21 I/O pin, od čega je 16 moguće remapirati. Mikrokontroler ima 64KB trajne fleš memorije i 8KB RAM memorije. Pored mogućnosti povezivanja vanjskih oscilatora, sadrži interni oscilator koji obezbjeđuje taktni signal na frekvenciji od 8MHz, uz mogućnost povećanja takta upotrebom PLL-a do 32MHz. Mikrokontroler sadrži po 2 modula za UART, SPI i I2C, 10-bitni AD konvertor sa 10 kanala i frekvencijom odmjeravanja od 500 kHz kao i mnogim drugim naprednim periferijama. Datasheet mikrokontrolera se nalazi na sljedećem [linku](https://pdf1.alldatasheet.com/datasheet-pdf/view/515094/MICROCHIP/PIC24FJ64GA002.html).

![slika1](https://assets.rs-online.com/f_auto,q_auto/70046339.jpg)

## WiFi modul
Komponenta koja služi za WiFi komunikaciju je ESP8266 WiFi modul. Ovaj modul se sastoji od WiFi antene, RF filtara i pojačavača koji omogućavaju bežičnu komunikaciju 802.11 b/g/n protokolom. Komunikacija sa modulom sa strane mikrokontrolera obavlja se pomoću UART protokola. Pored pinova za RX i TX za UART komunikaciju ESP8266 modul sadrži pinove i za napajanje, masu, chip enable i reset. Preporučeni napon napajanja za ovaj modul je 3.3V. Resetovanje se vrši dovođenjem niskog naponskog nivoa na reset pin, a omogućenje dovođenjem visokog naponskon nivoa na chip enable pin. Postoje još i dodatna dva GPIO pina koji u našoj primjeni nisu od interesa. Datasheet ove komponente koji opisuje sve pinove, načine povezivanja i komunikaciju dat je na sledećem [linku](https://www.microchip.ua/wireless/esp01.pdf).

![slika2](https://www.robotbanao.com/cdn/shop/products/esp-01-esp8266-arduino-compatible-serial-esp01-wifi-wireless-transceiver-module-32482970173676.jpg?v=1634990558)

Da bismo omogućili programiranje mikrokontrolera ujedno sa njegovim radom i resetovanjem, MCLR pin mikrokontrolera povezujemo sa različitim kolima pomoću komponente prekidača sa dva stanja (_single pole double throw_). Datasheet ovog prekidača dat je na sledećem [linku](https://eu.mouser.com/datasheet/2/670/slw_1276864_4a_d-3240930.pdf).

![slika](https://www.cuidevices.com/products/image/getproductimage/694777?typecode=m)

Da bismo resetovali uredjaj koristimo jumper.()
Za potrebe projektovanja električne šeme koristili smo  3 kondenzatora od 100 nF i 1 kondenzator od 10 uF, kao i 3 otpornika od 10 kOhma, 2 otpornika od 4,7 kOhma i 1 otpornik od 330 Ohma.

![slika4](https://mifraelectronics.com/wp-content/uploads/2022/09/100nF-Ceramic-Capacitor.jpg)

![slika5](https://i.ebayimg.com/images/g/X18AAOSwsLBa8ncl/s-l1600.jpg)

Da bismo obezbjedili baterijsko napajanje mikrokontrolera koristili smo DC-DC konvertor kojeg smo projektovali pomoću LM317AT integrisanog kola.
Korištenje integrisanog kola iz familije LMxxx je neizbježno, jer za minimalnu cijenu dobijamo jako veliku efikasnost u radu i to predstavlja jedan od osnovnih razloga zašto smo se odlučili za ovo električno kolo.
Naime, LM317 predstavlja podesivi terminalni stabilizator uz mogućnost promjene izlaznog napona, što dalje znači da se njegovo korištenje može propagirati i u ostatku električne šeme uz male korekcije, sok se zadržava ista efikasnost.
Troterminalni stabilizator, u čiju grupu spada i onaj koji mi koristimo, imaju veoma male gubitke, te imaju veoma malu razliku izemdju ulaznog i izlaznog napopna.
Detaljniji opis i funkcionalnost date komponente opisana je u njenom [datasheet-u](https://www.ti.com/lit/ds/symlink/lm317a.pdf?ts=1705479286012&ref_url=https%253A%252F%252Fwww.mouser.it%252F).
![image](https://github.com/codeandrelax/2DSpaceMapping_A/assets/127949851/debfb308-fd72-48bc-be3c-96c31a744877)
