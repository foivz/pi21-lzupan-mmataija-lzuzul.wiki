

## 1. Specifikacija korisničkih zahtjeva

### 1.1 Namjena dokumenta
Ovaj dokument prije svega daje uvid u samu implementaciju programskog rješenja. Također, namijenjen je članovima projektnog tima i naručitelju same aplikacije. Ovaj dokument sadržava sve funkcionalne i nefunkcionalne zahtjeve, detaljnu specifikaciju dizajna proizvoda te produkcijsku i razvojnu okolinu. Njime će se služiti programeri, dizajneri, analitičari i ostali stručni suradnici na ovom projektu.

### 1.2 Korisnici aplikacije
* Administrator - njegova uloga u aplikaciji je da može dodavati, uređivati, ažurirati slobodne sobe i dodavati, odnosno brisati zaposlenike. Predstavnik određenog hotela ima ulogu administratora u aplikaciji. 
* Zaposlenik - njegova uloga u aplikaciji je prijavljivanje i odjavljivanje gosta. Također, ima mogućnost pregleda soba i dobiva obavijesti o prijavama kvarova, upitima, recenzijama gosta i željenim terminima rezervacija. Zaposlenik potvrđuje ili odbija zahtjeve za rezervacijom te obrađuje prijave kvarova, upite i recenzije dobivene putem formi te kreira i ispisuje izvješća o rezervacijama/stanju soba u PDF formatu. 
* Gost - pregledava dostupne sobe za željeni termin rezervacije te šalje zahtjev za rezervacijom. Ima mogućnost slanja upita pri rezervaciji i putem formi može prijaviti kvar za vrijeme svog boravka te po odlasku ostaviti recenziju. 

_Svakoj ulozi dodijeljene su ovlasti uloge niže razine_

### 1.3 Funkcionalni zahtjevi
Oznaka | Naziv | Opis funkcionalnosti 
------ | ----- | -------------------- 
F01 | Početna | Prilikom pokretanja aplikacije otvara se stranica koja prikazuje najpopularnije hotele u okolici grada Rijeke. Gost s početne stranice može pristupiti formi pretrage soba te formama za rezervaciju te ukoliko želi rezervirati sobu pristupa formi za ostavljanje osobnih podataka. Također mu je dostupna forma za postavljanje upita. Zaposlenik s početne stranice može pristupiti formi pregleda soba te putem forme za prijavu/odjavu gosta može prijaviti gosta. Također, zaposlenik ima uvid u rezervacije soba. Također može izvesti popis rezervacija u PDF formatu, te zaprima obavijesti o formama o kvarovima, upitima i recenzijama koje je poslao zaposlenik. Ima mogućnost odgovaranja na navedene forme. Osim navedenog, zaposlenik može pristupiti formi vlastitog korisničkog računa na kojem ima mogućnost uređivanja osobnih informacija (slika profila, ime, prezime i sl.).  Administrator ima sve mogućnosti kao i uloge nižih razina te ima dodatnu mogućnost pristupa formi za dodavanje/brisanje soba u sustavu i za dodavanje/brisanje zaposlenika.
F02 | Prijava zaposlenika, admina ili gosta |Pri ulasku u aplikacaiju korisnik se može prijaviti kao zaposlenik unošenjem svog korisničkog imena i lozinke ili kao administrator. Gost ne mora unositi podatke za prijavu pri pristupanju aplikaciji.
F03 | Pregled soba |Gost pregledava sve sobe koje su dostupne za rezervaciju u hotelu u željenom terminu. Zaposlenik i admin također imaju pristup pregledu soba.
F04 | Rezervacija sobe |Ukoliko gostu odgovara soba koja je dostupna, rezervira ju na određeno vrijeme putem forme. Kako bi rezervacija mogla biti provedena gost upisuje osobne podatke te ostavlja kontakt (telefon i email).  
F05 | Prijava i odjava gosta |Pri dolasku gosta u hotel zaposlenik ga prijavljuje putem forme za prijavljivanje gosta, a po odlasku gosta iz hotela putem forme za odjavljivanje ga odjavljuje. 
F06 | Recenzija |Nakon boravka u hotelu gost ima mogućnost ocjenjivanja usluge te ostavljanja komentara putem forme.
F07 | Prijava kvara |Ukoliko gost za vrijeme boravka u hotelu primjeti ili prouzrokuje kvar, može ga prijaviti putem forme.
F07 | Dodavanje i brisanje zaposlenika | Administrator ima mogućnost dodavanja ili brisanja zaposlenika u hotelu.
F08 | Dodavanje i brisanje soba | Administrator ima mogućnost dodavanja ili brisanja hotelskih soba.
F09 | Obavijesti | Zaposlenik dobiva obavijesti o prijavi kvara, upitima, recenzijama gosta i željenoj rezervaciji. Kada zaposlenik potvrdi rezervaciju, gost dobiva obavijest o uspješnoj rezervaciji na email te također jedan dan prije rezerviranog termina dobiva podsjetnik. Sve obavijesti zaposlenicima i gostima dolaze putem Windows servisa. Kroz sustav će biti omogućeno instaliranje te pokretanje i gašenje windows servisa.
F10 | Upiti | Gost ima mogućnost slanja upita o smještaju putem forme. Na upite odgovara zaposlenik. 
F11 | Izvještaji | Zaposlenik kreira i ispisuje izvješća o rezervaciji/stanju soba za određeni vremenski period u obliku PDF formata.

### 1.4 Nefunkcionalni zahtjevi

Nefunkcionalni zahtjevi opisuju kakav će sustav biti i tiču samog sustava.  S obzirom da opisuju karakteristike koje sustav mora imati te izračunavaju ograničenja na funkcionalnost sustava trebaju biti potpuni i konzistentni. Ukoliko se ne ispune ti zahtjevi može doći do velike poteškoće jer se oni ne mogu zaobići te time su u većoj mjeri kritičniji od funkcionalnih zahtjeva. Nefunkcionalni zahtjevi su često u konfliktu s funkcionalnim zahtjevima.
1)	Iskoristivost je pojam koji se odnosi na ponovno korištenje određenih komponenti u programskom kodu što će rezultirati uštedom vremena, novca i rada. U aplikaciji uočavamo određene dijelove koda koji se koriste u više navrata te ih smještamo unutar funkcije/klase. U drugim dijelovima koda gdje će biti potrebni pozivat će se po potrebi kako ne bismo pisali isti kod nebrojeno puta.
2)	Dostupnost se definira kao svojstvo usluge aplikacije koja mora biti u svakom trenutku pristupačna pogotovo na svim Windows platformama. Ukoliko to nije zadovoljeno, isporučitelj se obvezuje da će pogreške biti ispravljene u što kraćem roku. 
3)	Performanse su mjerenja aplikacije prilikom odaziva  u različitim situacijama. Kod testiranja aplikacije uočavamo i mjerimo vrijeme potrebno za otvaranje pojedine forme, izvršavanje upita, sortiranje, filtriranje, pretraživanje, kreiranje i sl. Da bi aplikacija imala dobre performanse treba imati kratko vrijeme odziva na radnje korisnika i brzinu prilikom obrade podataka.
4)	Dizajn je vezan uz korisničko sučelje koje mora biti user-friendly kako bi se korisnicima omogućilo što lakše korištenje, tj. treba biti intuitivno i vrlo jednostavno. To se postiže jednostavnim, a opet modernim izgledom. Uz to, odabirom opcije Help ili pritiskom na tipku F1, korisnik može dobiti dodatne informacije o radu i korištenju aplikacije.
5)	Sigurnost se dijeli na privatnost i pristup. Privatnost je vezana uz privatnih podataka koje štiti lozinka, dok je pristup vezan uz uloge korisnika koji imaju definiran pristup elementima aplikacije.
6)	Održivost je pojam koji označava stupanj mijenjanja, poboljšavanja i održavanja sustava tijekom vremena. Stupanj iskoristivosti svih komponenata, struktura i čitljivost koda su bitni u budućim nadogradnjama i promjenama aplikacije koja se prilagođava napretku tehnologije kako bi što duže i češće bila korištena.

## 2. Specifikacija dizajna proizvoda

### 2.1 Namjena aplikacije
Aplikacija je namijenjena korisnicima koji će rezervirati smještaj u željenom hotelu te zaposlenicima koji će rezervacije lakše obrađivati tim putem.  Svrha same aplikacije je ubrzati proces rezervacije sobe te olakšati zaposlenicima uvid u rezervcije i samu organizaciju rada hotela. Uz user-friendly korisničko sučelje korisnici će u svega nekoliko jednostavnih koraka moći pregledati i rezervirati hotelsku sobu.

### 2.2 Namjena dokumenta
Ovaj dokument namjenjen je razradi svake od funkcionalnosti koje su prethodno navedene i koje aplikacija u svom radu mora zadovoljavati. Ovim dokumentom obuhvatit ćemo sve važne djelove koji se odnosne na funkcionalnost aplikacije kako bi kasnije bio koristan osobama koji će nastaviti razvoj programskog proizvoda (programerima, dizajnerima, itd.)

### 2.3 Opseg projekta
Ovaj programski proizvod sadržavat će sustav za upravljanje rezervacijama hotelskih soba. Sustav je osmišljen kako bi se olakšala komunikacija između zaposlenika i gosta. Sustav će koristiti centraliziranu, relacijsku bazu podataka. Nadamo se da će ovo user-friendly korisničko sučelje omogućiti korisnicima u svega nekoliko jednostavnih koraka pregled i rezervaciju hotelskih soba.

### 2.4 Pohrana podataka aplikacije
Kao što smo prethodno naveli da će sustav koristiti centraliziranu, relacijsku bazu podataka, u ovom odjeljku će biti prikazano koji podaci će sačinjavati bazu podataka. 

> Detalji o sobama :

Svaka od soba koja je prethodno dodana u sustav imat će definiranu Veličinu, Kapacitet, Sadržaja sobe, Sadržaj kupaonice, Napomene, Status, Parkiralište i Sliku.  

>Detalji o zaposlenicima :

Svaki od zaposlenika bit će evidentiran u bazi podataka. Identifikacijski podaci koji će opisivati svakog zaposlenika su: Ime, Prezime, OIB, Datum rođenja, Email adresa, Adresa, Korisničko ime, Slika profila [opcionalno], IBAN, Telefon.

>Detalji o gostima :

Svaki gost bit će evidentiran u bazi podataka nakon što unese svoje podatke pri rezervaciji. Identifikacijski podaci koji će opisivati svakog gosta su: Ime, Prezime, OIB, Email adresa, Adresa, Državljanstvo, Nalaz COVID-19 testa, Datum rođenja, Telefon, IBAN.

>Detalji o rezervacijama :

Svaka od rezervacija bit će zabilježena u bazu podataka kako bi kasnije mogla biti korištena prilikom raznih evidencija (izvještaji, popis rezervacija pojedinog korisnika). Podaci koji će biti evidentirani za svaku rezervaciju su: Identifikacijski broj, Broj sobe, Datum rezervacije, Datum dolaska, Datum odlaska, Gost, Plaćeno, Cijena.

>Detalji o recenzijama :

Svaka od recenzija bit će zabilježena u bazu podataka kako bi kasnije mogla biti korištena prilikom raznih evidencija. Podaci koji će biti evidentirani za svaku recenziju su: Identifikacijski broj, Broj sobe, Datum recenzije, Vrijeme recenzije, Gost, Ocjena, Opis.

>Detalji o prijavama kvara :

Svaka prijava kvara bit će zabilježena u bazu podataka kako bi kasnije mogla biti korištena prilikom raznih evidencija. Podaci koji će biti evidentirani za svaku prijavu kvara su: Identifikacijski broj, Broj sobe, Datum prijave kvara, Vrijeme prijave kvara, Gost, Opis, Popravljeno.

### 2.5 Arhitektura sustava

Dizajn i unutarnja logika komponenata bit će prikazana od visoke razine apstrakcije prema nižoj razini apstrakcije. Na sljedećoj slici prikazan je dijagram visoke razine apstrakcije čija je namjena prikaz arhitekturu zahtjevanog sustava. Korisnik putem računala pristupa aplikaciji za rezervaciju soba u hotelu koja koristi MS SQL Server i Web servise. Preduvjet je uspostavljena stabilna internetska veza.

![Arhitektura sustava](https://github.com/foivz/pi21-lzupan-mmataija-lzuzul/blob/master/ArhitekturaSustava.vpd.png?raw=true)

### 2.6 Korištenje aplikacije

Na temelju funkcionalnih zahtjeva navedenih u _Specifikaciji korisničkih zahtjeva_ za svaku od uloga u aplikaciji izrađeni su dijagrami slučajeva.

**2.6.1 Korištenje aplikacije - gost**

U nastavku će biti prikazan i opisan slučaj korištenja sustava od strane učesnika u ulozi gosta.

Dijagram prikazuje slučajeve korištenja _gosta_. Prva mogućnost koju gost ima je pregled sobe. Pri pregledu sobe može vidjeti detalje sobe. Druga mogućnosti koju ima je rezervacija sobe. Pri rezervaciji sobe ima mogućnost postavljanja upita. Treća mogućnost koju ima je boravak u sobi. Za vrijeme boravka u sobi može prijaviti eventualne kvarove te po prestanku boravka u sobi ima mogućnost ostaviti recenziju. Podaci koje gost unese spremaju se u bazu podataka. 


![Gost korištenje aplikacije](https://github.com/foivz/pi21-lzupan-mmataija-lzuzul/blob/master/Korisnik.PNG?raw=true)

**2.6.2 Korištenje aplikacije - zaposlenik**

Dijagram prikazuje slučaje korištenja _zaposlenika_. Prva mogućnost koju zaposlenik ima je prijava u sustav sa svojim korisničkim imenom i lozinkom. Druga mogućnost je prijava gosta pri čemu također dobiva informacije o upitima koje je gost postavio prilikom rezervacije sobe te unosi podatke o gostu u sustav. Treća mogućnost je odjava gosta po napuštanju hotela. Četvrta mogućnost je prihvaćanje ili odbijanje zahtjeva za rezervaciju kojeg je uputio gost. Peta mogućnost koju zaposlenik ima je pregled soba. Pri pregledu soba zaposlenik dobiva obavijesti o revemzijama, upitima, prijavama kvaroba te željenim rezervacijama. Na temelju zaprimljenih obavijesti može kreirati izvješća u obliku PDF-a. Također, zaposlenik nasljeđuje sve mogućnosti koje ima gost. Zaposlenik podatke o sobama pregledava iz baze podataka.

![Zaposlenik korištenje aplikacije](https://github.com/foivz/pi21-lzupan-mmataija-lzuzul/blob/master/Screenshot_1.png?raw=true)

**2.6.3 Korištenje aplikacije - administrator**

Dijagram prikazuje slučaje korištenja _administratora_. Prva mogućnost koju administrator ima je prijava u sustav sa svojim korisničkim imenom i lozinkom. Druga mogućnost je pregled zaposlenika. Pri pregledu zaposlenika ima mogućnost dodavanja i brisanja zaposlenika u slučaju zapošljavanja novih, odnosno otpuštanja starih. Treća mogućnost koju administrator ima je pregled soba. Pri pregledu soba može dodavati nove sobe ukoliko se kapacitet hotela poveća ili brisati sobe ukoliko se one prenamijene. Također može uređivati i ažurirati već kreirane sobe. Također, administrator nasljeđuje sve mogućnosti koje imaju zaposlenik i gost. Podaci o zaposlenicima i podaci o sobama koje administrator pregledava/kreira i ažurira spremaju se u bazu podataka.

![Administrator korištenje aplikacije](https://github.com/foivz/pi21-lzupan-mmataija-lzuzul/blob/master/Administrator.PNG?raw=true)

**2.6.4 Korištenje aplikacije - zajednički slučaj**

Dijagram prikazuje zajedničke slučajeve korištenja svih korisnika, odnosno administratora, zaposlenika i gosta. Kako smo za sve navedene korisnike prethodno opisali dijagram slučajeva,kod zajedničkog je potrebno naglasiti da administrator, uz svoje mogućnosti, ima mogućnosti zaposlenika i gosta. 

![Zajednički slučaj korištenja](https://github.com/foivz/pi21-lzupan-mmataija-lzuzul/blob/master/Administrator.PNG?raw=true)

## 2.7 Detaljna specifikacija 

### 2.7.1 Dodavanje/pregled hotela

**Dijagram klasa - Dodavanje/pregled hotela**

![Dodavanje/pregled hotela](https://github.com/foivz/pi21-lzupan-mmataija-lzuzul/blob/master/dodavanje_i_pregled_hotela.vpd.png?raw=true)

**Forma - Dodavanje hotela**

![DodavanjeHotela](https://github.com/foivz/pi21-lzupan-mmataija-lzuzul/blob/master/DodavanjeHotela.PNG?raw=true) 

**Forma - Pregled hotela**

![PregledHotela]( https://raw.githubusercontent.com/foivz/pi21-lzupan-mmataija-lzuzul/master/PopisHotela.PNG)

**Dijagram aktivnosti - Dodavanje/ažuriranje i brisanje hotela**

![dodavanje_hotela](https://github.com/foivz/pi21-lzupan-mmataija-lzuzul/blob/master/aktivnost_Dodavanje%20novog%20hotela.png?raw=true)

Ovaj dijagram aktivnosti prikazuje dodavanje novog hotela u sustav. Administratoru se otvara forma za popunjavanje podataka o novom hotelu.  Korisnik zatim unosi OIB novog hotela, naziv, telefon, adresu, e-mail i kapacitet te nakon ispune svih podataka klikne na gumb Dodaj hotel. Zatim sustav provjerava postoji li već hotel. Ukoliko postoji sustav javlja poruku greške, u suprotnom unosi se novi hotel.

![azuriranje i brisanje hotela](https://github.com/foivz/pi21-lzupan-mmataija-lzuzul/blob/master/aktivnost_azuriranje_i_brisanje_hotela.vpd.png?raw=true)

Ovaj dijagram aktivnosti prikazuje ažuriranje i brisanje hotela. Administrator odnosno zaposlenik mogu brisati/ažurirati hotel. Otvara se forma za Pregled hotela. Korisnik odabire hotel i klikne na gumb "Ažuriraj" ili "Obriši". Ukoliko korisnik klikne na "Obriši" otvara se pop-up prozor koji korisnika pita želi li obrisati hotel. Ako korisnik odabere "Da" hotel se briše iz baze, u suprotnom ga vraća na "Pregled hotela". Ako korisnik odabere "Ažuriraj hotel" otvara se forma za ažuriranje gdje su prikazani svi podaci koje korisnik može uređivati. Na kraju kada klikne "Postavi" unesene promjene se spremaju i time završava ova aktivnost.

**Dijagram slijeda - Dodavanje/pregled hotela**

Dijagram slijeda prikazuje administratorov slijed dodavanja novog hotela ili pregled već postojećeg. Kod dolaska na formu PregledHotela klikom na gumb "Dodaj Hotel" otvara se forma DodajHtoel koja dohvaća podatke iz repozitorija te se provjeravaju podaci. Zatim se spaja na bazu podataka te se iz nje dohvaćaju podaci, kada više nije potrebno dohvaćati podatke odspaja se s baze podataka. Po završetku se administratoru prikazuje poruka o uspješnom dodavanju hotela ili poruka pogreške u slučaju da je došlo do iste. 

![dodavanje/pregled hotela](https://github.com/foivz/pi21-lzupan-mmataija-lzuzul/blob/master/pregled_dodavanje%20hotela.vpd.png?raw=true)

### 2.7.2 Dodavanje/pregled/brisanje/ažuriranje sobe

**Dijagram klasa - Dodavanje/pregled/brisanje/ažuriranje sobe**

![Dodavanje/pregled/brisanje/azuriranje/rezervacija sobe](https://github.com/foivz/pi21-lzupan-mmataija-lzuzul/blob/master/dodavanje_pregled_brisanje_azuriranje_rezervacija%20sobe..vpd.png?raw=true)

**Forma - Dodavanje sobe**

![FormaDodavanjeSobe](https://github.com/foivz/pi21-lzupan-mmataija-lzuzul/blob/master/DodajSobu.PNG?raw=true)

**Forma - Pregled sobe**

![PregledSoba](https://github.com/foivz/pi21-lzupan-mmataija-lzuzul/blob/master/PregledSoba.PNG?raw=true)

**Dijagram aktivnosti - Dodavanje/ ažuriranje i brisanje sobe**

![dodavanje_nove_sobe](https://github.com/foivz/pi21-lzupan-mmataija-lzuzul/blob/master/aktivnost_dodavanje_nove_sobe.vpd.png?raw=true)

Sljedeći dijagram aktivnosti prikazuje dodavanje nove sobe u sustav. Sobu u sustav može dodavati administrator ili zaposlenik. Otvara forma za unos podataka nove sobe. Korisnik zatim unosi broj sobe, OIB hotela kojemu pripada soba, veličina, kapacitet, sadržaj same sobe te sadržaj pripadajuće kupaonice, napomena, status, parkiralište i postavlja se slika sobe. Nakon ispune svih podataka klikne na gumb Dodaj sobu. Zatim se provjerava postoji li već u sustavu tava soba. Ako postoji sustav javlja poruku greške, inače unosi se nova soba u bazu.


![ažuriranje i brisanje sobe](https://github.com/foivz/pi21-lzupan-mmataija-lzuzul/blob/master/aktivnost_azuriranje_i_brisanje_sobe.vpd.png?raw=true)


Ovaj dijagram aktivnosti prikazuje ažuriranje i brisanje sobe. Administrator odnosno zaposlenik mogu brisati/ažurirati sobe. Otvara se forma za Pregled soba. Korisnik odabire sobu i klikne na gumb "Ažuriraj" ili "Obriši". Ukoliko korisnik klikne na "Obriši" otvara se pop-up prozor koji korisnika pita želi li obrisati sobu. Ako korisnik odabere "Da" soba se briše iz baze, u suprotnom ga vraća na "Pregled sobe". Ako korisnik odabere "Ažuriraj sobu" otvara se forma za ažuriranje gdje su prikazani svi podaci koje korisnik može uređivati. Na kraju kada klikne "Postavi" unesene promjene se spremaju i time završava ova aktivnost.




### 2.7.3 Prijava

**Dijagram klasa - Prijava**

![Prijava](https://github.com/foivz/pi21-lzupan-mmataija-lzuzul/blob/master/Prijava.vpd.png?raw=true)

**Forma - Prijava**

![PrijavaForma](https://github.com/foivz/pi21-lzupan-mmataija-lzuzul/blob/master/Prijava.PNG?raw=true)

**Forma - Zaboravljena lozinka**

![ZaboravljenaLozinkaForma](https://github.com/foivz/pi21-lzupan-mmataija-lzuzul/blob/master/ZaboravljenaLozinka.PNG?raw=true)

**Forma - Dodavanje zaposlenika**

![DodavanjeZaposlenikaForma](https://github.com/foivz/pi21-lzupan-mmataija-lzuzul/blob/master/DodavanjeZaposlenika.PNG?raw=truehttps://github.com/foivz/pi21-lzupan-mmataija-lzuzul/blob/master/DodavanjeZaposlenikahttps://github.com/foivz/pi21-lzupan-mmataija-lzuzul/blob/master/DodavanjeZaposlenika.PNG?raw=true.PNG?raw=true)

**Dijagram aktivnosti - Prijava i dodavanje zaposlenika**

![Prijava korisnika](https://github.com/foivz/pi21-lzupan-mmataija-lzuzul/blob/master/aktivnost_prijava.vpd.png?raw=true)

Prvi prikaz aktivnosti odnosi se na samu prijavu u aplikaciju. Korisniku se prikazuje forma za prijavu, u kojoj korisnik unosi svoje podatke, e-mail i lozinku, te klikne na gumb za prijavu. Ukoliko se uneseni podaci ne poklapaju, korisniku se prikazuje poruka o neuspješnoj prijavi te ponovno unosi podatke za prijavu sve dok se podaci nisu validni. Ukoliko je validacija podataka dobra korisniku se prikazuje poruka o uspješnoj prijavi te time završava aktivnost prijave. Zatimse otvara određena forma, ovisno o korisnikovoj ulozi (administrator ili zaposlenik).

![dodavanje_zaposlenika](https://github.com/foivz/pi21-lzupan-mmataija-lzuzul/blob/master/aktivnost_Dodavanje_zaposlenika.vpd.png?raw=true)

Ovaj dijagram aktivnosti prikazuje dodavanje novog zaposlenika u sustav. Samo administrator može dodavati novog zaposlenika. Otvara forma za popunjavanje podataka o novom hotelu.  Korisnik zatim unosi OIB novog zaposlenika, OIB hotela u kojem radi, id tipa zaposlenika kojemu pripada, ime, prezime, IBAN, datum rođenja, email, adresa, korisničko ime, odabranu sliku profila i telefon. Nakon ispune svih podataka klikne na gumb Dodaj zaposlenika. Zatim sustav provjerava postoji li već zaposlenik u sustavu. Ukoliko postoji sustav javlja poruku greške, u suprotnom unosi se novi zaposlenik.


**Dijagram slijeda - Prijava**

![DijagramSlijedaPrijava](https://github.com/foivz/pi21-lzupan-mmataija-lzuzul/blob/master/DijagramSlijedaPrijava.vpd.png?raw=true)

Na početku se zaposlenik/admin nalazi na Formi FormPocetnastranica, nakon toga klikne na Prijavi se. Zatim mu se otvara Forma FormPrijava, te unosi korisničko ime i lozinku te klikne na gumb prijavi se. Nakon toga slijedi provjera ispravnosti unesenih podataka. Ukoliko je zaposlenik/admin unio dobre podatke tada je autenticiran(odnosno, prijavljen u aplikaciju), inače se ispisuje pogreška.

### 2.7.4 Prikaz izvješća

**Dijagram klasa - Prikaz izvješća**

![Prikaz izvješća](https://github.com/foivz/pi21-lzupan-mmataija-lzuzul/blob/master/PrikazIzvjesca.vpd.png?raw=true)

**Dijagram aktivnosti - Prikaz i kreiranje izvješća**

![Prikaz izvještaja](https://github.com/foivz/pi21-lzupan-mmataija-lzuzul/blob/master/aktivnost_Pregled%20izvjestaja.vpd.png?raw=true)

Ovaj dijagram aktivnosti prikazuje pregled izvještaja. Otvara forma za pregled izvještaja. Zaposlenik zatim odabire izvještaje koje želi pregledati odnosno prikazati. Željeni izvještaji dohvaćaju se iz baze i prikazuju. 

![kreiranje izvještaja](https://github.com/foivz/pi21-lzupan-mmataija-lzuzul/blob/master/aktivnost_Kreiraj_izvjesce.vpd.png?raw=true)

Sljedeći dijagram aktivnosti prikazuje kreiranje izvještaja. Zaposlenik može kreirati izvještaje. Otvara forma za kreiranje izvještaja. Zaposlenik zatim odabire rezervacije i statuse soba koje želi pregledati odnosno prikazati. Dohvaćaju se podaci iz baze i kreira se izvještaj. 

**Dijagram slijeda - Prikaz izvješća**

![DijagramSlijedaZaposlenikKreiranjeIzvjesca](https://github.com/foivz/pi21-lzupan-mmataija-lzuzul/blob/master/DijagramSlijedaZaposlenkKreiranjeIzvjesca.vpd.png?raw=true)

Zaposlenik se nalazi na Formi FormPocetna, zatim odabire opciju PrikazIzvjesca. Zatim se otvara forma za prikaz izvješća. Objekt FormIzvjesce šalje sebi poruke DohvatiBrojeveSoba(TrenutniHotel), DohvatiRezervacijeSoba(dohvacenaSoba), DohvatiVremenskiPeriod(vremenskiPeriod), IzvjestajZaTajPeriod(dohvacenaSoba, vremenskiPeriod) i DodajUIzvjesce(IzvjestajZaTajPeriod) kako bi se generirao i prikazao izvještaj zaposleniku.

### 2.7.5 Rezervacija sobe

**Dijagram klasa - Rezervacija sobe**

![Rezervacija sobe](https://github.com/foivz/pi21-lzupan-mmataija-lzuzul/blob/master/rezervacijaSobe.vpd.png?raw=true)

**Forma - Rezervacija sobe**

![RezervacijaSobeForma](https://github.com/foivz/pi21-lzupan-mmataija-lzuzul/blob/master/RezervirajSobu.PNG?raw=true)

**Forma - Unos osobnih podataka**

![UnosOsobnihPodataka](https://github.com/foivz/pi21-lzupan-mmataija-lzuzul/blob/master/UnosOsobnihPodataka.PNG?raw=true)

**Dijagram aktivnosti - Rezervacija sobe**

![Rezervacija sobe](https://github.com/foivz/pi21-lzupan-mmataija-lzuzul/blob/master/aktivnost_RezervacijaSobe.vpd.png?raw=true)

Ovaj dijagram aktivnosti prikazuje rezervaciju sobe u hotelu. Sobu može rezervirati samo gost.  Otvara forma za unos podataka nove sobe. Korisnik zatim unosi broj sobe, svoj OIB, datum rezervacije, datum planiranog dolaska i odlaska te prilikom unosa prikaže mu se određena cijena usluge. Nakon ispune svih podataka korisnik klikne na gumb Rezerviraj. Korisnik može imati više rezervacija, ali se provjerava je li odabrana soba zauzeta. Ako je soba zauzeta sustav javlja poruku greške, inače se soba rezervira.


**Dijagram slijeda - Rezervacija sobe**

Dijagram slijeda prikazuje gostov slijed koraka za rezerviranje sobe. Kod dolaska na formu PregledSoba klikom na odabranu sobu i klikom na gumb "Rezerviraj sobu" dohvaća se selektirana soba te se otvara forma RezervirajSobu. Zatim gost unosi osobne podatke koji se šalju formi za unos osobnih podataka te se ti podaci vraćaju rezervaciji. Prilikom rezervacije također je potrebno dohvatiti rezervirane ležajeve kako ne bi došlo do dupliciranja, a to se dohvaća iz repozitorija. Na ekranu se tada prikazuje forma za rezervaciju sobu. Rezervacija se kreira putem forme za Rezervaciju, podaci o sobama se dohvaćaju iz repozitorija. Za dodavanje rezervacije sobe i azuriranje broja slobodnih soba potrebno je povezati se s bazom podataka, te se po zavrsetku odjaviti. Ukoliko nije došlo do pogrešaka, gostu se prikazuje poruka o uspješnoj rezervaciji sobe te se osvježavaju sobe. Ukoliko je došlo do pogreške prilikom rzeervacije sobe, gostu se prikazuje poruka o neuspješnoj rezervaciji sobe.

![Rezervacija sobe](https://github.com/foivz/pi21-lzupan-mmataija-lzuzul/blob/master/rezervacija%20sobe.png?raw=true)

### 2.7.6 Postavljanje upita

**Dijagram klasa - Postavljanje upita**

![Postavljanje upita](https://github.com/foivz/pi21-lzupan-mmataija-lzuzul/blob/master/upiti.png?raw=true)

**Forma - Postavljanje upita**

![PostaviUpitForma](https://github.com/foivz/pi21-lzupan-mmataija-lzuzul/blob/master/PostaviUpit.PNG?raw=true)

**Dijagram aktivnosti - Postavljanje upita**

![postavljanje upita](https://github.com/foivz/pi21-lzupan-mmataija-lzuzul/blob/master/AktivnostUpit.png?raw=true)

Ovaj dijagram aktivnosti prikazuje postavljenje upita. Gost može postavljati upite. Otvara se forma za postavljanje upita. Gost u pripadajući textbox postavlja upit. Zatim klikne na gumb Pošalji upit te se upit šalje zaposleniku. Time završava ova aktivnost.



### 2.7.7 Upravljanje korisničkim računom

**Dijagram klasa - Upravljanje korisničkim računom**

![Upravljanje korisničkim računom](https://github.com/foivz/pi21-lzupan-mmataija-lzuzul/blob/master/WhatsApp%20Image%202021-04-27%20at%2012.14.58.jpeg?raw=true)

**Forma - Upravljanje korisničkim računom**

![IzmjenaPodatakaTijekomUpravljanjaRacunomForma](https://github.com/foivz/pi21-lzupan-mmataija-lzuzul/blob/master/IzmjenaPodatakaZaposlenika.PNG?raw=true)

**Dijagram aktivnosti - Upravljanje korisničkim računom**

![upravljanje korisnickim racunom](https://github.com/foivz/pi21-lzupan-mmataija-lzuzul/blob/master/aktivnost_upravljanje_kor_racuna.png?raw=true)

Ovaj dijagram aktivnosti prikazuje upravljanje korisničkim računom. Otvara se forma korisnički račun te korisnik može birati hoće li mijenjati lozinku ili općenito podatke. Ukoliko odabere promijeni lozinku, otvara se nova forma za postavljanje lozinke te kada upiše novu lozinku i klikne na gumb Postavi postavljena je nova lozinka. Ako korisnik još želi mijenjati druge podatke, npr. adresu, telefon itd. upisuje u texbox nove podatke te kada klikne na gumb Spremi promjene novi podaci se pohranjuju u bazu podataka. Zatvara se forma i time je završila ova aktivnost.




## 2.8 ERA model

U nastavku je prikazan ERA model za "Hotel Reservation" napravljen u draw.io.

![Era_model](https://github.com/foivz/pi21-lzupan-mmataija-lzuzul/blob/master/era_model1%20(2).png?raw=true)

Ovaj ERA model sastoji se od 12 tablica, a to su: Gost, Recenzija, Rezervacija, Soba, Upit, Izvješća, Prijava kvara, Popravio kvar, Zaposlenik, Tip zaposlenika, Hotel i Izvješće sadrži. Tablica Zaposlenik sastoji se od osnovnih informacija koje opisuju samog zaposlenika: OIB_zaposlenika, ime, prezime, IBAN, datum_rodjenja, e-mail, adresa, korisnicko_ime, slika_profila i telefon. Svaki zaposlenik pripada jednom tipu zaposlenika kojeg predstavlja tablica Tip zaposlenika. Zaposlenik može raditi u samo jednom hotelu. Tablica Hotel se sastoji od ovih atributa: OIB_hotel, IBAN, naziv_hotela, telefon, adresa, e-mail i kapacitet. U hotelu radi najmanje jedan zaposlenik, odnosno može sadržavati više zaposlenika. Tablica Izvješća sadrži: id_izvjesce, OIB_zaposlenika (koji je izradio izvješće), vrijeme_od i vrijeme_do. Izvješća su s rezervacijama povezana s pomoćnom tablicom koja sadrži njihove primarne ključeve (rezervacija_id, id_izvjesce) i vrijeme_kreiranja. Rezervacija sadrži id_rezervacija, broj_sobe, OIB_gosta, datum_rezervacije, datum_dolaska, datum_odlaska, placeno i cijenu. Ona je povezana s tablicama Soba (može imati 0 ili više rezervacija), Gost (može imati jednu ili više rezervacija) i Izvješće sadrži. Tablica Gost sadrži atribute: OIB_gosta i ostale opisne atribute. Prije rezervacije gost može postavljati upite, a za to služi tablica Upiti (ona sadrži opis upita i datum i vrijeme postavljanja upita).
Tijekom svog boravka može prijavljivati kvarove, za to nam služi tablica Prijava kvara.  Po odlasku iz hotela može ostaviti recenziju, a to je vidljivo u tablici Recenzija. Zaposlenik može popravljati kvarove, koje je zaprimio putem forme za prijavu kvara čiji se podaci spremaju u tablicu Prijava kvara. Tablica Soba ima primarni ključ broj_sobe, povezana je s tablicom Prijava kvara. Soba je povezana s tablicama Hotel i Rezervacija.

### 2.8.1 ERA model (Gost ispunjavanje formi)

Na ERA modelu prikazane su četiri bijele tablice koje su osnovne tablice za funkcionalnost ispunjavanja formi koju ima gost. To su tablice: Recenzija, Upiti, Prijava kvara i Gost. Tablice označene ljubičastom bojom su pomoćne tablice bez kojih ERA model ne bi bio smislen. Te tablice su: Rezervacija, Soba, Hotel, Zaposlenik, Tip zaposlenika i Popravio kvar. Tablica Rezervacija potrebna nam je jer je povezana s tablicom Soba, dok je Soba povezana s Hotelom. Hotel je povezan sa Zaposlenikom. Tablica Tip zaposlenika potrebna nam je da bismo znali o kojem je zaposleniku riječ. Tablica Popravio kvar čini vezu prema tablici Prijava kvara, odnosno u toj tablici gost prijavljuje kvar. 

![Era_model_gost](https://github.com/foivz/pi21-lzupan-mmataija-lzuzul/blob/master/era_model_gost_forme.png?raw=true)

### 2.8.2 ERA model (Zaposlenik-kreiranje izvješća)

Na ERA modelu prikazane su četiri bijele tablice koje su osnovne tablice za funkcionalnost kreiranja izvješća koju ima zaposlenik. To su tablice: Rezervacija, Izvješće sadrži, Izvješća i Zaposlenik. Tablice označene ljubičastom bojom su pomoćne tablice bez kojih ERA model ne bi bio smislen. Te tablice su: Gost, Soba, Hotel i Tip zaposlenika. Tablica Rezervacija potrebna nam je jer je povezana s tablicom Soba, dok je Soba povezana s Hotelom. Hotel je povezan sa Zaposlenikom. Tablica Tip zaposlenika potrebna nam je da bismo znali o kojem je zaposleniku riječ. Tablica Gost povezana je s Rezervacijom jer Gost može rezervirati Sobu. Zaposlenik kreira izvješća uz pomoć tablica Izvješća i Izvješće sadrži, dok to radi na temelju tablice Rezervacija.

![Zaposlenik-kreiranje kvara](https://github.com/foivz/pi21-lzupan-mmataija-lzuzul/blob/master/era_model_kreiranje_izvjesca.png?raw=true)

### 2.8.3 ERA model (Gost-rezerviranje sobe)

Na ERA modelu prikazane su četiri bijele tablice koje su osnovne tablice za funkcionalnost rezervacije sobe koju ima gost. To su tablice: Gost, Rezervacija, Soba i Hotel . Tablice označene ljubičastom bojom su pomoćne tablice bez kojih ERA model ne bi bio smislen. Te tablice su: Zaposlenik i Tip zaposlenika. Tablica Rezervacija potrebna nam je jer je povezana s tablicom Soba, dok je Soba povezana s Hotelom. Hotel je povezan sa Zaposlenikom. Tablica Tip zaposlenika potrebna nam je da bismo znali o kojem je zaposleniku riječ. Tablica Gost povezana je s Rezervacijom jer Gost može rezervirati Sobu. 

![Gost_rezervacija]( https://github.com/foivz/pi21-lzupan-mmataija-lzuzul/blob/master/era_model_rezervacije.png?raw=true)

### 2.8.4 ERA model (Zaposlenik-popravljanje kvara)

Na ERA modelu prikazane su četiri bijele tablice koje su osnovne tablice za funkcionalnost popravljanja kvara koju ima zaposlenik. To su tablice: Gost, Prijava kvara, Popravio kvar i Zaposlenik. Tablice označene ljubičastom bojom su pomoćne tablice bez kojih ERA model ne bi bio smislen. Te tablice su: Rezervacija, Soba, Hotel i Tip zaposlenika. Tablica Rezervacija potrebna nam je jer je povezana s tablicom Soba, dok je Soba povezana s Hotelom. Hotel je povezan sa Zaposlenikom. Tablica Tip zaposlenika potrebna nam je da bismo znali o kojem je zaposleniku riječ. Tablica Gost povezana je s Rezervacijom jer Gost može rezervirati Sobu. Gost je, također, povezan s tablicom Prijava kvara kako bi mogao prijaviti kvar. Zaposlenik popravlja kvar pomoću tablice Popravio kvar, dok mora postojati veza između tablica Popravi kvar i Prijava kvara kako bi bilo vidljivo o kojoj je sobi riječ. 

![Zaposlenici _popravak_kvara]( https://github.com/foivz/pi21-lzupan-mmataija-lzuzul/blob/master/era_model_zaposlenik_popravak_kvara.png?raw=true)


