# Analiza programskog koda
## Izračun metrika programskog koda

### EventRepository i Repository
![Screenshot_1](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/126573734/037d6f19-d2df-4526-a94f-31d9b2ea457d)
Ciklomatska složenost `EventRepository` klase je u redu budući da vrijednosti kompleksnosti svake metode ne prijelazi vrijednost 3. Apstraktna klasa Repository ne prijelazi vrijednost 2. Razina povezanosti klasa ne prelazi vrijednost 9. Na metodama povezanosti su velike jer se koriste generirane klase LinQ-a te je neke stvari potrebno obraditi kako bi se pročitali svi potrebni podaci iz baze podataka. Kod klase `Repository` metoda koja se ističe je `GetAll()` jer koristi upit. Niti jedna od klasa ne prelazi granicu linija koda od 200. U klasi `Repository` sve linije koda su unutar 15 linija koda dok su neke metode klase EventRepository prešle granicu od 15 linija po metodu, ali su unutar gornje granice od 25 linija koda. Metode koje imaju visok broj linija koda (preko 15) imaju kompleksniju strukturu budući da je za manipulaciju nekih entiteta potrebno iterirati po podacima. Izvršne linije koda imaju znatno manje vrijednosti od broja linija koda. Indeks održivosti za klase i metode klasa nalazi se u rasponu 20-100 što ukazuje na dobru održivost.

### EventServices
![Screenshot_2](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/126573734/b6722c5c-1b3c-4c43-a74c-8a9b8c03c1e5)
Ciklomatska složenost metoda klase `EventServices` je većinom u vrijednosti 1 osim metode `UpdateEvent` koja za vrijednost ima 6. Razlog tomu je što metoda mora provjeravati podatke proslijeđenog događaja kako bi se osiguralo ispravno spremanje podataka u bazu. Razina nasljeđivanja klase je 1 budući da klasa ne nasljeđuje niti jednu drugu klasu. Povezanost klasa ne prelazi vrijednost 7 što ukazuje na umjerenu povezanost što je u redu. Broj linija koda nalaze se u rasponu do 15 linija osim metode `UpdateEvent()` koja z vrijednost ima 21 što je još uvijek u redu jer ne prelazi gornju granicu od 25 linija koda. Cijela klasa ima 101 liniju izvršnog koda što je također u redu. Indeks održivosti koda nalazi se u rasponu vrijednosti 20-100 što ukazuje na dobru održivost koda.


### frmMain
![Screenshot_3](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/126573734/55521b09-e372-4bc2-98f1-987a0c3cc54b)

# Jedinično testiranje
![Screenshot_9](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/126573734/ee6ce9e4-c191-4069-b13e-6fb0c05fa49a)

_Autor: Dominik Josipović_


![Screenshot_7](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/126573734/fe0a1486-9a17-41cb-b1f2-259a2a228d1d)

_Autor: Dominik Josipović_
# Integracijsko testiranje
![Screenshot_10](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/126573734/7e64b31c-48ea-429e-bc53-43d0a27e22ce)

_Autor: Dominik Josipović_