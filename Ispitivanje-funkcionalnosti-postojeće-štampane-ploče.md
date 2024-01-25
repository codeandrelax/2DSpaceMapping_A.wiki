<p align="justify">
Postojeća štampana pločica dizajnirana je od strane kompanije Joy-It. Ova ploča prije svega služi kao drajver za DC motore našeg autonomnog vozila. U svrhu komunikacije sa ovom pločom koristi se I2C protokol. Pored toga što služi kao drajver za motore, može se koristiti za kontrolu drugih senzora i aktuatora. Za rad motora ova ploča generiše PWM, a rad se može kontrolisati slanjem odgovarajućih komandi I2C protokolom na adresu 0x70. Mogući načini rada prikazani su na sljedećoj slici.

</p>

![image](https://github.com/codeandrelax/2DSpaceMapping_A/assets/127949851/f048faef-7a2c-4aa7-9005-4ce195dd1553)

<p align="justify">
Ukoliko želimo proširiti funkcionalnosti sistema možemo iskoristiti ovu ploču i njene IO-EXPANDER pinove. IO-EXPANDER možemo kontrolisati sa I2C protokolom na adresi 0x38.
</p>

![image](https://github.com/codeandrelax/2DSpaceMapping_A/assets/127949851/1886eda7-6c2f-4991-91f8-284620e0c4c0)

<p align="justify">
Napajanje motora autonomnog vozila povezujemo na priključke postojeće ploče označene sa BAT u skladu sa naznačenom polarizacijom.
Motori se povezuju na priključke označene sa MOT_R i MOT_L.
</p>

![image](https://github.com/codeandrelax/2DSpaceMapping_A/assets/127949851/6c48eeee-2de6-4812-89e0-a4270f095e95)

Detaljnije informacije o samoj ploči i njenim funkcionalnostima možemo naći na sljedećem [linku](https://joy-it.net/files/files/Produkte/MB-Joy-car/MB-Joy-Car-Manual.pdf).