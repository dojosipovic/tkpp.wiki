# Sistemsko testiranje
## 1. Uvod
### Svrha
### Opseg
### Dionici
## 2. Pristup
### Koraci provedbe
### Raspored testiranja
### Testno okruženje
### Alati i tehnologije
### Metrike
### Izvještavanje
### Testni tim
### Kriteriji uspjeha
## 3. Testovi
||Scenarij|
|---|---|
|Naslov| ... |
|Svrha| ... |
|Preduvjeti| ... |
||Testni slučajevi|
|ID| S01_C01 |
|Opis| ... |
|Popis testnih koraka| 1. abc <br> 2.def |
|Očekivani rezultat| ... |
|Stvarni rezultat| ... |
|Status| Pao/prošao |

|S01|Scenarij 1|
|---|---|
|Naslov| Upravljanje korisničkim računom |
|Svrha| Osigurati da se postojeći korisnik može prijaviti u aplikaciju i da može promijeniti svoju lozinku ako za time ima potrebe. |
|Preduvjeti| Za prijavu u aplikaciju korisnik mora biti prethodno registriran. Za promijenu lozinke korisnik mora biti prijavljen u aplikaciju i mora se nalaziti na profilu. |
||Testni slučajevi|
|ID| S01_C01 |
|Opis| Prijava korisnika u aplikaciju |
|Preduvjeti| 1. Korisnik je registriran <br> 2. Korisnik se nalazi na zaslonu za prijavu u aplikaciju|
|Popis testnih koraka| 1. Korisnik ispunjava polje za unos korisničkog imena <br> 2. Korisnik ispunjava polje za unos lozinke <br> 3. Korisnik pritisne na gumb "PRIJAVI SE"|
|Očekivani rezultat| 1. Korisnik je unio točne podatke za prijavu <br> 2. Korisnik je ušao u aplikaciju |
|Stvarni rezultat| Korisnik se uspješno prijavio u aplikaciju |
|Status| Prošao |
|ID| S01_C02 |
|Opis| Promjena lozinke korisnika |
|Popis testnih koraka| 1. Korisnik je prijavljen u aplikaciju <br> 2. Korisnik se nalazi na glavnoj formi <br> 3. Korisnik pritisne na gumb "Profil" <br> Korisnik se nalazi na formi profil <br> 4. Korisnik mijenja lozinku tako što u prvo polje unosi staru lozinku <br> 5. U drugo polje korisnik unosi novu lozinku <br> 6. U treće polje korisnik ponovno unosi novu lozinku <br> 7. Korisnik pritisne na gumb "Spremi" |
|Očekivani rezultat| Korisnik je zamijenio postojeću lozinku sa novo kreiranom lozinkom |
|Stvarni rezultat| Korisnik je promijenio svoju staru lozinku |
|Status| Prošao |



|S0X|Scenarij X|
|---|---|
|Naslov| Filtriranje i pretraživanje događaja |
|Svrha| Prikazuju se događaji filtrirani prema zadanim kriterijima |
|Preduvjeti| Korisnik je prijavljen u sustav, nalazi se na glavnoj formi i ima pristup internetskoj vezi |
||**Testni slučajevi**|
|ID| S0X_C01 |
|Opis| Korisnik pritisne gumb "Pretraži" |
|Popis testnih koraka| 1. Korisnik NE unosi nikakve parametre <br> 2. U polje za datum bi se trebao nalaziti današnji datum <br> 3. Korisnik pristisne gumb "Pretraži" |
|Očekivani rezultat| Izlistani su svi događaji koji započinju na današnji datum ili kasnije |
|Stvarni rezultat| Prikazani su događaji filtrirani prema unešenom datumu |
|Status| Prošao |
|ID| S0X_C02 |
|Opis| Korisnik pretražuje događaj prema nazivu i datumu i vremenu |
|Popis testnih koraka| 1. Korisnik unosi pojam u tražilicu <br> 2. U polje za datum odabire od kojeg datuma želi vidjeti događaje <br> 3. U polje za vrijeme unosi vrijeme početka događaja <br> 4. Korisnik pristisne gumb "Pretraži" |
|Očekivani rezultat| Izlistani događaji započinju na današnji datum ili kasnije i sadrže ključni pojam u nazivu |
|Stvarni rezultat| Prikazani su događaji filtrirani prema unešenom datumu i nazivu |
|Status| Prošao |
|ID| S0X_C03 |
|Opis| Korisnik pretražuje događaj prema mjestu održavanja |
|Popis testnih koraka| 1. U polje za datum odabire od kojeg datuma želi vidjeti <br> 2. Korisnik upisuje pojam prema kojem se filtriraju događaji <br> 3. Korisnik pristisne gumb "Pretraži" <br> 4. Korisnik odabire mjesto održavanja u padajućem izborniku |
|Očekivani rezultat| Izlistani događaji započinju na današnji datum ili kasnije i sadrže ključni pojam u nazivu te imaju odabrano mjesto održavanja |
|Stvarni rezultat| Prikazani su događaji filtrirani prema unešenom datumu, nazivu i mjestu održavanja |
|Status| Prošao |
|ID| S0X_C04 |
|Opis| Osvježavanje događaja |
|Popis testnih koraka| 1. Korisnik filtrira događaja po svojoj volji <br> 2. Korisnik pritisne gumb "Osvježi" |
|Očekivani rezultat| Kriteriji filtriranja se zanemaruju i pokazuju se svi događaji u sustavu |
|Stvarni rezultat| Prikazani su svi događaji u sustavu |
|Status| Prošao |

|S0X|Scenarij X|
|---|---|
|Naslov| Izmjena podataka događaja |
|Svrha| Osigurati pravilnu izmjenu podataka događaja |
|Preduvjeti| Korisnik je prijavljen u sustav, nalazi se na glavnoj formi i ima pristup internetskoj vezi |
||**Testni slučajevi**|
|ID| S0X_C01 |
|Opis| Korisnik nije administrator |
|Popis testnih koraka| 1. Korisnik ne može kliknuti na gumb "Izmijeni podatke" |
|Očekivani rezultat| Korisnik ne može vidjeti gumb "Izmjeni podatke" |
|Stvarni rezultat| Korisniku nije prikazan gumb "Izmjeni podatke" |
|Status| Prošao |
|ID| S0X_C02 |
|Opis| Nije odabran događaj |
|Popis testnih koraka| 1. Filtrirati događaje da se ne prikazuje niti jedan <br> 2. Kliknuti na gumb "Izmjeni podatke" |
|Očekivani rezultat| Prikazuje se upozorenje da nije odabran niti jedan događaj - "Morate odabrati događaj" |
|Stvarni rezultat| Prikazuje se upozorenje |
|ID| S0X_C03 |
|Opis| Odabran je događaj |
|Popis testnih koraka| 1. Odabrati događaj u sustavu <br> 2. Kliknuti na gumb "Izmjeni podatke" |
|Očekivani rezultat| Otvara se forma s nazivom događaja na kojoj se izmjenjuju podaci |
|Stvarni rezultat| Otvara se forma |
|Status| Prošao |
|ID| S0X_C04 |
|Opis| Naziv događaja je prazan |
|Popis testnih koraka| 1. Odabrati događaj <br> 2. Kliknuti na gumb "Izmjeni podatke" <br> 3. Izbrisati naziv događaja <br> 4. Kliknuti na gumb "Spremi" |
|Očekivani rezultat| Prikazuje se upozorenje da naziv ne smije biti prazan |
|Stvarni rezultat| Prikazuje se upozorenje |
|Status| Prošao |
|ID| S0X_C05 |
|Opis| Naziv događaja je prevelik |
|Popis testnih koraka| 1. Odabrati događaj <br> 2. Kliknuti na gumb "Izmjeni podatke" <br> 3. Upisati naziv događaja dulji od 25 znakova <br> 4. Kliknuti na gumb "Spremi" |
|Očekivani rezultat| Prikazuje se upozorenje da naziv ne smije biti dulji od 25 znakova|
|Stvarni rezultat| Prikazuje se upozorenje |
|Status| Prošao |
|ID| S0X_C06 |
|Opis| Naziv događaja je dobre veličine|
|Popis testnih koraka| 1. Odabrati događaj <br> 2. Kliknuti na gumb "Izmjeni podatke" <br> 3. Upisati naziv događaja koji nije dulji od 25 znakova <br> 4. Kliknuti na gumb "Spremi" |
|Očekivani rezultat| Forma se zatvara i naziv događaja u sustavu je promijenjen |
|Stvarni rezultat| Prikazuje se upozorenje |
|Status| Prošao |
|ID| S0X_C07 |
|Opis| Opis je prazan|
|Popis testnih koraka| 1. Odabrati događaj <br> 2. Kliknuti na gumb "Izmjeni podatke" <br> 3. Obrisati opis događaja <br> 4. Kliknuti na gumb "Spremi" |
|Očekivani rezultat| Prikazuje se upozorenje da opis ne smije biti prazan |
|Stvarni rezultat| Prikazuje se upozorenje |
|Status| Prošao |
|ID| S0X_C08 |
|Opis| Opis je prazan|
|Popis testnih koraka| 1. Odabrati događaj <br> 2. Kliknuti na gumb "Izmjeni podatke" <br> 3. Obrisati opis događaja <br> 4. Kliknuti na gumb "Spremi" |
|Očekivani rezultat| Prikazuje se upozorenje da opis ne smije biti prazan |
|Stvarni rezultat| Prikazuje se upozorenje |
|Status| Prošao |
|ID| S0X_C09 |
|Opis| Mjesto je prazno|
|Popis testnih koraka| 1. Odabrati događaj <br> 2. Kliknuti na gumb "Izmjeni podatke" <br> 3. Obrisati mjesto događaja <br> 4. Kliknuti na gumb "Spremi" |
|Očekivani rezultat| Prikazuje se upozorenje da mjesto ne smije biti prazno |
|Stvarni rezultat| Prikazuje se upozorenje |
|Status| Prošao |
|ID| S0X_C10 |
|Opis| Mjesto je prevelike duljine |
|Popis testnih koraka| 1. Odabrati događaj <br> 2. Kliknuti na gumb "Izmjeni podatke" <br> 3. U mjesto napisati više od 30 znakova <br> 4. Kliknuti na gumb "Spremi" |
|Očekivani rezultat| Prikazuje se upozorenje da mjesto ne smije biti dulje od 30 znakova|
|Stvarni rezultat| Prikazuje se upozorenje |
|Status| Prošao |
|ID| S0X_C11 |
|Opis| Mjesto je manje od 30 znakova|
|Popis testnih koraka| 1. Odabrati događaj <br> 2. Kliknuti na gumb "Izmjeni podatke" <br> 3. U mjesto ne napisati više od 30 znakova <br> 4. Kliknuti na gumb "Spremi" |
|Očekivani rezultat| Forma se zatvara i događaj je ažuriran |
|Stvarni rezultat| Forma se zatvara |
|Status| Prošao |
|ID| S0X_C12 |
|Opis| Izmjena datuma i vremena |
|Popis testnih koraka| 1. Odabrati događaj <br> 2. Kliknuti na gumb "Izmjeni podatke" <br> 3. odabrati bilo koji datum <br> 4. Upisati bilo koje vrijeme <br> 5. Kliknuti na gumb "Spremi" |
|Očekivani rezultat| Nakon unosa neispravnog vremena, automatski se popravlja, forma se zatvara i događaj se ažurira |
|Stvarni rezultat| Forma se zatvara |
|Status| Prošao |
|ID| S0X_C13 |
|Opis| Odustajanje od izmjena |
|Popis testnih koraka| 1. Odabrati događaj <br> 2. Kliknuti na gumb "Izmjeni podatke" <br> 3. Kliknuti na gumb "Odustani" |
|Očekivani rezultat| Forma se zatvara, događaj ostaje nepromijenjen bez obzira na promijenjene datelje |
|Stvarni rezultat| Forma se zatvara |
|Status| Prošao |

|S08|Scenarij X|
|---|---|
|Naslov|  |
|Svrha| ... |
|Preduvjeti| ... |
||Testni slučajevi|
|ID| S01_C01 |
|Opis| ... |
|Popis testnih koraka| 1. abc <br> 2.def |
|Očekivani rezultat| ... |
|Stvarni rezultat| ... |
|Status| Pao/prošao |