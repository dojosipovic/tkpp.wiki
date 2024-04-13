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