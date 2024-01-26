Da bismo povezali našu upravljačku ploču sa već postojećom štampanom pločom morali smo da kreiramo ivični konektor (_Edge Connector_). Ovaj konektor sastoji se od 25 pristupnih pinova koji služe da povežu vanjsku upravljačku ploču sa postojećom i da obezbjede kontrolu njenog rada. Prvi korak ka kreiranju ovog konektora je bio pronalazak datasheet-ova i tehničke specifikacije mehaničkih dijelova i dimenzija samog konektora. Dimenzije koje su korištene pri izradi su date na sljedećim slikama.

![konn](https://github.com/codeandrelax/2DSpaceMapping_A/assets/117661784/7b6bd5fc-ccd5-4350-9759-27fc081415a0)

Sa slike vidimo da trake našeg ivičnog konektora moraju imati centralni razmak od 1.27 mm i da moraju biti debljine bar 0.8 mm. S obzirom da smo ivični konektor kreirali po uzoru na micro:bit upravljačku ploču, onda smo se bazirali i na mehaničkim specifikacijama i dimenzijama koje su date za njega i koje su prikazane na sljedećoj slici.

![dim](https://github.com/codeandrelax/2DSpaceMapping_A/assets/117661784/3a8b3912-a849-4d96-8b2a-88e04dda6416)

Uzimajući u obzir prethodne dvije specifikacije, kreirali smo otisak koji odgovara našem ivičnom konektoru i koji je prikazan na sljedećoj slici.

![footprint](https://github.com/codeandrelax/2DSpaceMapping_A/assets/117661784/243a1675-bbca-4f23-a8bb-1b87363cb647)

![3Dmodel](https://github.com/codeandrelax/2DSpaceMapping_A/assets/117661784/4218e627-5622-42b0-83cc-da87d3429f9f)

Nakon kreiranja otiska, morali smo da kreiramo i simbol koji će da odgovara datom otisku i koji ćemo da dodamo u glavnu šemu projekta. Ovaj simbol je prikazan na sljedećoj slici.

![simbol](https://github.com/codeandrelax/2DSpaceMapping_A/assets/117661784/ae8d12e6-42ac-466b-b93b-145c719703ed)

Kao što vidimo na slici, dosta pinova simbola je označeno kao _unconnected_ iz razloga što u našem projektu neće imati ulogu. Ono što nam je od značaja jesu pinovi mase i napajanja koje možemo iskoristiti za napajanje naše upravljačke ploče, kao i pinovi za I2C komunikaciju koji će nam omogućiti upravljanje motorima.