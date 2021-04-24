

## 1. Specifikacija korisničkih zahtjeva

### 1.1 Namjena dokumenta
Ovaj dokument prije svega daje uvid u samu implementaciju programskog rješenja. Također, namijenjen je članovima projektnog tima i naručitelju same aplikacije. Ovaj dokument sadržava sve funkcionalne i nefunkcionalne zahtjeve, detaljnu specifikaciju dizajna proizvoda te produkcijsku i razvojnu okolinu. Njime će se služiti programeri, dizajneri, analitičari i ostali stručni suradnici na ovom projektu.

### 1.2 Korisnici aplikacije
* Administrator - njegova uloga u aplikaciji je da može dodavati, uređivati, ažurirati slobodne sobe i dodavati, odnosno brisati zaposlenike. Predstavnik određenog hotela ima ulogu administratora u aplikaciji. 
* Zaposlenik - njegova uloga u aplikaciji je prijavljivanje i odjavljivanje gosta. Također, ima mogućnost pregleda soba i dobiva obavijesti o prijavama kvarova, upitima, recenzijama gosta i željenim terminima rezervacija. Zaposlenik potvrđuje ili odbija zahtjeve za rezervacijom te obrađuje prijave kvarova, upite i recenzije dobivene putem formi te kreira i ispisuje izvješća o rezervacijama/stanju soba u PDF formatu. 
* Gost - pregledava dostupne sobe za željeni termin rezervacije te šalje zahtjev za rezervacijom. Ima mogućnost slanja upita pri rezervaciji i putem formi može prijaviti kvar za vrijeme svog boravka te po odlasku ostaviti recenziju. 

_Svakoj ulozi dodijeljene su ovlasti uloge niže razine _

### 1.3 Funkcionalni zahtjevi
Oznaka | Naziv | Opis funkcionalnosti 
------ | ----- | -------------------- 
F01 | Početna | Prilikom pokretanja aplikacije otvara se stranica koja prikazuje najpopularnije hotele u okolici grada Rijeke. Gost s početne stranice može pristupiti formi pretrage soba te formama za rezervaciju te ukoliko želi rezervirati sobu pristupa formi za ostavljanje osobnih podataka. Također mu je dostupna forma za postavljanje upita. Zaposlenik s početne stranice može pristupiti formi pregleda soba te putem forme za prijavu/odjavu gosta može prijaviti gosta. Također, zaposlenik ima uvid u rezervacije soba. Također može izvesti popis rezervacija u PDF formatu, te zaprima obavijesti o formama o kvarovima, upitima i recenzijama koje je poslao zaposlenik. Ima mogućnost odgovaranja na navedene forme. Osim navedenog, zaposlenik može pristupiti formi vlastitog korisničkog računa na kojem ima mogućnost uređivanja osobnih informacija (slika profila, ime, prezime i sl.).  Administrator ima sve mogućnosti kao i uloge nižih razine te ima dodatnu mogućnost pristupa formi za dodavanje/brisanje soba u sustavu. Administrator ima sve mogućnosti kao i uloge nižih razina uz mogućnost pristupa formi na kojoj ima uvid u listu korisničkih računa kojima zatim može dodijeliti ulogu moderatora. Owner je vrhovna uloga u aplikaciji koja ima sve mogućnosti kao i uloge nižih razine te ima dodatnu mogućnost pristupa formi za pregled zahtjeva.
F01 | Prijava zaposlenika, admina ili gosta |Prije korištenja aplikacije korisnik se treba prijaviti kao zaposlenik, admin ili pristupiti kao gost.
F02 | Pregled soba |Gost pregledava sve sobe koje su dostupne za rezervaciju u hotelu u željenom terminu. Zaposlenik i admin također imaju pristup pregledu soba.
F03 | Rezervacija sobe |Ukoliko gostu odgovara soba koja je dostupna, rezervira ju na određeno vrijeme.
F04 | Prijava i odjava gosta |Kada gost dođe u hotel, zaposlenik ga prijavljuje i po odlasku ga odjavljuje.
F05 | Recenzija |Nakon boravka u hotelu gost ima mogućnost ocjenjivanja usluge te ostavljanja komentara.
F06 | Prijava kvara |Ukoliko gost za vrijeme boravka u hotelu primjeti kvar, može ga prijaviti putem forme.
F07 | Dodavanje i brisanje zaposlenika | Admin ima mogućnost dodavanja ili brisanja zaposlenika.
F08 | Obavijesti | Zaposlenik dobiva obavijesti o prijavi kvara, upitima, recenzijama gosta i željenoj rezervaciji. Kada zaposlenik potvrdi rezervaciju, gost dobiva obavijest o uspješnoj rezervaciji.
F09 | Upiti | Gost ima mogućnost slanja upita o smještaju. Na upite odgovara zaposlenik.