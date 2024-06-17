# Analiza programskog koda
## Izračun metrika programskog koda

### EventRepository i Repository
![Screenshot_1](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/126573734/037d6f19-d2df-4526-a94f-31d9b2ea457d)
Ciklomatska složenost `EventRepository` klase je u redu budući da vrijednosti kompleksnosti svake metode ne prijelazi vrijednost 3. Apstraktna klasa Repository ne prijelazi vrijednost 2. Razina povezanosti klasa ne prelazi vrijednost 9. Na metodama povezanosti su velike jer se koriste generirane klase LinQ-a te je neke stvari potrebno obraditi kako bi se pročitali svi potrebni podaci iz baze podataka. Kod klase `Repository` metoda koja se ističe je `GetAll()` jer koristi upit. Niti jedna od klasa ne prelazi granicu linija koda od 200. U klasi `Repository` sve linije koda su unutar 15 linija koda dok su neke metode klase EventRepository prešle granicu od 15 linija po metodu, ali su unutar gornje granice od 25 linija koda. Metode koje imaju visok broj linija koda (preko 15) imaju kompleksniju strukturu budući da je za manipulaciju nekih entiteta potrebno iterirati po podacima. Izvršne linije koda imaju znatno manje vrijednosti od broja linija koda. Indeks održivosti za klase i metode klasa nalazi se u rasponu 20-100 što ukazuje na dobru održivost.

_Autor: Dominik Josipović_

### EventServices
![Screenshot_2](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/126573734/b6722c5c-1b3c-4c43-a74c-8a9b8c03c1e5)
Ciklomatska složenost metoda klase `EventServices` je većinom u vrijednosti 1 osim metode `UpdateEvent` koja za vrijednost ima 6. Razlog tomu je što metoda mora provjeravati podatke proslijeđenog događaja kako bi se osiguralo ispravno spremanje podataka u bazu. Razina nasljeđivanja klase je 1 budući da klasa ne nasljeđuje niti jednu drugu klasu. Povezanost klasa ne prelazi vrijednost 7 što ukazuje na umjerenu povezanost što je u redu. Broj linija koda nalaze se u rasponu do 15 linija osim metode `UpdateEvent()` koja za vrijednost ima 21 što je još uvijek u redu jer ne prelazi gornju granicu od 25 linija koda. Cijela klasa ima 101 liniju izvršnog koda što je također u redu. Indeks održivosti koda nalazi se u rasponu vrijednosti 20-100 što ukazuje na dobru održivost koda.

_Autor: Dominik Josipović_

### frmMain
![Screenshot_3](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/126573734/55521b09-e372-4bc2-98f1-987a0c3cc54b)
Ciklomatska složenost metoda klase frmMain ne prelazi vrijednost 5. Može se primijetiti kako je razina nasljeđivanja izrazito velika, vrijednost nasljeđivanja iznosi 8. Razina nasljeđivanja je definirana .NET okvirom radi načina kako je klasa definirana te sama implementacija klasa .NET-a ne ovisi o nama. Povezanost klasa je na metodama `RefreshGUI()` i `btnSearch_Click()` viša nego što bi trebala. Razlog tomu je što je `RefreshGUI()` metoda namijenjena da ponovno postavi cijelu formu u početno stanje što zahtijeva uključivanje dosta ostalih objekata drugih klasa i metoda. btnSearch_Click sadrži druge metode koje imaju kompleksnu strukturu i koriste ostale klase kako bi obradile pretraživanje događaja. Cijel klasa ima preko 200 linija izvornog koda. Uzrok domu je što klasa za korisničko sučelje ima dosta metoda i logike kako se što prikazuje te kako se podaci mijenjaju s obzirom na korisničke unose i ostale radnje. Metoda koja ima dosta linija koda je metoda `RefreshGUI()` koja ima 47 linija koda što prelazi gornju granicu od 25 linija. Razlog tomu je što bi logika promjena teksta elemenata sučelja trebala biti izdvojena u funkciju jer sadrži velik broj linija koda koje se koriste samo za tu radnju.

_Autor: Dominik Josipović_

### frmEventDetails
![Screenshot_4](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/126573734/38c4a63d-f479-4e77-a0f6-12ce6c3455ee)
Ciklomatska složenost metoda klase `frmEventDetails` ne prelazi vrijednost 3 što znači da je složenost koda u metodama u redu. Povezanost klasa većina metoda ima nisku razinu složenosti. Ističe se metoda `InitializeComponent()` koja ima vrijednost 31 što nije ovisno o programeru. Konstruktor klase i metoda frmEventDetails_Load() imaju za vrijednost povezanost klasa 6 iz razloga što postoji logika koja učitava podatke o određenom događaju. `RefreshGUI()` i `btnSaveClick()` metode imaju veliku povezanost iz razloga što se učitava postavljeni jezik prijavljenog korisnika, a prilikom spremanja promjena spremaju se podaci o događaju i računa se datum početka događaja. Dubina nasljeđivanja nije ovisna o programeru nego o .NET okviru. Linije izvršnog koda su u redu, poštuju gornju granicu od 25 linija osim metode `InitializeComponent()` koju se ne može modificirati. Iz tog razloga sama klasa ima dosta linija izvršnog koda. Indeks održivosti za sve metode je iznad 20.

_Autor: Dominik Josipović_

### frmParticipants
![Screenshot_5](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/126573734/bb3c4831-909f-4825-b51a-4a2765847660)
Ciklomatska složenost koda metoda je u redu, vrijednost ne prelazi granicu od 5. Razina nasljeđivanja klase nije do programera budući da se radi o .NET klasi za formu. Indeks održivosti je iznad 20 za svaku metodu što je u redu. Povezanost klasa je u redu, ističu se metode `RefreshGUI()` i `InitializeComponent()` kojima je vrijednost povezanosti veći od 20. Razlog tomu je što metoda `RefreshGUI()` sadrži linije koda koje skrivaju dijelove tablice u prikazu sudionika, prilagođavaju tablični prikaz ovisno o temi koja je izabrana i učitava prijevode korisnika. Većina metoda se pridržava gornje granice od 25 linija koda dok metoda `RefreshGUI()` ima daleko veći broj linija koda jer sadrži kod koji radi više stvari odjednom. Klasa ima 234 linije koda što je u redu budući da metoda `InitializeComponent()` ima 82 linije koda što ne ovisi o programeru.

_Autor: Dominik Josipović_

### Services
Ciklomatička složenost (eng. Cyclomatic complexity) – kod servisa najviša složenost dolazi do 5 što je na sredini granice za jednostavan i razumljiv kod. Što je i više nego prihvatljivo.<br>
Povezanost klasa (eng. Clas coupling) – kod servisa  6 klasa ima više od 10 povezanost klasa u PDFService-u što nije u redu, potrebno je smanjiti povezanost. U UserServices nalaze se dvije funkcije sa 9 i jedna sa 7, ali to nije potrebno mijenjati.<br>
Dubina nasljeđivanja (eng. Depth of inheritance) – kod servisa je vrijednost 1 što je optimalno.<br>
Broj linija izvornog i izvršnog koda (eng. Lines of Executable code) – kod servisa puno linija kod jedino se pojavljuje kod PDFPrintPage, a to je zbog toga što ručno upisujem na stranicu fiksne podatke, mislim da ovdje nije potrebno smanjivati linije koda, jer svakako bi se linija koda pretvorila u pozivanje metode, a to nema smisla.<br>
Indeks održljivosti (eng. Maintainability index) – kod servisa svugdje je vrijednost iznad 20 što označava dobru održljivost što znači da nema potrebe za promjenom.

![image](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/126497433/19f2936e-0cb0-4144-a0cb-feca09e02397)
![image](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/126497433/437d22fb-7cdf-4996-b6e2-10aa97ca30c9)

_Author: Sebastijan Vinko_

### Forme

Ciklomatička složenost (eng. Cyclomatic complexity) – kod formi najviša složenost je kao i kod servisa (5) što je prihvatljivo.<br>
Povezanost klasa (eng. Clas coupling) – kod formi RefreshGUI ima veliku vrijednost od 9 i 10, ali to nije potrebno mijenjat jer normalno da je povezani sa puno klasa jer on sve osvježava. Te se također pojavljuje InitializeComponent sa 15, 21 i 16 vrijednostima što se također ne mora rastavljati jer je to inicijaliziranje i normalno da je on povezan sa jako puno klasa.<br>
Dubina nasljeđivanja (eng. Depth of inheritance) – kod formi je 8 što je prevelika dubina nasljeđivanja, ali to se nema smisla smanjivati kod formi.<br>
Broj linija izvornog i izvršnog koda (eng. Lines of Executable code) – kod formi opet najviše vrijednosti imaju RefreshGUI i InitializeComponent te dodatna učitavanja forme. Kod btnSave ima 33 linija kod, ali to je zbog 4 if-a i 2 elseif-a i tu se dobiva puno linija koda, a zapravo se obrađuju samo 11 što mislim da je uredu.<br>
Indeks održljivosti (eng. Maintainability index) – kod formi također je svugdje vrijednost iznad 20 što označava dobru održljivost što znači da nema potrebe za promjenom

![image](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/126497433/f24f7e77-7469-496e-944a-d5910aad16f0)
![image](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/126497433/1a0aa584-272d-496a-8582-e376a438e8b5)
![image](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/126497433/3d1715a8-00a4-4c0c-aaae-892b360bf4d3)
![image](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/126497433/76f0909a-cab3-401a-ad13-6b8559f92421)

_Author: Sebastijan Vinko_ <br> <br>
Zadovoljan sam sa rezultatima, ekstremne vrijednosti su na očekivanim mjestima, gdje nije potrebno provesti promijene.<br> <br>
_Author: Sebastijan Vinko_

### BusinesLogicLayer (services)

**Ciklomatska složenost (Cyclomatic Complexity)** – prikazuje broj različitih putanja kojima je moguće proći kroz programski kod. U mojem primjeru razina kompleksnosti ne prelazi 2, te samim time ulazi u raspon 1 – 10 kojeg tumačimo kao “Jednostavan i lako razumljiv kod”.

**Povezanost klasa (Clas coupling)** – mjera koja pokazuje s koliko različitih klasa je neka klasa povezana. Unutar  UserService klase koje se tiču mojih funkcionalnosti imaju povezanost koja varira od 1 – 9, većina pripada u kategoriju niske razine povezanosti, dok dvije klase pripadaju umjerenoj razini povezanosti.  Unutar CategoryServices najviša ocjena povezanosti klase ima ocjenu povezanosti 6 što i nije toliko strašno i pripada u kategoriju umjerene razine povezanosti i možda bi se moglo napraviti neko poboljšanje, no nije nužno, ostale klase imaju povezanosti 1 – 2 što rezultira niskom razinom povezanost . Unutar RequestCategoryServices najviša ocjena povezanosti klasa iznosi 8, dok ostale ocjene variraju od 2 – 6 gdje nešto pripada u kategoriju niske razine povezanosti, dok su ocjene veće od 5 u kategoriji umjerene razine povezanosti. Ove ocjene su prihvatljive I nije ih potrebno mijenjati.

**Dubina nasljeđivanja (Depth of inheritance)** – unutar servisa ocjene nasljeđivanja su od 1 – 2 što predstavlja optimalnu dubinu nasljeđivanja.

**Broj linija izvornog I izvršnog koda (Lines of Executable code)** – Linije koda unutar UserServices unutar klasa kreću se od 1 – 17 što zadovoljava metodu palca i sve zajedno cijeli repozitorij ima 155 linija koda i zadovoljava princip jedne odgovornosti. Također ista je stvar i s CategoryServices i RequestCategoryServices koji oba zadovoljavaju kriterije.

**Indeks održivosti (Maintainability index)** – unutar UserService indeks održivosti veći je od 20 štoviše bliže je rezultatu 100 što sugerira na dobru održivost programskog koda. Također ista je situacija i unutar CategoryServices i RequestCategoryServices, rezultati su jako blizu rezultata 100.

![UserServices](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/100701428/dbae931c-ba5b-4bad-a683-49c107c25362)
![CategoryServices](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/100701428/2fa6724d-d0aa-4089-addb-74f8e4535eb0)
![RequestCategoryServices](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/100701428/af4cfe38-2e1e-4b6b-a7a3-d24e31e41825)

_Autor: Karlo Mikec_

### DataAccessLayer (repository)

**Ciklomatska složenost (Cyclomatic Complexity)** – Unutar sva tri repozitorija razina kompleksnosti se kreće od 1 do 6, gdje se unutar CategoryRepository javlja jedna razina kompleksnosti s ocjenom 6, što sve zajedno pripada u jednostavan i lako razumljiv kod.

**Povezanost klasa (Clas coupling)** –  Unutar UserRepository postoji jedna razina povezanosti s ocjenom 14 što nije dobro i potrebno je smanjiti povezanost, ostale ocjene variraju od 1 do 10 što može proći.

**Dubina nasljeđivanja (Depth of inheritance)** – Dubina nasljeđivanja u sva tri repozitorija iznosi 2, što se smatra optimalnom dubinom nasljeđivanja.

**Broj linija izvornog I izvršnog koda (Lines of Executable code)** – Broj linija koda klasa unutar svakog od tri repozitorija varira od 3 – 24 što se smatra optimalnim I nije potrebno raditi refaktoriranje i dekomponiranje.

**Indeks održivosti (Maintainability index)** – indeks održivosti klasa u sva tri repozitorija veći je od 20, što više bliže je broju 100, što sugerira dobrom održivosti programskog koda.

![UserRepository](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/100701428/443e5cfb-6504-4ccf-949d-175d860e1b1b)
![RequestCategoryRepository](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/100701428/c711988c-1fdd-47b9-8f9e-d52bc6ce16eb)
![CategoryRepository](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/100701428/3257ad90-f138-41b9-9f59-f1c4ec3a9368)

_Autor: Karlo Mikec_

### PresentationLayer (forme)
**Ciklomatska složenost (Cyclomatic Complexity)** – Razina kompleksnosti unutar sva tri repozitorija ne prolazi ocjenu 6, što nam poručuje da je jednostavan i lako razumljiv kod

**Povezanost klasa (Clas coupling)** – par klasa unutar repozitorija imaju ocjenu veću od 20, što nije dobro I treba smanjiti razinu povezanosti

**Dubina nasljeđivanja (Depth of inheritance)** –  dubina nasljeđivanja iznosi 8 što je prevelika dubina nasljeđivanja

**Broj linija izvornog I izvršnog koda (Lines of Executable code)** – broj linija nekih klasa prelazi 140+ ali to je kod InitializeComponent I kod RefreshGUI pa ja to ne bi dirao, ostale klase zadovoljavaju kriterije da imaju do najviše 25 linija koda.

**Indeks održivosti (Maintainability index)** – indeks održivosti je pozitivno visok i veći je od 20, što sugerira dobrom održivosti programskog koda

![frmProfil](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/100701428/7a684f43-1cf0-46f3-a22b-fa866aab3635)
![frmLogin](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/100701428/f73dbd9f-f50d-49c4-84b3-cb86485eec02)
![frmCategory](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/100701428/6d9eb4af-e2da-4b05-8f6e-985443a4230e)

_Autor: Karlo Mikec_

## Automatizirana recenzija programskog kôda
![Screenshot_6](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/126573734/150fa62f-972e-4320-9f34-f5e58838361f)
Automatizirana recenzija ne prikazuje nikakve greške u kodu. Većinom su upozorenja i informacije o pravilnom imenovanju metoda. U upozorenjima možemo vidjeti upozorenje za zakomentiranu liniju koda te upozorenja kako u varijablu može doći do null vrijednosti. U varijablu ne može moći null vrijednost ukoliko aplikaciju koristi jedan korisnik jer je napravljeno tako da se događaj pretražuje ako već postoji u bazi. Informacije o pravilnom imenovanju tiču se metoda koje se aktiviraju na događaj klika gumba te su nazvane prema imenima gumba koji počinju malim slovom te zato i njihove metode koje se aktiviraju na događaj klika počinju malim slovom. Tave greške nije potrebno ispravljati te je odlučeno da se kod ne mijenja.

_Autor: Dominik Josipović_

Automatizirana recenzija pokazala je samo upozorenja vezana uz imenovanje varijabli i metoda. Sugestije su vezane uz pravilno imenovanje varijabli i moguće null vrijednosti, no kako je aplikacija namijenjena administratoru, null vrijednosti nisu problem. Metode za koje su javljena upozorenja, imenovane su prema elementu na koji se vežu, a to su većinom gumbovi i zbog toga počinju malim slovom. Tim je odlučio da ne mijenja ta imena jer ne utječu na integritet aplikacije.

_Autor: Karlo Mikec

# Jedinično testiranje
![Screenshot_9](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/126573734/ee6ce9e4-c191-4069-b13e-6fb0c05fa49a)

_Autor: Dominik Josipović_

![Screenshot_7](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/126573734/fe0a1486-9a17-41cb-b1f2-259a2a228d1d)

_Autor: Dominik Josipović_

![image](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/126497433/fa863062-66e4-4a19-9118-bb0a67cc81b2)

_Author: Sebastijan Vinko_

![image](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/126497433/ec3372ba-e570-4061-8111-4defe35979fd)

_Author: Sebastijan Vinko_

![image](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/126497433/050d6b09-a0bc-4970-82d1-00c0dc882366)

_Author: Sebastijan Vinko_

![image](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/126497433/b783999b-abf3-4477-af9a-dffe12a1bbb3)

_Author: Sebastijan Vinko_

![image](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/100701428/a1a6eb54-e7eb-4b96-9eb9-51ca52c3ebcc)

_Author: Karlo Mikec_

![image](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/100701428/4fac8706-4b03-4c65-b4bf-7226a3bee457)

![image](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/100701428/163535d4-3380-45a0-b561-120714be4ad6)

_Author: Karlo Mikec_

![image](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/100701428/975bf082-34f8-460b-a123-1fc8a60f64ec)

![image](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/100701428/57cba435-31d4-4b36-9f03-6c2a2278f26b)

_Author: Karlo Mikec_

![image](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/100701428/8f790827-4a79-4be9-8f4e-9a9c458db4e0)

![image](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/100701428/ad63f690-5194-43e5-93e4-4ad6cdbbd5e1)

_Author: Karlo Mikec_

# Integracijsko testiranje

![Screenshot_10](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/126573734/7e64b31c-48ea-429e-bc53-43d0a27e22ce)

_Autor: Dominik Josipović_

![image](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/126497433/e38c0ec3-09d7-486d-bc2f-a36fa8ff30d6)

_Author: Sebastijan Vinko_

![image](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/126497433/7fb28cf1-ba2e-493c-bc82-bf3ffc35cdb5)

_Author: Sebastijan Vinko_

![image](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/100701428/c339be5d-b09c-4c98-9580-7e1563147873)

_Author: Karlo Mikec_

![image](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/100701428/dc7f4eeb-469d-49f9-8fa3-7de0c349e0df)

_Author: Karlo Mikec_

![image](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/100701428/bb608058-2691-4d80-8e9a-afa77370f5bb)

_Author: Karlo Mikec_

![image](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/100701428/e7e74485-3143-4f7d-8a6d-d3c8a3125a6d)

_Author: Karlo Mikec_


# Implementacija nove funkcionalnosti
## Dodavanje događaja
Korišten je TED pristup. Izabrao sam ovaj pristup iz razloga što se implementira jednostavna funkcionalnost dodavanja događaja. Korištenjem ove metode funkcionalnost je uspješno dodana i napravljena. GitHub Copilot napravio je odličan posao gdje je generirao kod za dodavanje događaja u bazu gdje je bilo potrebno koristiti ChatGPT kako bi se uspješno napisao kod.

![image](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/126573734/926c91ad-3feb-43b0-978f-d12582cb8b5c)

Copilot je odlično izgenerirao kod za servis za dodavanje događaja kao i testne slučajeve gdje je većinu njih napisao potpuno sam bez prevelike potrebe za ručnom intervencijom. Bilo je potrebno napisati 2 testa s malim refaktoriranjem, a kasnije je generirao testove koje nije bilo potrebno ispravljati.

![Screenshot_13](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/126573734/e146b475-cdad-487e-9e49-1905668bf334)
![Screenshot_14](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/126573734/d34c1477-ec61-4d56-9f1c-2a60eec25f5b)


Osim što je ChatGPT napisao kod za dodavanje događaja u bazu, davao je i dobre ideje novih funkcionalnosti koje su bile prekomplicirane za implementirati. Predložio je funkcionalnost personaliziranog prikaza događaja. Nakon što sam predložio funkcionalnost dodavanja događaja odmah je predložio podatke koji bi se morali spremati u bazu.

![image](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/126573734/398b3cc8-d70c-41ae-8772-ecaee41f1007)
![image](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/126573734/540abafc-0d1d-4138-b4a6-08665fa0cdb9)


ChatGPT je izgenerirao ideje za provođenje testova gdje je predložio neke testne slučajeve za testiranje funkcionalnosti. Svi testovi koji su napravljeni za funkcionalnost dodavanja događaja preuzeti su s ChatGPT-a.

![image](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/126573734/ed74554f-c181-4edd-a598-1aba2489878f)

_Autor: Dominik Josipović_

Koristio sam TED pristup. Iz razloga što sam bolje upoznat sa tim pristupom nego sa TDD. Imao sam dobro iskustvo jer sam već iskusan u ovom pristupu. GitHub Copilot mi je pomogao sa pisanjem programske logike, ali vjerujem da mogu i sam napisati programsku logiku. <br>

Kod ChatGPT-a rekao sam što želim te sam mu poslao sav kod koji se koristi kod implementacije dodavanja novog korisnika. <br>
_Author: Sebastijan Vinko_ <br>

![image](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/126497433/d60f39d1-e302-4dec-9d18-44fc6c08064c)<br>
_Author: Sebastijan Vinko_ <br>

ChatGPT mi je odgovorio sa idejama za testne slučajeve, ali mi je dao i programski kod za testove. <br>
![image](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/126497433/a1f8f0f9-a62b-4f3b-875f-bbbac635e2db)<br>
![image](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/126497433/24ec7992-d25f-4682-b639-0f961160761b)<br>
_Author: Sebastijan Vinko_ <br>

Zatim sam ga zamolio da makne SetUp() jer to bi značilo da bi trebao mijenjati sve ostale testove. <br>
![image](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/126497433/dc91216e-6642-4338-be09-ebd0cfdb85f6)<br>
_Author: Sebastijan Vinko_ <br>

Greška je što je on stavio [Test] a ne  [Fact] te AreEqual ne postoji. <br>
![image](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/126497433/90eb336f-0958-4d8f-93fa-38c716f0d6fc)<br>
_Author: Sebastijan Vinko_ <br>

Zatim nemogu pristupiti repo zbog razine pristupa pa sam samo zamijenio existingUsername sa „admin“ <br>
![image](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/126497433/577b0283-b7df-4351-8d4e-d355b3ec05c7)<br>
_Author: Sebastijan Vinko_ <br>

Većina testova kod prvog pokretanja je prošlo, a 2 nisu. Naravno nisu prošli iz razloga što je jedan prošao i dodao Ivan Ivić i svi ostali su nakon tog padali. <br>
![image](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/126497433/21afc782-3839-42bb-b491-c8a4485b9c8c)<br>
_Author: Sebastijan Vinko_ <br>

Nakon ponovnog pokretanja naravno svi tri padaju jer već postoji korisnik, trebalo bi sada makivati korisnika prije pokretanja testova i promijeniti imena kako bi svi mogli proći ako se pokrenu istovremeno. <br>
![image](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/126497433/e7792119-16f3-423d-922a-ff0a1e042520)<br>
_Author: Sebastijan Vinko_ <br>

Te sam morao promijeniti Passw@rd123 u Passw@rd jer lozinki je maximalna dužina 10.<br>
![image](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/126497433/daa673b2-eab1-4296-a3ee-9d9ce7d8cb65) <br>
_Author: Sebastijan Vinko_ <br>

Sve u svemu ChatGPT je dobar, ali jedino je dobar za davati ideje svakako i njega treba ispravljati nekad jedino ako opet postavimo upit da nam ispravi grešku koju je on napravio. <br>
_Author: Sebastijan Vinko_

## Izmjena imena korisnika
ChatGPT predložio mi je koju bi novu funkcionalnost mogao implementirati u EventBuddy aplikaciji. Predložio mi je da dodam na profilu dio gdje korisnik može promijeniti svoje ime u aplikaciji.

![image](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/100701428/236d9cc6-22fa-4031-9231-64f4880ae8a5)
_Author: Karlo Mikec_

Dalje sam koristio GitHub Copilot za modificiranje postojećeg koda. Prvo je na formu dodan još jedan textbox gdje će korisnik unositi svoje ime. Unutar metode btnSave_Click dodano je sljedeće:

![image](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/100701428/dd78daae-9733-400e-a9d3-ec3428742e6f)
_Author: Karlo Mikec_

Zatim modificirana je metoda updateUserDetails:

![image](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/100701428/98c0f7ff-fd57-473d-8609-d2ba9ed942a0)
_Author: Karlo Mikec_

Ovim promjena, korisnik kada unese novo ime u polje za unos imena, njegovo novo ime zajedno s lozinkom biti će pohranjen u bazu podataka.
Napisan je unit test za novu funkcionalnost koji je uspješno prošao. Također napravljen je i integracijski test.

![image](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/100701428/ad9ca4a5-bd7e-4040-98f6-3e7f1e303bf2)

![image](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/100701428/9d6e36fc-4bbb-4be2-b927-577ced0851ef)
_Author: Karlo Mikec_

Moje iskustvo s korištenjem ChatGPTa je vrlo pozitivno. Daje dobre prijedloge i dobra je pomoć npr. kada treba razriješiti neki error. Također pozitivno iskustvo imam i s GitHub Copilotom, jer stvarno predlaže dobar kod koji mi je potreban u tom trenutku ili predloži kod kojem su potrebne manje izmjene ili prilagodbe. Svakom novijom verzijom ChatGPT je sve moćniji i treba ga iskoristiti za vlastiti napredak.
_Author: Karlo Mikec_

