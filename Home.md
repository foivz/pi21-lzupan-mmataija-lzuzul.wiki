
# Aplikacija za rad hotela
## Informacije o projektu
Poslovanje hotela uvelike je otežano iz razloga što mnogi nemaju svoj sustav za rezervaciju soba, već za to koriste Booking.com. Cilj ove aplikacije je olakšavanje postupka rezervacije sobe od strane gosta i pregleda rezervacija od strane zaposlenika. 

**Članovi tima:**
* Lorena Župan 
* Lucija Žužul
* Marta Mataija

**Mentor: Zlatko Stapić**

## Opis aplikacijske domene

Ovaj projekt je usmjeren na izradu aplikacije koja će korisnicima olakšati rezervaciju, pregled, prijavu kvarova, postavljanje upita, i ostale aktivnosti povezane s hotelskim smještajem. Uz user-friendly korisničko sučelje korisnici će u svega nekoliko jednostavnih koraka moći pregledati i rezervirati hotelsku sobu. Ova aplikacija osmišljena je kako bi se olakšala komunikacija između zaposlenika i gosta. Za sada se većina transakcija odvija putem direktne komunikacije, međutim mi ćemo omogućiti online komunikaciju. Do sada se rezervacija soba za ovaj hotel vršila putem Booking.com, fizičkim ili telelfonskim putem. Mi želimo postići da se sve rezervacije odvijajaju putem online forme. Ukoliko rezervacija nije plaćena 7 dana unaprijed ona se briše. Najkasnije 7 dana prije dolaska moguće je platiti rezervaciju. Također, postoje iznimni slučajevi kada netko otkaže svoju rezervaciju te tada hotel nudi mogućnost last-minute ponude čije je troškove potrebno podmiriti odmah. Prilikom rezervacije sobe gostu dolazi email s podacima za rezervaciju, a jedan dan prije rezerviranog termina dobiva podsjetnik. Domena aplikacije obuhvaća sljedeće funkcionalnosti:

1. Prijava/odjava korisnika
2. Pregled soba
3. Rezervacija soba
4. Prijava/odjava gosta

### Prijava/odjava korisnika
Pri pokretanju aplikacije korisnik se može ulogirati kao administrator, zaposlenik ili gost. Kako bi se ulogirao kao administrator ili zaposlenik potrebno je unjeti prethodno dodjeljeno korisničko ime i lozinku, dok za prijavu kao gost nije potrebno unositi navedeno. 

### Pregled soba
Svi korisnici imaju mogućnost pregleda soba. Administrator može dodavati/uređivati slobodne sobe ovisno o potrebama hotela. Zaposlenik ima pregled nad sobama samo onoga hotela u kojem je zaposlen. Također, može kreirati i ispisivati izvješća o rezervacijama/stanju soba za odabrani vremenski period koji izvozi u PDF formatu. Gost ima mogućnost pregleda svih soba za odabrani vremenski period. Pri pregledu sobe gost ima mogućnost slanja upita hotelu putem forme.

### Rezervacija soba
Gostu je nakon pregleda sobe omogućena rezervacija iste. Pri rezervaciji dužan je ostaviti osobne podatke i kontakt (telefon i e-mail). Plaćanje rezervirane sobe mora biti provedeno najkasnije 7 dana prije termina rezervacije, dok je u iznimnim slučajevima moguće rezervirati last-minute ponudu koju je potrebno platiti odmah. U suprotnom se rezervacija otkazuje. Pri rezervaciji gost ima mogućnost slanja upita hotelu putem forme.

### Prijava/odjava gosta
Prilikom dolaska gosta u hotel, zaposlenik ga prijavljuje i po odlasku ga odjavljuje. Gost je također u mogućnosti ostaviti feedback tj. recenziju o svom boravku u hotelu. Tokom boravka u hotelu gost može prijaviti kvar putem forme. 

## Tehnologije i oprema
.NET (Visual Studio), GitHub, GitHub Classroom, TeamGant, Word, MSSQL, Draw.io, Visual Paradigm

## Sadržaj

[1. Projektna dokumentacija](https://github.com/foivz/pi21-lzupan-mmataija-lzuzul/wiki/Projektna-dokumentacija)

[2. Tehnička dokumentacija](https://github.com/foivz/pi21-lzupan-mmataija-lzuzul/wiki/Tehni%C4%8Dka-dokumentacija)