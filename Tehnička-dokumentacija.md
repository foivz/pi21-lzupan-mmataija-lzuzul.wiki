

## 1. Specifikacija korisničkih zahtjeva

### 1.1 Namjena dokumenta
Ovaj dokument prije svega daje uvid u samu implementaciju programskog rješenja. Također, namijenjen je članovima projektnog tima i naručitelju same aplikacije. Ovaj dokument sadržava sve funkcionalne i nefunkcionalne zahtjeve, detaljnu specifikaciju dizajna proizvoda te produkcijsku i razvojnu okolinu. Njime će se služiti programeri, dizajneri, analitičari i ostali stručni suradnici na ovom projektu.

### 1.2 Korisnici aplikacije
* Administrator - njegova uloga u aplikaciji je da može dodavati, uređivati, ažurirati slobodne sobe i dodavati, odnosno brisati zaposlenike. Predstavnik određenog hotela ima ulogu administratora u aplikaciji. 
* Zaposlenik - njegova uloga u aplikaciji je prijavljivanje i odjavljivanje gosta. Također, ima mogućnost pregleda soba i dobiva obavijesti o prijavama kvarova, upitima, recenzijama gosta i željenim terminima rezervacija. Zaposlenik potvrđuje ili odbija zahtjeve za rezervacijom te obrađuje prijave kvarova, upite i recenzije dobivene putem formi te kreira i ispisuje izvješća o rezervacijama/stanju soba u PDF formatu. 
* Gost - pregledava dostupne sobe za željeni termin rezervacije te šalje zahtjev za rezervacijom. Ima mogućnost slanja upita pri rezervaciji i putem formi može prijaviti kvar za vrijeme svog boravka te po odlasku ostaviti recenziju. 

_Svakoj ulozi dodijeljene su ovlasti uloge niže razine _

