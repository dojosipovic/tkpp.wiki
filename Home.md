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
|Opis| Korisnik pretražuje događaj prema nazivu i datumu |
|Popis testnih koraka| 1. Korisnik unosi pojam u tražilicu <br> 2. U polje za datum odabire od kojeg datuma želi vidjeti događaje <br> 3. Korisnik pristisne gumb "Pretraži" |
|Očekivani rezultat| Izlistani događaji započinju na današnji datum ili kasnije i sadrže ključni pojam u nazivu |
|Stvarni rezultat| Prikazani su događaji filtrirani prema unešenom datumu i nazivu |
|Status| Prošao |