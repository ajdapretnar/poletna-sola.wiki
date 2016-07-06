**Kaj smo počeli?**

* Matrična faktorizacija
* Priporočilni sistemi.
* Sestavljanje in izrisovanje mrež.
* Analiza podobnosti slik z ImageAnalytics add-onom.


**Matrike**

Za razumevanje podatkovnega rudarjenja je kljub vseemu potrebno znati nekaj matematike. Zlasti je pomembno razumeti, kako operiramo s podatki. Zato smo si pogledali osnove matematičnih operacij z matrikami.

Matrike v bistvu niso čisto nič drugega kot tabele - zapisi vrednosti v vrsticah in stolpcih. Primer matrike:

![](http://i.imgur.com/ycXzus9.png)


Z matrikami lahko izvajamo tudi matematične operacije. Npr. lahko jih seštevamo, odštevamo in množimo. Množenje je v našem primeru najpomembnejše. Princip je preprost. Imamo npr. dve matriki. Matrika A ima velikost 3x2, matrika B pa 2x3.

![](http://i.imgur.com/STYDw9w.png)


Njun produkt bo velikosti 3x3. Vsako polje v matriki, pa bo vsota produktov vrednosti stolpcev in vrstic. Se sliši zakomplicirano? Ni zares. Za polje 1,1 bomo vzeli vrstico 1 iz matrike A in stolpec 1 iz matrike B. Torej 1, 3 iz A in 1, 2 iz B. Nato sledimo formuli:

_prva vrednost prve vrstice iz matrike A krat prva vrednost prvega stolpca iz matrike B (1 * 1)_  
_plus_  
_druga vrednost prve vrstice iz matrike A krat druga vrednost prvega stolpca iz matrike B (3 * 2)_  
 
1 * 1 + 3 * 2 = 1 + 6 = 7


Podobno storimo za matrike različnih velikosti. Obstaja le en pogoj. Širina matrike A mora biti enaka višini matrike B! Z drugimi besedami - število stolpcev prve matrike mora biti enako številu vrstic druge matrike.

Končni rezultat našega množenja je torej:

![](http://i.imgur.com/2HcQsOB.png)


**Priporočilni sistemi**

Priporočilne sisteme uporablja cela vrsta spletnih aplikacij - Facebook za prikaz oglasov in nove prijatelje, YouTube za priporočanje posnetkov, Netflix za priporočanje filmov...

Ideja v ozadju je preprosta. Imamo celo kopico uporabnikov, za katere vemo določene lastnosti. Npr. imamo tabelo uporabnikov, ki so ocenjevali filme.

| | Matrica | Titanik | Star Wars |
|---|---|---|---|
| Uporabnik 1 | 4 | 2 | 5 |
| Uporabnik 2 | 1 | 5 | 3 |
| Uporabnik 3 | 3 | 4 | 2 |
| Uporabnik 4 | 1 | 4 | 2 |

itd. O tem smo že govorili pri iskanju podobnosti. Takrat smo iskali najpodobnejšega uporabnika. Kaj pa, če filma še nismo ocenili? Imamo torej delno prazno matriko.


| | Matrica | Titanik | Star Wars |
|---|---|---|---|
| Uporabnik 1 | 4 | 2 | 5 |
| Uporabnik 2 | 1 | 5 | 3 |
| Uporabnik 3 | 3 | 4 | 2 |
| Uporabnik 4 | 1 | 4 | ? |


Kako bi Uporabnik 4 najverjetneje ocenil film Star Wars, če upoštevamo, da prej nismo videli njegove ocene? Zopet pogledamo najpodobnejšega uporabnika, ki je v našem primeru Uporabnik 2. Ta je Star Wars ocenil s 3, zato bo zelo verjetno Uporabnik 4 podobno ocenil film. Recimo torej, da kot najverjetnejšo določimo oceno 3.

| | Matrica | Titanik | Star Wars |
|---|---|---|---|
| Uporabnik 1 | 4 | 2 | 5 |
| Uporabnik 2 | 1 | 5 | 3 |
| Uporabnik 3 | 3 | 4 | 2 |
| Uporabnik 4 | 1 | 4 | **3** |

Zmotili smo se za 1 oceno, kar pa ni presenetljivo. Imamo namreč premalo podatkov, da bi lahko bolje napovedali. V resničnem življenju pa imamo mnogokrat ogromno tabelo z velikim številom neznanih vrednosti (npr. uporabnik je pogledal zgolj 150 filmov od 10,000).


Za določanje najverjetnejših ocen potrebujemo postopek, ki je nasproten matričnemu množenju. Rečemo mu _matrična faktorizacija_ - kot da bi iskali prafaktorje v matriki. S tem iščemo neke bolj abstraktne podatke o uporabnikih (npr. tipične uporabnike ali pa filmske zvrsti). Glede na to potem poskušamo sestaviti najboljši približek originalne matrike, ne da bi poznali končne vrednosti. S približkom dobimo potencialne ocene uporabnika in lahko mu priporočimo film, ki bo najverjetneje ocenjen najvišje.



**Raziskovanje mrež**
S pomočjo Twitter widgeta smo najprej pridobili podatke, ki nas zanimajo. Npr. iščemo soomembne igralcev na evropskem nogometnem prvenstvu Euro2016. Kot poizvedbo navedemo #Euro2016 (ali pa brez hashtaga) in pridobimo podatke. Nato jih s skripto net_twitter.py pretvorimo v mrežo. Seveda moramo skripti podati tudi informacije, katere omembe nas zanimajo. To imamo shranjeno v datoteki euro2016.txt, kjer v vsako vrstico navedemo ime osebe, ki nas zanima.


Skripto poženemo s `python net_twitter.py euro2016.tab euro2016.txt name`. Name naj bo ime stolpca iz datoteke euro2016.txt, kjer smo navedli imena igralcev.


Dobimo novo datoteko euro2016.net, ki je naša datoteka z mrežo. Naložimo jo v Network File in pogledamo v Network Explorer.



Dodatne informacije o postopku za pridobivanje podatkov dobite [tukaj](https://github.com/ajdapretnar/poletna-sola/blob/master/Networks/README.networks.md).
