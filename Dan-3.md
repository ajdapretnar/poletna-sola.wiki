**Kaj smo počeli?**

* Kaj je klasifikacija in kako deluje?
* Dve metodi za klasifikacijo:
    - po pogojih (odločitveno drevo)
    - po podobnosti (najbližji sosedi)
* Pretvorba besedil z Bag of Words modelom (en stolpec je ena beseda)
* Primerjava klasifikatorjev.
* Kako deluje napovedovanje najboljših vizualizacij v Scatter Plotu (Rank Projections)?


**Kako deluje odločitveno drevo?**

Imamo podatke o mornarju, ki včasih gre ribarit in včasih ne. Njegova odločitev temelji na sledečih pogojih: ali je sončno ali ne, ali ima družbo ali ne ter kako vetrovno je. Drevo nam pove, kateri je najpomembnejši pogoj, glede na katerega bo šel mornar ribarit. Recimo, da je to sonce. Če je sončno, bo v 70% šel ribarit, če pa je oblačno, bo v 60% ostal doma. Nato gremo po drevesu naprej. Recimo, da je sončno. Kaj pa tistih ostalih 30% primerov, kjer ni šel ribarit, kljub temu, da je sončno? Pogledamo naslednji pogoj: ali ima družbo. Če je ni imel družbe, recimo da ni šel ribarit, kljub temu, da je bilo sončno. Tako smo že zgradili novo vejo drevesa. Taka drevesa lahko hitro zrastejo, saj imamo včasih mnogo pogojev, glede na katere se odločamo.

![](http://i.imgur.com/EVMAlmv.png)



**Kako delujejo najbližji sosedi?**


Druga metoda išče podobnosti med primeri. Uporabniki Ana, Peter, Miha in Sonja so tako ocenili sledeče filme:

|   |  Matrica | Titanik  | Batman  | Star Trek  |
|---|---|---|---|---|
| Ana  | 2  | 5  | 3  | 1  |
| Peter  | 5  | 2  | 3  | 4  |
| Miha  | 3  | 4  | 3  | 1  |
| Sonja  | 5  | 2  | 5  | 2  |


Katera dva para sta si najbolj podobna? Izgleda da Ana in Miha ter Peter in Sonja. Medtem ko je prvi par bolj navdušen nad romantičnimi dramami, je drugemu bolj všeč znanstvena fantastika. Tako smo po podobnosti dobili dve skupini. Če bi torej želeli vedeti, ali bo film Revni milijonar bolj všeč prvemu ali drugemu paru, bi ga najverjetneje priporočili Ani in Mihu.



**Bag of Words**

Zopet smo vzeli naše Facebook podatke. Tokrat smo želeli pogledati, kaj nam lahko povedo naše besedilne objave. Zato, da lahko računalnik dela z besedili, mu jih moramo podatki v obliki, ki jo računalnik razume: v številkah. Besede lahko pretvorimo v številke na preprost način - za vsako besedo povemo, ali je v stavku ali ne.


|   |  kako | lepa  | roža | ana  | je | ovenela  |
|---|---|---|---|---|---|---|
| Kako lepa roža! | 1 | 1  | 1  | 0  | 0  | 0  |
| Ana je lepa.  | 0  | 1  | 0  | 1  | 1  | 0  |
| Roža je ovenela.  | 0  | 0  | 1  | 0  | 1  | 1  |

S tako tabelo potem programi lahko operirajo. Npr. če imamo zraven še stolpec s podatki, kdo je napisal kakšno besedilo ali izrekel kakšen stavek, potem lahko na podlagi besedo povemo, čigav stavek je kateri. Npr. Miha je zaljubljen v Ano in jo neprestano omenja. Če se torej v besedilu pogosto pojavlja Ana, je besedilo najverjetneje napisal Miha.


**Primerjava klasifikatorjev**

Različni klasifikatorji so primerni za različne podatke! To je zelo pomembno! Ni enega samega najboljšega klasifikatorja. Zato moramo znati oceniti, kateri klasifikator je najprimernejši za naše podatke. Ena takih mer je klasifikacijska točnost, ker merimo razmerje med pravilno napovedanim razredom in številom vseh primerov. Če smo torej pravilno napovedali 4 primere od 5, je torej naša klasifikacijska točnost 4/5 oz. 80%. Poznamo pa še druge mere točnosti, ki jih najdemo v widgetu Test & Score. Napačno klasificirane primere potem pogledamo v Confusion Matrix widgetu (Matrika zmot).



