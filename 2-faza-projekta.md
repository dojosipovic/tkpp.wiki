# Analiza programskog koda
## Izračun metrika programskog koda
### EventRepository i Repository
![Screenshot_1](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/126573734/037d6f19-d2df-4526-a94f-31d9b2ea457d)
Ciklomatska složenost `EventRepository` klase je u redu budući da vrijednosti kompleksnosti svake metode ne prijelazi vrijednost 3. Apstraktna klasa Repository ne prijelazi vrijednost 2. Razina povezanosti klasa ne prelazi vrijednost 9. Na metodama povezanosti su velike jer se koriste generirane klase LinQ-a te je neke stvari potrebno obraditi kako bi se pročitali svi potrebni podaci iz baze podataka. Kod klase `Repository` metoda koja se ističe je `GetAll()` jer koristi upit. Niti jedna od klasa ne prelazi granicu linija koda od 200. U klasi `Repository` sve linije koda su unutar 15 linija koda dok su neke metode klase EventRepository prešle granicu od 15 linija po metodu, ali su unutar gornje granice od 25 linija koda. Metode koje imaju visok broj linija koda (preko 15) imaju kompleksniju strukturu budući da je za manipulaciju nekih entiteta potrebno iterirati po podacima. Izvršne linije koda imaju znatno manje vrijednosti od broja linija koda. Indeks održivosti za klase i metode klasa nalazi se u rasponu 20-100 što ukazuje na dobru održivost.
# Jedinično testiranje
![Screenshot_9](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/126573734/ee6ce9e4-c191-4069-b13e-6fb0c05fa49a)

_Autor: Dominik Josipović_


![Screenshot_7](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/126573734/fe0a1486-9a17-41cb-b1f2-259a2a228d1d)

_Autor: Dominik Josipović_
# Integracijsko testiranje
![Screenshot_10](https://github.com/foivz/tkipp24-projects-djosipovi-svinko-kmikec/assets/126573734/7e64b31c-48ea-429e-bc53-43d0a27e22ce)

_Autor: Dominik Josipović_