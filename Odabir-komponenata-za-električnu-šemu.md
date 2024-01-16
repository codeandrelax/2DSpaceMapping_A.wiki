Kao osnovnu komponentu koristili smo mikrokotroler PIC24FJ64GA002 iz familije mikrokontrolera PIC24FJ64GAxx.
Datasheet mikrokontrolera se nalazi na sljedećem [linku](https://pdf1.alldatasheet.com/datasheet-pdf/view/515094/MICROCHIP/PIC24FJ64GA002.html).

![slika1](https://assets.rs-online.com/f_auto,q_auto/70046339.jpg)

Komponenta koja služi za WiFi komunikaciju je ESP8266 WiFi modul. Ovaj modul se sastoji od WiFi antene, RF filtara i pojačavača koji omogućavaju bežičnu komunikaciju 802.11 b/g/n protokolom. Komunikacija sa modulom sa strane mikrokontrolera obavlja se pomoću UART protokola. Pored pinova za RX i TX za UART komunikaciju ESP8266 modul sadrži pinove i za napajanje, masu, chip enable i reset. Postoje još i GPIO pinovi koji u ovom trenutku nisu od interesa. Datasheet ove komponente koji opisuje sve pinove i načine povezivanja i komunikacije dat je na sledećem [linku](https://www.microchip.ua/wireless/esp01.pdf).

![slika2](https://www.robotbanao.com/cdn/shop/products/esp-01-esp8266-arduino-compatible-serial-esp01-wifi-wireless-transceiver-module-32482970173676.jpg?v=1634990558)

Da bismo omogućili programiranje mikrokontrolera ujedno sa njegovim radom i resetovanjem, MCLR pin mikrokontrolera povezujemo sa različitim kolima pomoću komponente prekidača sa dva stanja (_single pole double throw_). Datasheet ovog prekidača dat je na sledećem [linku ](https://eu.mouser.com/datasheet/2/670/slw_1276864_4a_d-3240930.pdf).

![slika3](https://mm.digikey.com/Volume0/opasdata/d220001/medias/images/5484/MFG_SLW-1276864-4A-D.jpg)

Da bismo resetovali uredjaj koristimo jumper.()
Za potrebe projektovanja električne šeme koristili smo  3 kondenzatora od 100 nF i 1 kondenzator od 10 uF, kao i 3 otpornika od 10 kOhma, 2 otpornika od 4,7 kOhma i 1 otpornik od 330 Ohma.

![slika4](https://mifraelectronics.com/wp-content/uploads/2022/09/100nF-Ceramic-Capacitor.jpg)

![slika5](https://i.ebayimg.com/images/g/X18AAOSwsLBa8ncl/s-l1600.jpg)
