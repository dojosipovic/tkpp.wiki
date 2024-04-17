# Sistemsko testiranje
## 1. Uvod
### Svrha
Testiranje aplikacije ključan je korak u razvoju softvera kako bi se osiguralo da aplkacija radi ispravno i zadovoljava sve korisničke zahtjeve. Provedba testiranja aplikacije stavlja fokus na ispitivanje funkcionalnosti aplikacije kako bi bili sigurni da aplikacija radi kako je predviđeno. Ovaj korak uključuje testiranje svih funkcija i scenarija koji su definirani u zahtjevima i specifikacijama. Prema tome, sistemsko testiranje provjerava kako je aplikacija integrirana s ostalim sustavima s kojima komunicira. Na ovaj način imamo uvid u  probleme kao što su inkompatibilnost, neispravnost integracije ili nedostaci kod izvođenja performansi. Nadalje, automatizirano testiranje koristi alate i izrađene skripte za izvođenje testova i znatno je brže od ručnog testiranja. Od velikog značaja je jer ubrzava proces testiranja, osigurava dosljednost rezultata i smanjuje ljudske pogreške. Za kraj, nefunkcionalno testiranje fokusira se na aspekte koji nisu direktno vezani za njene funkcionalnosti poput performansi, skalabilnosti, sigurnosti i pristupačnosti. Osigurava da aplikacija zadovoljava nefunkcionalne zahtjeve i standarde. Izrada testnog plana ključna je komponenta procesa testiranja. Testni plan definira strategiju i pristup testiranju, raspored testiranja, resurse koji su potrebni za provedbu testiranja, metode testiranja i kriterije prihvatljivosti. Testni plan osigurava da se testiranje provede sustavno i temeljito prije isporuke samog proizvoda.
### Opseg
Testiranjem će biti pokriveno većina funkcionalnih zahtjeva koji su specificirani u Readme datoteci repozitorija. Funkcionalni zahtjevi koji neće biti automatski testirani tiču se interakcije dvaju sustava, dekstop aplikacije (ovaj repozitorij) i mobilne aplikacije (korisničke aplikacije na mobilnom uređaju) koji komuniciraju preko baze podataka. Razlog toga je što neke dijelove je potrebno istestirati simultanim korištenjem dvaju aplikacija istovremeno. Podaci koji će biti testirani su podaci koji se vuku iz već spomenute baze podataka te manipulacija istim podacima preko aplikacije. Istestirane će biti uloge korisnika te koja prava ima koja uloga (moderator / administrator) te upravljanje vlastitim računom.
### Dionici
Svi učesnici koji su sudjelovali u provedbi razvoja, testiranja i dokumentacije testnih podataka: <br>
1. **Development tim** - odgovoran za razvoj aplikacije i njenih funkcionalnosti <br>
2. **QA tim** - odgovoran za provedbu testnih scenarija i ispitivanje kvalitete aplikacije <br>
3. **Korisnik** - klijent za kojeg je rađena aplikacija prema zahtijevanim kriterijima i standardima
## 2. Pristup
### Koraci provedbe
1. **Planiranje** - definiramo opseg cjelokupnog testiranja, postavljamo ciljeve i definiramo strategiju provedbe testiranja <br>
2. **Priprema testnog okruženja** - priprema hardvera i svih softverskih alata koji su nam potrebni za provedbu testiranja, te priprema okruženja za provedbu testiranja <br>
3. **Izrada plana i provedba testiranja** - dogovaramo plan kako će se testovi i sa kojim alatima provesti. Definiranje jasnih uputa što treba i kako treba iztestirati, te sama provedba testiranja prema unaprijed definiranim uputama. Bilježenje rezultata testiranja <br>
4. **Analiza rezultata testiranja** - detaljna analiza rezultata testiranja. Sve pronađene greške se vizualno i pismeno dokumentiraju i prosljeđuju na doradu development timu <br>
5. **Izrada dokumentacije** - sve provedene radnje i sakupljeni podaci se dokumentiraju. Raspisuju se scenariji provedbe testiranja, rezultati i testiranje se smatra završenim

### Raspored testiranja
| Naziv scenarija | Datum početka | Datum završetka | Rok        | Odgovorna osoba |
|-----------------|----------------|-----------------|------------|-----------------|
| Scenario 1      | 19.03.2024.    | 05.04.2024.     | 17.04.2024. | Karlo Mikec    |
| Scenario 2      | 03.04.2024.    | 17.04.2024.     | 17.04.2024. | Dominik Josipović      |
| Scenario 3      | 10.04.2024.    | 17.04.2024.     | 17.04.2024. | Dominik Josipović    |
| Scenario 4      | 14.04.2024.    | 17.04.2024.     | 17.04.2024. | Sebastijan Vinko |
| Scenario 5      | 13.04.2024.    | 17.04.2024.     | 17.04.2024. | Dominik Josipović    |
| Scenario 6      | 14.04.2024.    | 17.04.2024.     | 17.04.2024. | Sebastijan Vinko |
| Scenario 7      | 15.04.2024.    | 17.04.2024.     | 17.04.2024. | Dominik Josipović    |
| Scenario 8      | 21.03.2024.    | 7.04.2024.      | 17.04.2024. | Karlo Mikec    |
| Scenario 9      | 22.03.2024.    | 8.04.2024.      | 17.04.2024. | Karlo Mikec    |
| Scenario 10      | 14.04.2024.    | 17.04.2024.      | 17.04.2024. | Sebastijan Vinko |

### Testno okruženje
Minimalne specifikacije računala potrebne za provedbu testiranja Event Buddy aplikacije:

* **Operativni sustav**  - Windows 10 ili novije
* **Procesor** - intel Core i5
* **RAM** - minimalno 4 GB, za veće projekte preporuka 8 GB
* **Pohrana** - minmalno 256 GB SSD
* **Grafička** - integrirana grafička kartica

Što se tiće programskih alata, potrebno je obratiti pažnju na sljedeće:
* Visual studio alat sa .Net Framework (verzija 4.8)
* SpecFlow proširenje Visual Studia
* potrebno je instalirati WinAppDriver (U postavkama Privacy & security > For developers > Developer Mode postaviti na ON)
* unutar Visual Studia dodati nuget paket Appium.WebDriver
* instalirati Accessibility Insights alat za lociranje elemenata grafičkog sučelja
* potrebno je postaviti Windows na hrvatski jezik kako bi automatizirano testiranje bilo uspješno

Sve ove korake potrebno je zadovoljiti kako bi svi članovi tima imali jednake predispozicije i mogli zajedno raditi na projektnom zadatku. S obzirom na timski rad koriste se alati za verzioniranje programskog koda i napisanih testova.

### Alati i tehnologije
Od dodatnih tehnologija potrebno je instalirati nekoliko proširenja unutar Visual Studia.
Potrebno je instalirati SpecFlow testni okvir koji podržava Behavior-Driven Development. Nakon instalacije potrebno ga je upariti sa MSTest okvirom za jedinično testiranje.

Sljedeće kako bi mogli pokrenuti WinAppDriver alat koji je potreban kako bi interakcija sa grafičkim sučeljem bila moguća, potrebno je u Windowsima uključiti Developer mode unutar Developer settings.
Sada unutar kreiranog SpecFlow projekta u Visual studiu potrebno je dodati Appium.WebDriver NuGet package za pisanje testova.
Od velike koristi je alat Accessibility Insigts koji služi za lociranje elemenata grafičkog sučelja.

### Metrike
* **Količina testova** - broj testova mjeri ukupan broj testova koji su razvijeni za aplikaciju. Ova metrika JE korisna za praćenje opsega testiranja i kao osiguranje da su svi važni dijelovi aplikacije testirani
* **Broj prolaznih i neuspješnih testova** - metrika pruža uvid u postotak testova koji su uspješno prošli i onih koji su pali. Visok postotak prolaznih testova može ukazivati na dobru kvalitetu aplikacije, dok visok postotak palih testova može ukazati na probleme koji zahtijevaju popravak
* **Pokrivenost koda** - metrika mjeri postotak izvornog koda koji je pokriven testovima. Viša pokrivenost koda rezultira većom kvalitetom aplikacije, ali visoka pokrivenost ne mora značiti da su svi slučajevi ispitani
* **Vrijeme izvršavanja testova** - metrika mjeri koliko vremena je potrebno za izvršavanje svih testova u okviru testnog paketa ili cjeline. Kraće vrijeme izvršavanja može ukazivati na efikasno izvršavanje testova i optimizirani testni proces
* **Složenost testova** - metrika mjeri složenost pojedinačnih testova. Visoka složenost testova može otežati održavanje i izvršavanje testova, dok niža složenost olakšava razumijevanje i upravljanje testovima
* **Pokrivenost funkcionalnosti** - metrika mjeri postotak funkcionalnosti aplikacije koje su pokrivene testovima. Visoka pokrivenost funkcionalnosti osigurava da su svi dijelovi aplikacije testirani, što smanjuje rizik od neotkrivenih grešaka

### Izvještavanje
Za bilježenje napretka i trenutnog stanja provedenosti testiranja korišteni su sustavi za verzioniranje. Unutar GitHub repozitorija svi članovi su bili obaviješteni o napretku pojedinog člana koji je svoje promjene popratio commitovima i dodatnim tekstualnim opisima.Također korišten je Diskord za video sastanke, gdje smo jednom tjedno prikazali što je svaki pojedinac odradio, s kojim se problemima susreo te kako je koji problem riješio.
### Testni tim
| Član tima     | Zaduženje         | Realizirano |
|---------------|-------------------|-------------|
| Karlo Mikec   | PO, član development tima, tester | Scenarij 1, Scenarij 8, Scenarij 9, Testiranje sigurnosti |
| Sebastijan Vinko| DEV, član development tima, tester  | Scenarij 4, Scenarij 6, Scenarij 10, Testiranje performansi, Testiranje upotrebiljivosti |
| Dominik Josipović  | DEV, član development tima, tester        | Scenarij 2, Scenarij 3, Scenarij 5, Scenarij 7, Testiranje kompatibilnosti |


### Kriteriji uspjeha
Kod provedbe testiranja glavni dijelovi funkcionalni zahtjeva imali su prioritet i ti testovi moraju proći i tu se očekuje prolaznost 100%. Testiranje nefunkcionalnih zahtjeva nije bio prioritet te se ovdje mogu očekivati padovi testova. 
## 3. Testovi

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



|S02|Scenarij 2|
|---|---|
|Naslov| Filtriranje i pretraživanje događaja |
|Svrha| Prikazuju se događaji filtrirani prema zadanim kriterijima |
|Preduvjeti| Korisnik je prijavljen u sustav, nalazi se na glavnoj formi i ima pristup internetskoj vezi |
||**Testni slučajevi**|
|ID| S02_C01 |
|Opis| Korisnik pritisne gumb "Pretraži" |
|Popis testnih koraka| 1. Korisnik NE unosi nikakve parametre <br> 2. U polje za datum bi se trebao nalaziti današnji datum <br> 3. Korisnik pristisne gumb "Pretraži" |
|Očekivani rezultat| Izlistani su svi događaji koji započinju na današnji datum ili kasnije |
|Stvarni rezultat| Prikazani su događaji filtrirani prema unešenom datumu |
|Status| Prošao |
|ID| S02_C02 |
|Opis| Korisnik pretražuje događaj prema nazivu i datumu i vremenu |
|Popis testnih koraka| 1. Korisnik unosi pojam u tražilicu <br> 2. U polje za datum odabire od kojeg datuma želi vidjeti događaje <br> 3. U polje za vrijeme unosi vrijeme početka događaja <br> 4. Korisnik pristisne gumb "Pretraži" |
|Očekivani rezultat| Izlistani događaji započinju na današnji datum ili kasnije i sadrže ključni pojam u nazivu |
|Stvarni rezultat| Prikazani su događaji filtrirani prema unešenom datumu i nazivu |
|Status| Prošao |
|ID| S02_C03 |
|Opis| Korisnik pretražuje događaj prema mjestu održavanja |
|Popis testnih koraka| 1. U polje za datum odabire od kojeg datuma želi vidjeti <br> 2. Korisnik upisuje pojam prema kojem se filtriraju događaji <br> 3. Korisnik pristisne gumb "Pretraži" <br> 4. Korisnik odabire mjesto održavanja u padajućem izborniku |
|Očekivani rezultat| Izlistani događaji započinju na današnji datum ili kasnije i sadrže ključni pojam u nazivu te imaju odabrano mjesto održavanja |
|Stvarni rezultat| Prikazani su događaji filtrirani prema unešenom datumu, nazivu i mjestu održavanja |
|Status| Prošao |
|ID| S02_C04 |
|Opis| Osvježavanje događaja |
|Popis testnih koraka| 1. Korisnik filtrira događaja po svojoj volji <br> 2. Korisnik pritisne gumb "Osvježi" |
|Očekivani rezultat| Kriteriji filtriranja se zanemaruju i pokazuju se svi događaji u sustavu |
|Stvarni rezultat| Prikazani su svi događaji u sustavu |
|Status| Prošao |

|S03|Scenarij 3|
|---|---|
|Naslov| Izmjena podataka događaja |
|Svrha| Osigurati pravilnu izmjenu podataka događaja |
|Preduvjeti| Korisnik je prijavljen u sustav, nalazi se na glavnoj formi i ima pristup internetskoj vezi |
||**Testni slučajevi**|
|ID| S03_C01 |
|Opis| Korisnik nije administrator |
|Popis testnih koraka| 1. Korisnik ne može kliknuti na gumb "Izmijeni podatke" |
|Očekivani rezultat| Korisnik ne može vidjeti gumb "Izmjeni podatke" |
|Stvarni rezultat| Korisniku nije prikazan gumb "Izmjeni podatke" |
|Status| Prošao |
|ID| S03_C02 |
|Opis| Nije odabran događaj |
|Popis testnih koraka| 1. Filtrirati događaje da se ne prikazuje niti jedan <br> 2. Kliknuti na gumb "Izmjeni podatke" |
|Očekivani rezultat| Prikazuje se upozorenje da nije odabran niti jedan događaj - "Morate odabrati događaj" |
|Stvarni rezultat| Prikazuje se upozorenje |
|ID| S03_C03 |
|Opis| Odabran je događaj |
|Popis testnih koraka| 1. Odabrati događaj u sustavu <br> 2. Kliknuti na gumb "Izmjeni podatke" |
|Očekivani rezultat| Otvara se forma s nazivom događaja na kojoj se izmjenjuju podaci |
|Stvarni rezultat| Otvara se forma |
|Status| Prošao |
|ID| S03_C04 |
|Opis| Naziv događaja je prazan |
|Popis testnih koraka| 1. Odabrati događaj <br> 2. Kliknuti na gumb "Izmjeni podatke" <br> 3. Izbrisati naziv događaja <br> 4. Kliknuti na gumb "Spremi" |
|Očekivani rezultat| Prikazuje se upozorenje da naziv ne smije biti prazan |
|Stvarni rezultat| Prikazuje se upozorenje |
|Status| Prošao |
|ID| S03_C05 |
|Opis| Naziv događaja je prevelik |
|Popis testnih koraka| 1. Odabrati događaj <br> 2. Kliknuti na gumb "Izmjeni podatke" <br> 3. Upisati naziv događaja dulji od 25 znakova <br> 4. Kliknuti na gumb "Spremi" |
|Očekivani rezultat| Prikazuje se upozorenje da naziv ne smije biti dulji od 25 znakova|
|Stvarni rezultat| Prikazuje se upozorenje |
|Status| Prošao |
|ID| S03_C06 |
|Opis| Naziv događaja je dobre veličine|
|Popis testnih koraka| 1. Odabrati događaj <br> 2. Kliknuti na gumb "Izmjeni podatke" <br> 3. Upisati naziv događaja koji nije dulji od 25 znakova <br> 4. Kliknuti na gumb "Spremi" |
|Očekivani rezultat| Forma se zatvara i naziv događaja u sustavu je promijenjen |
|Stvarni rezultat| Naziv događaja u sustavu je promijenjen |
|Status| Prošao |
|ID| S03_C07 |
|Opis| Opis je prazan|
|Popis testnih koraka| 1. Odabrati događaj <br> 2. Kliknuti na gumb "Izmjeni podatke" <br> 3. Obrisati opis događaja <br> 4. Kliknuti na gumb "Spremi" |
|Očekivani rezultat| Prikazuje se upozorenje da opis ne smije biti prazan |
|Stvarni rezultat| Prikazuje se upozorenje |
|Status| Prošao |
|ID| S03_C08 |
|Opis| Mjesto je prazno|
|Popis testnih koraka| 1. Odabrati događaj <br> 2. Kliknuti na gumb "Izmjeni podatke" <br> 3. Obrisati mjesto događaja <br> 4. Kliknuti na gumb "Spremi" |
|Očekivani rezultat| Prikazuje se upozorenje da mjesto ne smije biti prazno |
|Stvarni rezultat| Prikazuje se upozorenje |
|Status| Prošao |
|ID| S03_C09 |
|Opis| Mjesto je prevelike duljine |
|Popis testnih koraka| 1. Odabrati događaj <br> 2. Kliknuti na gumb "Izmjeni podatke" <br> 3. U mjesto napisati više od 30 znakova <br> 4. Kliknuti na gumb "Spremi" |
|Očekivani rezultat| Prikazuje se upozorenje da mjesto ne smije biti dulje od 30 znakova|
|Stvarni rezultat| Prikazuje se upozorenje |
|Status| Prošao |
|ID| S03_C10 |
|Opis| Mjesto je manje od 30 znakova|
|Popis testnih koraka| 1. Odabrati događaj <br> 2. Kliknuti na gumb "Izmjeni podatke" <br> 3. U mjesto ne napisati više od 30 znakova <br> 4. Kliknuti na gumb "Spremi" |
|Očekivani rezultat| Forma se zatvara i događaj je ažuriran |
|Stvarni rezultat| Forma se zatvara |
|Status| Prošao |
|ID| S03_C11 |
|Opis| Izmjena datuma i vremena |
|Popis testnih koraka| 1. Odabrati događaj <br> 2. Kliknuti na gumb "Izmjeni podatke" <br> 3. odabrati bilo koji datum <br> 4. Upisati bilo koje vrijeme <br> 5. Kliknuti na gumb "Spremi" |
|Očekivani rezultat| Nakon unosa neispravnog vremena, automatski se popravlja, forma se zatvara i događaj se ažurira |
|Stvarni rezultat| Forma se zatvara |
|Status| Prošao |
|ID| S03_C12 |
|Opis| Odustajanje od izmjena |
|Popis testnih koraka| 1. Odabrati događaj <br> 2. Kliknuti na gumb "Izmjeni podatke" <br> 3. Kliknuti na gumb "Odustani" |
|Očekivani rezultat| Forma se zatvara, događaj ostaje nepromijenjen bez obzira na promijenjene detalje |
|Stvarni rezultat| Forma se zatvara |
|Status| Prošao |

|S04|Scenarij 4|
|---|---|
|Naslov| Nadziranje zajednice |
|Svrha| Sakrivanje događaja i makivanje uloge organizatora |
|Preduvjeti| Korisnik je prijavljen u sustav, nalazi se na glavnoj formi i ima pristup internetskoj vezi |
||**Testni slučajevi**|
|ID| S04_C01 |
|Opis| Korisnik otvara formu za sakrivanje događaja |
|Popis testnih koraka| 1. Korisnik odabire događaj iz liste događaja <br> 2. Korisnik pritisne gumb "Sakrij događaj" |
|Očekivani rezultat| Otvara se forma za sakrivanje odabranog događaja |
|Stvarni rezultat| Otvara se forma za sakrivanje odabranog događaja |
|Status| Prošao |
|ID| S04_C02 |
|Opis| Korisnik odustaje od sakrivanja |
|Popis testnih koraka| 1. Korisnik odabire događaj iz liste događaja <br> 2. Korisnik pritisne gumb "Sakrij događaj" <br> 3. Korisnik pritisne gumb "Odustani od sakrivanja" |
|Očekivani rezultat| Nalazimo se opet na glavnoj formi |
|Stvarni rezultat| Nalazimo se opet na glavnoj formi |
|Status| Prošao |
|ID| S04_C03 |
|Opis| Korisnik sakriva događaj |
|Popis testnih koraka| 1. Korisnik odabire događaj iz liste događaja <br> 2. Korisnik pritisne gumb "Sakrij događaj" <br> 3. Korisnik pritisne gumb "Sakrij događaj sa slanjem upozorenja" |
|Očekivani rezultat| Odabranom događaju se status promijeni u "Sakriven" |
|Stvarni rezultat| Odabranom događaju se status promijenio u "Sakriven" |
|Status| Prošao |
|ID| S04_C04 |
|Opis| Korisnik makiva ulogu organizatora |
|Popis testnih koraka| 1. Korisnik odabire događaj iz liste događaja <br> 2. Korisnik pritisne gumb "Sakrij događaj" <br> 3. Korisnik pritisne gumb "Makni ulogu organizatora" |
|Očekivani rezultat| Nalazimo se opet na glavnoj formi i organizatoru je maknuta uloga |
|Stvarni rezultat| Nalazimo se opet na glavnoj formi i organizatoru je maknuta uloga |
|Status| Prošao |

|S05|Scenarij 5|
|---|---|
|Naslov| Obustavljanje i brisanje događaja |
|Svrha| Omogućiti moderatorima i administratorima sustava obustavljanje korisničkih događaja i omogućiti administratorima brisanje željenih događaja iz baze podataka |
|Preduvjeti| Korisnik je prijavljen u sustav, nalazi se na glavnoj formi i ima pristup internetskoj vezi |
||**Testni slučajevi**|
|ID| S05_C01 |
|Opis| Korisnik nije administrator |
|Popis testnih koraka| 1. Korisnik ne može kliknuti na gumb "Obriši" <br> 2. Korisnik vidi gumb "Obustavi" |
|Očekivani rezultat| Korisnik ne može vidjeti gumb "Obriši", ali vidi gumb "Obustavi" |
|Stvarni rezultat| Korisniku nije prikazan gumb "Obriši", ali vidi gumb "Obustavi" |
|Status| Prošao |
|ID| S05_C02 |
|Opis| Korisnik je administrator |
|Popis testnih koraka| 1. Korisnik može kliknuti na gumb "Obriši" <br> 2. Korisnik vidi gumb "Obustavi" |
|Očekivani rezultat| Korisnik može vidjeti gumb "Obriši" i "Obustavi" |
|Stvarni rezultat| Korisniku su prikazani gumb "Obriši" i "Obustavi" |
|Status| Prošao |
|ID| S05_C03 |
|Opis| Korisnik obustavlja događaj koji nije odabran |
|Popis testnih koraka| 1. Korisnik filtrira događaje tako da nije prikazan niti jedan događaj <br> 2. Korisnik odabire gumb "Obustavi" |
|Očekivani rezultat| Prikazuje se upozorenje kako nije odabran događaj |
|Stvarni rezultat| Prikazuje se upozorenje |
|Status| Prošao |
|ID| S05_C04 |
|Opis| Korisnik obustavlja događaj koji nije obustavljen |
|Popis testnih koraka| 1. Korisnik odabire događaj koji nema status "obustavljen" <br> 2. Korisnik odabire gumb "Obustavi" <br> 3. Korisnik potvrđuje radnju |
|Očekivani rezultat| Događaj ima status "Obustavljen" |
|Stvarni rezultat| Događaj ima status "Obustavljen" |
|Status| Prošao |
|ID| S05_C04 |
|Opis| Korisnik obustavlja događaj koji je obustavljen |
|Popis testnih koraka| 1. Korisnik odabire događaj koji ima status "obustavljen" <br> 2. Korisnik odabire gumb "Obustavi" <br> 3. Korisnik potvrđuje radnju |
|Očekivani rezultat| Prikazuje se greška |
|Stvarni rezultat| Prikazuje se greška |
|Status| Prošao |
|ID| S05_C05 |
|Opis| Korisnik briše događaj koji nije odabran |
|Popis testnih koraka| 1. Korisnik filtrira događaje tako da nije prikazan niti jedan događaj <br> 2. Korisnik odabire gumb "Obriši" |
|Očekivani rezultat| Prikazuje se greška |
|Stvarni rezultat| Prikazuje se greška |
|Status| Prošao |
|ID| S05_C06 |
|Opis| Korisnik briše odabrani događaj |
|Popis testnih koraka| 1. Korisnik odabire željeni događaj <br> 2. Korisnik odabire gumb "Obriši" <br> 3. Korisnik potvrđuje radnju |
|Očekivani rezultat| Događaj više ne postoji |
|Stvarni rezultat| Događaj se ne prikazuje |
|Status| Prošao |

|S06|Scenarij 6|
|---|---|
|Naslov| Upravljanje korisnicima i zahtjevima |
|Svrha| Promjena uloga korisnika i odbijanje/prihvaćanje zahtjeva |
|Preduvjeti| Korisnik je prijavljen u sustav, nalazi se na formi sa korisnicima i zahtjevima te ima pristup internetskoj vezi |
||**Testni slučajevi**|
|ID| S06_C01 |
|Opis| Korisnik vidi tablice sa korisnicima i zahtjevima |
|Popis testnih koraka| |
|Očekivani rezultat| Vidimo tablice |
|Stvarni rezultat| Vidimo tablice |
|Status| Prošao |
|ID| S06_C02 |
|Opis| Otvaranje forme za uređivanje korisnika |
|Popis testnih koraka| 1. Korisnik odabire korisnika iz liste korisnika <br> 2. Korisnik pritisne gumb "Uredi korisnika" |
|Očekivani rezultat| Otvara se forma za uređivanje korisnika sa odabranim korisnikom |
|Stvarni rezultat| Otvara se forma za uređivanje korisnika sa odabranim korisnikom |
|Status| Prošao |
|ID| S06_C03 |
|Opis| Zatvaranje forme za uređivanje korisnika |
|Popis testnih koraka| 1. Korisnik odabire korisnika iz liste korisnika <br> 2. Korisnik pritisne gumb "Uredi korisnika" <br> 3. Korisnik pritisne gumb "Odustani" |
|Očekivani rezultat| Zatvara se forma i opet se nalazimo na formi sa korisnicima i zahtjevima |
|Stvarni rezultat| Zatvara se forma i opet se nalazimo na formi sa korisnicima i zahtjevima |
|Status| Prošao |
|ID| S06_C04 |
|Opis| Korisnik sprema podatke bez novih podataka |
|Popis testnih koraka| 1. Korisnik odabire korisnika iz liste korisnika <br> 2. Korisnik pritisne gumb "Uredi korisnika" <br> 3. Korisnik pritisne gumb "Spremi" |
|Očekivani rezultat| Nalazimo se opet na glavnoj formi |
|Stvarni rezultat| Nalazimo se opet na glavnoj formi |
|Status| Prošao |
|ID| S06_C05 |
|Opis| Korisnik mijenja korisniku ulogu organizatora |
|Popis testnih koraka| 1. Korisnik odabire korisnika iz liste korisnika <br> 2. Korisnik pritisne gumb "Uredi korisnika" <br> 3. Korisnik pritisne gumb ispod uloge organizator <br> 4. Korisnik pritisne gumb "Spremi" |
|Očekivani rezultat| Dobivamo poruku o promjeni uloge organizatora |
|Stvarni rezultat| Dobivamo poruku o promjeni uloge organizatora |
|Status| Prošao |
|ID| S06_C06 |
|Opis| Korisnik mijenja korisniku ulogu moderatora |
|Popis testnih koraka| 1. Korisnik odabire korisnika iz liste korisnika <br> 2. Korisnik pritisne gumb "Uredi korisnika" <br> 3. Korisnik pritisne gumb ispod uloge moderator <br> 4. Korisnik pritisne gumb "Spremi" |
|Očekivani rezultat| Dobivamo poruku o promjeni uloge moderatora |
|Stvarni rezultat| Dobivamo poruku o promjeni uloge moderatora |
|Status| Prošao |
|ID| S06_C07 |
|Opis| Korisnik mijenja korisniku ulogu moderatora i organizatora |
|Popis testnih koraka| 1. Korisnik odabire korisnika iz liste korisnika <br> 2. Korisnik pritisne gumb "Uredi korisnika" <br> 3. Korisnik pritisne gumb ispod uloge moderator <br> 4. Korisnik pritisne gumb ispod uloge organizatora <br> 5. Korisnik pritisne gumb "Spremi" |
|Očekivani rezultat| Dobivamo poruku o promjeni uloge moderatora i organizatora |
|Stvarni rezultat| Dobivamo poruku o promjeni uloge moderatora i organizatora |
|Status| Prošao |
|ID| S06_C08 |
|Opis| Korisnik odbija zahtjeva za organizatora |
|Popis testnih koraka| 1. Korisnik odabire zahtjev iz liste zahtjeva <br> 2. Korisnik pritisne gumb "Odbij" |
|Očekivani rezultat| Odabrani zahtjev se makiva iz liste zahtjeva |
|Stvarni rezultat| Odabrani zahtjev se makiva iz liste zahtjeva |
|Status| Prošao |
|ID| S06_C09 |
|Opis| Korisnik prihvaća zahtjeva za organizatora |
|Popis testnih koraka| 1. Korisnik odabire zahtjev iz liste zahtjeva <br> 2. Korisnik pritisne gumb "Prihvati" |
|Očekivani rezultat| Odabranom zahtjevu se promijeni stupac "prihvacen" u označeno |
|Stvarni rezultat| Odabranom zahtjevu se promijeni stupac "prihvacen" u označeno |
|Status| Prošao |

|S07|Scenarij 7|
|---|---|
|Naslov| Upravljanje sudionicima događaja |
|Svrha| Omogućiti moderatorima i administratorima manipulaciju sudionika određenog događaja |
|Preduvjeti| Korisnik je prijavljen u sustav, nalazi se na glavnoj formi i ima pristup internetskoj vezi |
||**Testni slučajevi**|
|ID| S07_C01 |
|Opis| Prikaz sudionika neodabranog događaja |
|Popis testnih koraka| 1. Korisnik filtrira događaje tako da se ne prikazuje niti jedan događaj <br> 2. Korisnik klikne gumb "Sudionici" |
|Očekivani rezultat| Ne otvara se forma sa sudioncima |
|Stvarni rezultat| Ne otvara se forma sa sudioncima |
|Status| Prošao |
|ID| S07_C02 |
|Opis| Zabrana pristupa nad događajem koji nema sudionike |
|Popis testnih koraka| 1. Korisnik odabire događaj koji nema sudionike <br> 2. Korisnik klikne gumb "Sudionici" <br> 3. Korisnik odabire gumb "Zabrani pristup" |
|Očekivani rezultat| Prikazuje se greška |
|Stvarni rezultat| Prikazuje se greška |
|Status| Prošao |
|ID| S07_C03 |
|Opis| Izbacivanje sudionika nad događajem koji nema sudionike |
|Popis testnih koraka| 1. Korisnik odabire događaj koji nema sudionike <br> 2. Korisnik klikne gumb "Sudionici" <br> 3. Korisnik odabire gumb "Izbaci" |
|Očekivani rezultat| Prikazuje se greška |
|Stvarni rezultat| Prikazuje se greška |
|Status| Prošao |
|ID| S07_C04 |
|Opis| Izbacivanje sudionika događaja |
|Popis testnih koraka| 1. Korisnik odabire događaj koji ima sudionike <br> 2. Korisnik klikne gumb "Sudionici" <br> 3. Korisnik odabire gumb "Izbaci" <br> 4. Korisnik potvrđuje radnju |
|Očekivani rezultat| Korisnik se više ne nalazi na popisu sudionika |
|Stvarni rezultat| Korisnik se više ne nalazi na popisu sudionika |
|Status| Prošao |
|ID| S07_C05 |
|Opis| Zabrana pristupa sudioniku događaja |
|Popis testnih koraka| 1. Korisnik odabire događaj koji ima sudionike <br> 2. Korisnik klikne gumb "Sudionici" <br> 3. Korisnik odabire gumb "Zabrani pristup" <br> 4. Korisnik potvrđuje radnju |
|Očekivani rezultat| Korisnik se više ne nalazi na popisu sudionika |
|Stvarni rezultat| Korisnik se više ne nalazi na popisu sudionika |
|Status| Prošao |

|S08|Scenarij 8|
|---|---|
|Naslov| Moogućnost izmjene teme aplikacije (tamna/sjetla) i jezika (hrvatski/engleski) |
|Svrha| Osigurati korisniku mogućnost vizualne prilagodbe izgleda aplikacije promjenom teme i mogućnost promjene jezika aplikacije  |
|Preduvjeti| 1. Korisnik mora biti logiran u aplikaciju <br> 2. Korisnik se mora nalaziti na "Profilu" |
||Testni slučajevi|
|ID| S08_C01 |
|Opis| Promijena teme aplikacije |
|Popis testnih koraka| 1. Pritisnuti na gumb pored "Change Theme" |
|Očekivani rezultat| Izgled svih formi mijenja se u tamnu temu, svi natpisi mojenjaju boju u bijelu |
|Stvarni rezultat| Tema cijele aplikacije postala je tamna, sva slova su bijele boje|
|Status| Prošao |
|ID| S08_C02 |
|Opis| Promijena jezika aplikacije |
|Popis testnih koraka| 1. Nalazimo se na profilu <br> 2. Pritisnuti na padajući izbornik <br> 3. Odabrati jezik |
|Očekivani rezultat| Nakon odabira jezika, jezik se na svim formama u aplikaciji mijenja |
|Stvarni rezultat| Jezik se je promijenio na svim formama|
|Status| Prošao |

|S09|Scenarij 9|
|---|---|
|Naslov| Upravljanje kategorijama |
|Svrha| Omogućiti korisniku dodavanje nove kategorije događaja. Omogućti pregled zahtjeva za kategoriju, njegovu izmjenu ili prihvaćanje |
|Preduvjeti| 1. Korisnik je prijavljen u sustav <br> 2. Korisnik se nalazi na zaslonu kategorije|
||Testni slučajevi|
|ID| S09_C01 |
|Opis| Dodavanje nove kategorije |
|Popis testnih koraka| 1. Korisnik se nalazi na zaslonu kategorije <br> 2. Korisnik pritisne na gumb "Dodaj" <br> 3. Korisnik unosi naziv kategorije u polje za unos <br> 4. Korisnik pritisne na gumb "Spremi"|
|Očekivani rezultat| Nova kategorija doda se u tablicu kategorija |
|Stvarni rezultat| Dodana je novokreirana kategorija |
|Status| Prošao |
|ID| S09_C02 |
|Opis| Odustajanje od dodavanja nove kategorije |
|Popis testnih koraka| 1. Korisnik se nalazi na zaslonu kategorije <br> 2. Korisnik pritisne na gumb "Dodaj" <br> 3. Korisnik unosi naziv kategorije u polje za unos <br> 4. Korisnik pritisne na gumb "Odustani"|
|Očekivani rezultat| Nova kategorija se ne dodaje na popis kategorija |
|Stvarni rezultat| Polje za dodavanje nove kategorije se zatvara i nova kategorija nije dodana na popis kategorija |
|Status| Prošao |
|ID| S09_C03 |
|Opis| Pregled zahtjeva za novom kategorijom |
|Popis testnih koraka| 1. Korisnik se nalazi na zaslonu kategorije <br> 2. Korisnik pritisne na gumb "Zahtjevi" |
|Očekivani rezultat| Otvara se forma za pregled zahtjevima za novu kategoriju |
|Stvarni rezultat| Otvorila se forma sa zahtjevima za kategoriju |
|Status| Prošao |
|ID| S09_C04 |
|Opis| Prihvaćanje zahtjeva za novom kategorijom |
|Popis testnih koraka| 1. Korisnik se nalazi na zaslonu Zahtjev za kategoriju <br> 2. Korisnik odabere redak u tablici <br> 3. Korisnik pritisne gumb "Prihvati" |
|Očekivani rezultat| Odabran zahtjev za kategoriju je prihvaćen i dodan u tablicu sa popisom svih kategorija |
|Stvarni rezultat| Zahtjev je prihvaćen i više nije vidljiv u tablici zahtjeva za novu kategoriju |
|Status| Prošao |
|ID| S09_C05 |
|Opis| Odbijanje zahtjeva za novom kategorijom |
|Popis testnih koraka| 1. Korisnik se nalazi na zaslonu Zahtjev za kategoriju <br> 2. Korisnik odabere redak u tablici <br> 3. Korisnik pritisne gumb "Odbaci" |
|Očekivani rezultat| Odabran zahtjev za kategoriju je odbijen i uklonjen iz tablice zahtjeva za novu kategoriju |
|Stvarni rezultat| Zahtjev je odbijen i više nije vidljiv u tablici |
|Status| Prošao |
|ID| S09_C06 |
|Opis| Izmjena podataka zahtjeva za novom kategorijom |
|Popis testnih koraka| 1. Korisnik se nalazi na zaslonu Zahtjev za kategoriju <br> 2. Korisnik odabere redak u tablici <br> 3. Korisnik pritisne gumb "Izmijeni podatke" <br> 4. Korisnik mijenja naziv kategorije <br> 5. Korisnik pritisne gumb "Spremi"|
|Očekivani rezultat| Izmijenjeni zahtjev za kategorijom je prihvaćen i vidljiv je u tablici sa popisom svih kategorija  |
|Stvarni rezultat| Zahtjev je izmijenjen i prihvaćen |
|Status| Prošao |
|ID| S09_C07 |
|Opis| Odustajaje od izmjene podataka zahtjeva za novom kategorijom |
|Popis testnih koraka| 1. Korisnik se nalazi na zaslonu Zahtjev za kategoriju <br> 2. Korisnik odabere redak u tablici <br> 3. Korisnik pritisne gumb "Izmijeni podatke" <br> 4. Korisnik mijenja naziv kategorije <br> 5. Korisnik pritisne gumb "Odustani"|
|Očekivani rezultat| Odustalo se od izmjene zahtjeva za novom kategorijom i zahtjev se i dalje nalazi u tablici zahtjeva za novom kategorijom  |
|Stvarni rezultat| Promjene izmjene su odbaćene i zahtjev se nalazi u tablici zahtjeva za novom kategorijom |
|Status| Prošao |

|S10|Scenarij 10|
|---|---|
|Naslov| Generiranje izvještaja |
|Svrha| Spremanje tablica u pdf |
|Preduvjeti| Korisnik je prijavljen u sustav, nalazi se na glavnoj formi i ima pristup internetskoj vezi |
||**Testni slučajevi**|
|ID| S10_C01 |
|Opis| Korisnik sprema nefiltriranu tablicu događaja u PDF |
|Popis testnih koraka| 1. Korisnik pritisne gumb "Spremi kao PDF"|
|Očekivani rezultat| Otvara se prozoričić koji govori o stanju spremanja i zatim se spremi tablica u PDF na računalo |
|Stvarni rezultat| Otvara se prozoričić koji govori o stanju spremanja i zatim se spremi tablica u PDF na računalo |
|Status| Prošao |
|ID| S10_C02 |
|Opis| Korisnik sprema filtriranu tablicu događaja u PDF |
|Popis testnih koraka| 1. Korisnik filtrira tablicu po želji <br> 2. Korisnik pritisne gumb "Spremi kao PDF" |
|Očekivani rezultat| Otvara se prozoričić koji govori o stanju spremanja i zatim se spremi tablica u PDF na računalo |
|Stvarni rezultat| Otvara se prozoričić koji govori o stanju spremanja i zatim se spremi tablica u PDF na računalo |
|Status| Prošao |
|ID| S10_C03 |
|Opis| Korisnik sprema sudionike događaja u PDF |
|Popis testnih koraka| 1. Korisnik odabire događaj sa popisa <br> 2. Korisnik pritisne gumb "Sudionici" <br> 3. Korisnik pritisne gumb "Spremi kao PDF" |
|Očekivani rezultat| Otvara se prozoričić koji govori o stanju spremanja i zatim se spremi tablica u PDF na računalo |
|Stvarni rezultat| Otvara se prozoričić koji govori o stanju spremanja i zatim se spremi tablica u PDF na računalo |
|Status| Prošao |
|ID| S10_C04 |
|Opis| Korisnik sprema kategorija u PDF |
|Popis testnih koraka| 1. Korisnik pritisne gumb "Kategorije" <br> 2. Korisnik pritisne gumb "Spremi kao PDF" |
|Očekivani rezultat| Otvara se prozoričić koji govori o stanju spremanja i zatim se spremi tablica u PDF na računalo |
|Stvarni rezultat| Otvara se prozoričić koji govori o stanju spremanja i zatim se spremi tablica u PDF na računalo |
|Status| Prošao |
|ID| S10_C05 |
|Opis| Korisnik sprema zahtjeve za kategoriju u PDF |
|Popis testnih koraka| 1. Korisnik pritisne gumb "Kategorije" <br> 2. Korisnik pritisne gumb "Zahtjevi" <br> 3. Korisnik pritisne gumb "Spremi kao PDF" |
|Očekivani rezultat| Otvara se prozoričić koji govori o stanju spremanja i zatim se spremi tablica u PDF na računalo |
|Stvarni rezultat| Otvara se prozoričić koji govori o stanju spremanja i zatim se spremi tablica u PDF na računalo |
|Status| Prošao |
|ID| S10_C06 |
|Opis| Korisnik sprema korisnike u PDF |
|Popis testnih koraka| 1. Korisnik pritisne gumb "Korisnici" <br> 2. Korisnik pritisne gumb "Spremi kao PDF" iznad tablice korisnika |
|Očekivani rezultat| Otvara se prozoričić koji govori o stanju spremanja i zatim se spremi tablica u PDF na računalo |
|Stvarni rezultat| Otvara se prozoričić koji govori o stanju spremanja i zatim se spremi tablica u PDF na računalo |
|Status| Prošao |
|ID| S10_C07 |
|Opis| Korisnik sprema zahtjeve za organizatora u PDF |
|Popis testnih koraka| 1. Korisnik pritisne gumb "Korisnici" <br> 2. Korisnik pritisne gumb "Spremi kao PDF" iznad tablice zahtjeva za organizatora |
|Očekivani rezultat| Otvara se prozoričić koji govori o stanju spremanja i zatim se spremi tablica u PDF na računalo |
|Stvarni rezultat| Otvara se prozoričić koji govori o stanju spremanja i zatim se spremi tablica u PDF na računalo |
|Status| Prošao |

## 3.1 Rezultati testiranja

<table>
  <thead>
    <tr>
      <td colspan="4" align="center">S01 - Upravljanje korisničkim računom</td>
    </tr>
    <tr>
      <td colspan="4" align="center">Testni slučajevi</td>
    </tr>
    <tr>
      <td>ID</td>
      <td>Opis</td>
      <td>Testirano od</td>
      <td>Status</td>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>S01-C01</td>
      <td>Prijava korisnika u aplikaciju</td>
      <td>Karlo Mikec</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S01-C02</td>
      <td>Promjena lozinke korisnika</td>
      <td>Karlo Mikec</td>
      <td>Prošao </td>
    </tr>
  </tbody>
</table>


<table>
  <thead>
    <tr>
      <td colspan="4" align="center">S02 - Filtriranje i pretraživanje događaja</td>
    </tr>
    <tr>
      <td colspan="4" align="center">Testni slučajevi</td>
    </tr>
    <tr>
      <td>ID</td>
      <td>Opis</td>
      <td>Testirano od</td>
      <td>Status</td>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>S02-C01</td>
      <td>Korisnik pritisne gumb "Pretraži"</td>
      <td>Dominik Josipović</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S02-C02</td>
      <td>Korisnik pretražuje događaj prema nazivu i datumu i vremenu</td>
      <td>Dominik Josipović</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S02-C03</td>
      <td>Korisnik pretražuje događaj prema mjestu održavanja</td>
      <td>Dominik Josipović</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S02-C04</td>
      <td>Osvježavanje događaja</td>
      <td>Dominik Josipović</td>
      <td>Prošao </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <td colspan="4" align="center">S03 - Izmjena podataka događaja</td>
    </tr>
    <tr>
      <td colspan="4" align="center">Testni slučajevi</td>
    </tr>
    <tr>
      <td>ID</td>
      <td>Opis</td>
      <td>Testirano od</td>
      <td>Status</td>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>S03-C01</td>
      <td>Korisnik nije administrator</td>
      <td>Dominik Josipović</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S03-C02</td>
      <td>Nije odabran događaj</td>
      <td>Dominik Josipović</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S03-C03</td>
      <td>Odabran je događaj</td>
      <td>Dominik Josipović</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S03-C04</td>
      <td>Naziv događaja je prazan</td>
      <td>Dominik Josipović</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S03-C05</td>
      <td>Naziv događaja je prevelik</td>
      <td>Dominik Josipović</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S03-C06</td>
      <td>Naziv događaja je dobre veličine</td>
      <td>Dominik Josipović</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S03-C07</td>
      <td>Opis je prazan</td>
      <td>Dominik Josipović</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S03-C08</td>
      <td>Mjesto je prazno</td>
      <td>Dominik Josipović</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S03-C09</td>
      <td>Mjesto je prevelike duljine</td>
      <td>Dominik Josipović</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S03-C10</td>
      <td>Mjesto je manje od 30 znakova</td>
      <td>Dominik Josipović</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S03-C11</td>
      <td>Izmjena datuma i vremena</td>
      <td>Dominik Josipović</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S03-C12</td>
      <td>Odustajanje od izmjena</td>
      <td>Dominik Josipović</td>
      <td>Prošao </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <td colspan="4" align="center">S04 - Nadziranje zajednice</td>
    </tr>
    <tr>
      <td colspan="4" align="center">Testni slučajevi</td>
    </tr>
    <tr>
      <td>ID</td>
      <td>Opis</td>
      <td>Testirano od</td>
      <td>Status</td>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>S04-C01</td>
      <td>Korisnik otvara formu za sakrivanje događaja</td>
      <td>Sebastijan Vinko</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S04-C02</td>
      <td>Korisnik odustaje od sakrivanja</td>
      <td>Sebastijan Vinko</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S04-C03</td>
      <td>Korisnik sakriva događaj</td>
      <td>Sebastijan Vinko</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S04-C04</td>
      <td>Korisnik makiva ulogu organizatora</td>
      <td>Sebastijan Vinko</td>
      <td>Prošao</td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <td colspan="4" align="center">S05 - Obustavljanje i brisanje događaja</td>
    </tr>
    <tr>
      <td colspan="4" align="center">Testni slučajevi</td>
    </tr>
    <tr>
      <td>ID</td>
      <td>Opis</td>
      <td>Testirano od</td>
      <td>Status</td>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>S05-C01</td>
      <td>Korisnik nije administrator</td>
      <td>Dominik Josipović</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S05-C02</td>
      <td>Korisnik je administrator</td>
      <td>Dominik Josipović</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S05-C03</td>
      <td>Korisnik obustavlja događaj koji nije odabran</td>
      <td>Dominik Josipović</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S05-C04</td>
      <td>Korisnik obustavlja događaj koji nije obustavljen</td>
      <td>Dominik Josipović</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S05-C05</td>
      <td>Korisnik briše događaj koji nije odabran</td>
      <td>Dominik Josipović</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S05-C06</td>
      <td>Korisnik briše odabrani događaj</td>
      <td>Dominik Josipović</td>
      <td>Prošao </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <td colspan="4" align="center">S06 - Upravljanje korisnicima i zahtjevima</td>
    </tr>
    <tr>
      <td colspan="4" align="center">Testni slučajevi</td>
    </tr>
    <tr>
      <td>ID</td>
      <td>Opis</td>
      <td>Testirano od</td>
      <td>Status</td>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>S06-C01</td>
      <td>Korisnik vidi tablice sa korisnicima i zahtjevima</td>
      <td>Sebastijan Vinko</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S06-C02</td>
      <td>Otvaranje forme za uređivanje korisnika</td>
      <td>Sebastijan Vinko</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S06-C03</td>
      <td>Zatvaranje forme za uređivanje korisnika</td>
      <td>Sebastijan Vinko</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S06-C04</td>
      <td>Korisnik sprema podatke bez novih podataka</td>
      <td>Sebastijan Vinko</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S06-C05</td>
      <td>Korisnik mijenja korisniku ulogu organizatora</td>
      <td>Sebastijan Vinko</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S06-C06</td>
      <td>Korisnik mijenja korisniku ulogu moderatora</td>
      <td>Sebastijan Vinko</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S06-C07</td>
      <td>Korisnik mijenja korisniku ulogu moderatora i organizatora</td>
      <td>Sebastijan Vinko</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S06-C08</td>
      <td>Korisnik odbija zahtjeva za organizatora</td>
      <td>Sebastijan Vinko</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S06-C09</td>
      <td>Korisnik prihvaća zahtjeva za organizatora</td>
      <td>Sebastijan Vinko</td>
      <td>Prošao </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <td colspan="4" align="center">S07 - Upravljanje sudionicima događaja</td>
    </tr>
    <tr>
      <td colspan="4" align="center">Testni slučajevi</td>
    </tr>
    <tr>
      <td>ID</td>
      <td>Opis</td>
      <td>Testirano od</td>
      <td>Status</td>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>S07-C01</td>
      <td>Prikaz sudionika neodabranog događaja</td>
      <td>Dominik Josipović</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S07-C02</td>
      <td>Zabrana pristupa nad događajem koji nema sudionike</td>
      <td>Dominik Josipović</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S07-C03</td>
      <td>Izbacivanje sudionika nad događajem koji nema sudionike</td>
      <td>Dominik Josipović</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S07-C04</td>
      <td>Izbacivanje sudionika događaja</td>
      <td>Dominik Josipović</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S07-C05</td>
      <td>Zabrana pristupa sudioniku događaja</td>
      <td>Dominik Josipović</td>
      <td>Prošao </td>
    </tr>
  </tbody>
</table>


<table>
  <thead>
    <tr>
      <td colspan="4" align="center">S08 - Mogućnost izmjene teme aplikacije i jezika</td>
    </tr>
    <tr>
      <td colspan="4" align="center">Testni slučajevi</td>
    </tr>
    <tr>
      <td>ID</td>
      <td>Opis</td>
      <td>Testirano od</td>
      <td>Status</td>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>S08-C01</td>
      <td>Promjena teme aplikacije</td>
      <td>Karlo Mikec</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S08-C02</td>
      <td>Promjena jezika aplikacije</td>
      <td>Karlo Mikec</td>
      <td>Prošao </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <td colspan="4" align="center">S09 - Upravljanje kategorijama</td>
    </tr>
    <tr>
      <td colspan="4" align="center">Testni slučajevi</td>
    </tr>
    <tr>
      <td>ID</td>
      <td>Opis</td>
      <td>Testirano od</td>
      <td>Status</td>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>S09-C01</td>
      <td>Dodavanje nove kategorije</td>
      <td>Karlo Mikec</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S09-C02</td>
      <td>Odustajanje od nove kategorije</td>
      <td>Karlo Mikec</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S09-C03</td>
      <td>Pregled zahtjeva za novom kategorijom</td>
      <td>Karlo Mikec</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S09-C04</td>
      <td>Prihvaćanje zahtjeva za novom kategorijom</td>
      <td>Karlo Mikec</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S09-C05</td>
      <td>Odbijanje zahtjeva za novom kategorijom</td>
      <td>Karlo Mikec</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S09-C06</td>
      <td>Izmjena podataka zahtjeva za novom kategorijom</td>
      <td>Karlo Mikec</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S09-C07</td>
      <td>Odustajanje od izmjene podataka zahtjeva za novom kategorijom</td>
      <td>Karlo Mikec</td>
      <td>Prošao </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <td colspan="4" align="center">S10 - Generiranje izvještaja</td>
    </tr>
    <tr>
      <td colspan="4" align="center">Testni slučajevi</td>
    </tr>
    <tr>
      <td>ID</td>
      <td>Opis</td>
      <td>Testirano od</td>
      <td>Status</td>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>S10-C01</td>
      <td>Korisnik sprema nefiltriranu tablicu događaja u PDF</td>
      <td>Sebastijan Vinko</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S10-C02</td>
      <td>Korisnik sprema filtriranu tablicu događaja u PDF</td>
      <td>Sebastijan Vinko</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S10-C03</td>
      <td>Korisnik sprema sudionike događaja u PDF</td>
      <td>Sebastijan Vinko</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S10-C04</td>
      <td>Korisnik sprema kategorija u PDF</td>
      <td>Sebastijan Vinko</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S10-C05</td>
      <td>Korisnik sprema zahtjeve za kategoriju u PDF</td>
      <td>Sebastijan Vinko</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S10-C06</td>
      <td>Korisnik sprema korisnike u PDF</td>
      <td>Sebastijan Vinko</td>
      <td>Prošao </td>
    </tr>
    <tr>
      <td>S10-C07</td>
      <td>Korisnik sprema zahtjeve za organizatora u PDF</td>
      <td>Sebastijan Vinko</td>
      <td>Prošao </td>
    </tr>
  </tbody>
</table>



# Automatizirano testiranje
U scenariju S02 koji se tiče filtriranja i pretraživanja događaja mogući su nedostaci što automatsko testiranje radi samo ukoliko je Windows sustav podešen na hrvatski jezik budući da Windows Forms automatski prilagođava unos datuma i vremena prema lokacijskim postavkama. U testovima se kontekst datuma i vremena izvlači na način kako je prikazano na prozoru te u tom trenutku dolazi do problema parsiranja ukoliko je jezik postavljen na neki drugi.

U scenariju S03 automatsko testiranje ne obuhvaća testiranje pohranjivanja događaja s validno izmijenjenim podacima. Konkretno se tiče datuma i vremena iz istog razloga koji je naveden za scenarij S02 u kojem je problem postavljen jezik sustava i prikaz datuma i vremena.

U scenariju S04 nije provedena automatizacija makivanje uloge organizatora zbog toga što je potrebno "skakati" po 4 formama. I dodatno na formi za korisnike ne pišu njihove uloge nego se nalaze kod uređivanja, a nisam mogao pronaći kako se iščita boja pozadine gumba. Jer sam ja napravio tako da je ako je odabrani korisnik organizator da je pozadina gumba iznad gumba za promjenu određene uloge ili zelena ako ima ulogu ili crvena ako nema ulogu.

U scenariju S05 nije istestirana funkcionalnost brisanja odabranog događaja iz razloga što se ostali testovi temelje na pohranjenim događajima u bazi podataka te bi višestrukim izvršavanjem testova brisanja događaja poremetili uspješnost izvršavanja ostalih. Također bi i brisanje događaja u nekom trenutku palo ukoliko bi se obrisali svi događaji iz sustava.

U scenariju S06 nije provedena automatizacija za prihvaćanje zahtjeva. Nije napravljena zbog razloga što dok se ona prihvati se ne makne iz liste nego se promjeni prihvaćen bit sa 0 na 1 to jest označi se kao prihvaćeno. Ideja je kad se korisnik sa prihvaćenim zahtjevom prijavi na mobilnu aplikaciju i tamo dobi poruku da mu je prihvaćen zahtjev i uz to se zatim briše zahtjev iz baze.

U scenariju S07 nije moguće automatizirati test izbacivanja i zabrane pristupa sudioniku, budući da izbacivanje sudionika i zabrana pristupa makiva sudionika s događaja, ali se sudionik može pridružiti ponovno preko mobilne aplikacije ukoliko je samo izbačen s događaja. Za testiranje ove funkcionalnosti potrebno je istovremeno koristiti dvije aplikacije te bi se tako znala prava uspješnost.

U scenariju S09 nije napravljena automatizacija što se tiće zahtjeva za organizatora. Zahtjeve za organizatora šalju korisnici sa mobilne aplikacije. Da bi se ovo istestiralo svaki put bi trebali slati zahtjeve sa mobilne aplikacije koji bi bili vidljivi u desktop aplikaciji. Mobilna aplikacija nije tema ovog rada i zbog kompleksnosti i velike mogućnosti pada testa, ako novih zahtjeva nebi bilo u slučaju pokretanja testa testovi bi padali, iz tog razloga automatizacija ovog djela funkcionalnosti nije automatizirana.

U scenariju S10 nije provedena automatizacija iz razloga što nema smisla provesti automatizaciju do pritiska gumba. Pritisak gumba prođe, ali teško je realizirati da se dinamički otvori kreiran PDF i da se on zatim pretražuje kako bi se utvrdilo da je dobro kreiran. Mogao bi se PDF potvrditi da je ispravan ako je osoba koja piše da ga je kreirala da je ona zapravo i prijavljena u aplikaciju.

Svi nedostaci automatskog testiranja provedeni su testiranjem u realnom vremenu korištenja desktop aplikacije i mobilne aplikacije tijekom razvoja oba softvera.


## 4. Nefunkcionalna testiranja
||Testiranje performansi|
|---|---|
|ID| TP_01 |
|Opis|  Pokretanje aplikacije |
|Preduvjeti| Korisnik je u normalnom radnom okruženju |
|Popis testnih koraka| 1. Pokrenuti aplikaciju koristeći EventyBuddy.exe <br> 2. Pokrenuti štopericu nakon uključivanja <br> 3. Čekati da se pokrene aplikacija i kad se pokrene zastaviti štopericu <br> 4. Zabilježiti vrijeme <br> 5. Ugasiti aplikaciju <br> 6. Ponoviti korake od 1 do 5 10 puta <br> 7. Izračunati prosječnu vrijednost   |
|Očekivani rezultat| Aplikacija se nebi smjela pokretati duže od jedne sekunde |
|ID| TP_02 |
|Opis| Prijavljivanje u aplikaciju |
|Preduvjeti| Korisnik se nalazi na formi za prijavu i ima pristup internetu |
|Popis testnih koraka| 0. Pokrenuti aplikaciju <br> 1. Unjeti svoje podatke <br> 2. Pokrenuti štopericu nakon pritiska na gumb "Prijavi se" <br> 3. Čekati da se učita glavna forma i kad se učita zastaviti štopericu <br> 4. Zabilježiti vrijeme <br> 5. Ugasiti aplikaciju <br> 6. Ponoviti korake od 0 do 5 10 puta <br> 7. Izračunati prosječnu vrijednost |
|Očekivani rezultat| Prijava nebi smjela trajati duže od sekunde i pol |
|ID| TP_03 |
|Opis| Generiranje izvještaja |
|Preduvjeti| Korisnik se nalazi na glavnoj formi |
|Popis testnih koraka| 1. Pritisnuti na gumb "Spremi kao PDF" <br> 2. Pokrenuti štopericu nakon pritiska na gumb "Spremi kao PDF" <br> 3. Čekati da se generira PDF i kad se generira zastaviti štopericu <br> 4. Zabilježiti vrijeme <br> 5. Ponoviti korake od 1 do 4 10 puta <br> 6. Izračunati prosječnu vrijednost |
|Očekivani rezultat| Prijava nebi smjela trajati duže od dvije sekunde |
|ID| TP_04 |
|Opis| Pretraživanje događaja |
|Preduvjeti| Korisnik se nalazi na glavnoj formi |
|Popis testnih koraka| 1. Proizvoljno odabrati filtere <br> 2. Pokrenuti štopericu nakon pritiska na gumb "Pretraži" <br> 3. Čekati da se prikažu događaji i kad se prikažu zastaviti štopericu <br> 4. Zabilježiti vrijeme <br> 5. Ponoviti korake od 1 do 4 10 puta <br> 6. Izračunati prosječnu vrijednost |
|Očekivani rezultat| Prijava nebi smjela trajati duže od 3 sekunde |

||Testiranje kompatibilnosti|
|---|---|
|ID| TK_01 |
|Opis| Windows OS kompatibilnost |
|Preduvjeti| Aplikacija bi se trebala pokretati i izvršavati ispravno na Windows sustavima 8, 10 i 11. Operacijski sustavi trebaju biti ažurirani i aplikacija bi se trebala pokretati bez problema. Zamišljeno je da se aplikacija pokreće bez potrebe za dodatnim programima. |
|Popis testnih koraka| 1. Pokrenite aplikaciju <br> 2. Koristite aplikaciju i njezine funkcionalnosti <br> 3. Nadzirajte rad aplikacije na pojedinom operacijskom sustavu i bilježite ukoliko se dešavaju neuobičajene radnje. |
|Očekivani rezultat| Testirana aplikacija bi trebala biti kompatibilna s Windows operacijskim sustavima |
|ID| TK_02 |
|Opis| Kompatibilnost s mobilnom aplikacijom |
|Preduvjeti| Korisnici koriste mobilnu aplikaciju te se rezultati korištenja mogu vidjeti tijekom upravljanja desktop aplikacije |
|Popis testnih koraka| 1. Pokrenite aplikaciju <br> 2. Pregledavajte povremeno evidentirane događaje u sustavu <br> 3. Probajte upravljati sudionicima događaja te pratite što se dešava na mobilnoj aplikaciji <br> 4. Probajte dodavati ili uzeti uloge pojedinim korisnicima te pratite kako se radnje odražavaju na mobilnu aplikaciju |
|Očekivani rezultat| Mobilna i desktop aplikacija bi trebale biti kompatibilne te raditi usklađeno |
|ID| TK_03 |
|Opis| Kompatibilnost s bazom podataka |
|Preduvjeti| Aplikacija ima stalnu internetsku vezu te može komunicirati s bazom podataka |
|Popis testnih koraka| 1. Pokrenite aplikaciju <br> 2. Trebali biste se uspješno prijaviti s podacima samo onim koji su spremljeni u bazi podataka <br> 3. Pratiti i osvježavati podatke koji se čitaju iz baze <br> 4. Ubacivati nove informacije i podatke u bazu podataka te pratiti promjene na aplikaciji <br> 5. Nadzirati podatke u bazi promjenom podataka na aplikaciji |
|Očekivani rezultat| Baza podataka i aplikacija mogu uspješno komunicirati i mogu se vidjeti napravljene promjene |
|ID| TK_04 |
|Opis| Jezična kompatibilnost |
|Preduvjeti| Aplikacija ima stalnu internetsku vezu te može komunicirati s bazom podataka |
|Popis testnih koraka| 1. Pokrenite aplikaciju <br> 2. Prijavite se s korisničkim računom <br> 3. Otvorite profil <br> 4. Moguće je odabrati željeni podržani jezik sustava |
|Očekivani rezultat| Odabirom jezika aplikacije cijela aplikacija mijenja jezik |

||Testiranje upotrebiljivosti|
|---|---|
|ID| TU_01 |
|Opis| Pomoć kod korištenja (F1) |
|Preduvjeti| Korisnik se nalazi na formi po izboru |
|Popis testnih koraka| 1. Otvoriti do sada neotvorenu formu <br> 2. Pristisnuti F1 <br> 3. Zabilježiti ako se otovori PDF <br> 4. Ponavljati korake od 1 do 3 sve dok ne prođemo cijelu aplikaciju |
|Očekivani rezultat| Otvara se PDF na svim formama |
|ID| TU_02 |
|Opis| Pojavljivanje poruke o grešci  |
|Preduvjeti| Korisnik se nalazi na formi po izboru |
|Popis testnih koraka| 1. Izazvati poruku sa greškom kod unosa <br> 2. Provjeriti ako je poruka ispravna <br> 3. Ponavljati korake 1 i 2 za svaku grešku kod unosa <br> 4. Izračunati ako se svugdje pojavljuje poruka <br> 5. Izračunati koji je postotak pojavljivanja poruke o grešci |
|Očekivani rezultat| Poruka bi se trebala nalaziti na najmanje 80% grešaka kod unosa |

||Testiranje sigurnosti|
|---|---|
|ID| TS_01 |
|Opis| Brute-force attack |
|Preduvjeti| - |
|Popis testnih koraka| 1. Pokrenemo aplikaciju <br> 2. Unesi točno korisničko ime <br> 3. Unesi krivu lozinku <br> 4. Pritisni gumb prijavi se <br> 5. Ponovi ovo 4 puta |
|Očekivani rezultat| Račun sa unesenim korisničkim imenom bi se trebao zaključati zbog prevelikog broja pokušaja unošenja krivih lozinki |
|ID| TS_02 |
|Opis| Jačina lozinke |
|Preduvjeti| Prijavljeni ste u aplikaciju |
|Popis testnih koraka| 1. Projavi se u aplikaciju <br> 2. Pozicioniraj se na profil <br> 3. Kreiraj novu lozinku sa 4 znaka ili bez znakova <br> 4. Pritisni gumb spremi |
|Očekivani rezultat| Aplikacija bi trebala odbiti ovu promjenu i prikazati obavijest da je potrebno koristiti više znakova kod kreiranja nove lozinke |

## 4.1 Rezultati testiranja

<table>
  <tr>
    <td colspan="4" align="center">Testiranje performansi</td>
  </tr>
  <tr>
    <td>ID</td>
    <td>Opis</td>
    <td>Testirano od</td>
    <td>Status</td>
  </tr>
  <tr>
    <td>TP_01</td>
    <td>Pokretanje aplikacije</td>
    <td>Sebastijan Vinko</td>
    <td>Prošao</td>
  </tr>
  <tr>
    <td>TP_02</td>
    <td>Prijavljivanje u aplikaciju</td>
    <td>Sebastijan Vinko</td>
    <td>Prošao</td>
  </tr>
  <tr>
    <td>TP_03</td>
    <td>Generiranje izvještaja</td>
    <td>Sebastijan Vinko</td>
    <td>Prošao</td>
  </tr>
  <tr>
    <td>TP_04</td>
    <td>Pretraživanje događaja</td>
    <td>Sebastijan Vinko</td>
    <td>Prošao</td>
  </tr>
  <tr>
    <td colspan="4" align="center">Testiranje kompatibilnosti</td>
  </tr>
  <tr>
    <td>ID</td>
    <td>Opis</td>
    <td>Testirano od</td>
    <td>Status</td>
  </tr>
  <tr>
    <td>TK_01</td>
    <td>Windows OS kompatibilnost</td>
    <td>Dominik Josipović</td>
    <td>Prošao</td>
  </tr>
  <tr>
    <td>TK_02</td>
    <td>Kompatibilnost s mobilnom aplikacijom</td>
    <td>Dominik Josipović</td>
    <td>Prošao</td>
  </tr>
  <tr>
    <td>TK_03</td>
    <td>Kompatibilnost s bazom podataka</td>
    <td>Dominik Josipović</td>
    <td>Prošao</td>
  </tr>
  <tr>
    <td>TK_04</td>
    <td>Jezična kompatibilnost</td>
    <td>Dominik Josipović</td>
    <td>Prošao</td>
  </tr>
  <tr>
    <td colspan="4" align="center">Testiranje upotrebiljivosti</td>
  </tr>
  <tr>
    <td>ID</td>
    <td>Opis</td>
    <td>Testirano od</td>
    <td>Status</td>
  </tr>
  <tr>
    <td>TU_01</td>
    <td>Pomoć kod korištenja (F1)</td>
    <td>Sebastijan Vinko</td>
    <td>Prošao</td>
  </tr>
  <tr>
    <td>TU_02</td>
    <td>Pojavljivanje poruke o grešci</td>
    <td>Sebastijan Vinko</td>
    <td>Prošao</td>
  </tr>
  <tr>
    <td colspan="4" align="center">Testiranje sigurnosti</td>
  </tr>
  <tr>
    <td>ID</td>
    <td>Opis</td>
    <td>Testirano od</td>
    <td>Status</td>
  </tr>
  <tr>
    <td>TS_01</td>
    <td>Brute-force attack</td>
    <td>Karlo Mikec</td>
    <td>Pao </td>
  </tr>
    <tr>
    <td>TS_02</td>
    <td>Jačina lozinke</td>
    <td>Karlo Mikec</td>
    <td>Prošao </td>
  </tr>
</table>

# Zaključak

Nakon svih provedenih testova, možemo reći da je Event Buddy aplikacija uspješno prošla testiranje. Testovi svih glavnih funkcionalnosti uspješno su izvršeni što nam je ujedno bio i primarni cilj. Jedan nefunkcionalni test je pao, ne mogu se automatizirati svi dijelovi aplikacije zbog toga što je aplikacija dostupna i kao mobilna verzija i to je razlog zašto je provedeno manualno testiranje pojedinih dijelova. Potrebno je poraditi na sigurnosti aplikacije i uvesti dodatnu zaštitu korisničkog računa od brute-force napada. Pošto se radi o sigurnosti korisničkog računa aplikacija će biti vraćena development timu kako bi ugradili zaštitu od spomenutog napada prije isporuke aplikacije krajnjem korisniku.

 