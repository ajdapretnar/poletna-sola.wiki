# Poletna šola 2016: Kaj nam povedo družabna omrežja?

Poletna šola podatkovnega rudarjenja s programom Orange na podatkih z družabnih omrežij.

## Dan 1:

**Kaj smo počeli?**
* Osnove programa Orange in podatkovnega rudarjenja. Program prosto dostopen na [Orange Biolab](https://orange.biolab.si). 
* Pregled podatkov iz vprašalnika. 
* Sestavljanje shem, vizualizacije.
* Uporaba Feature Constructor widgeta.

Sestavljanje shem na podatkih _iris.tab_ (podatki pridejo z Orangem, naložimo jih s File widgetom). Pogledali smo si Scatter Plot, Box Plot, Distributions, Data Table.

![](http://i.imgur.com/yqO3Syv.png?1)

Sestavljanje shem na podatkih iz _vprašalnika_ (podatke najdemo v Poletna šola - Vprašalnik - [Kaj nam lahko povedo družabna omrežja](https://github.com/ajdapretnar/poletna-sola/blob/master/Vpra%C5%A1alnik/Kaj%20nam%20lahko%20povedo%20dru%C5%BEabna%20omre%C5%BEja.csv)). Pogledali smo Box Plot (osnovna statistika, povprečje, mediana), Data Table, Sieve Diagram (zanimive kombinacije stolpcev, odstopanja od pričakovane vrednosti), Select Rows (izberemo primere iz podatkov glede na kriterij), Select Columns (izberemo stolpce iz podatkov), Distances (izračunamo podobnost med primeri ali stolpci), Distance Map (prikazana podobnost med podatki z barvnimi kvadrati), Distance Matrix (številčno prikazana podobnost med podatki), Hierarchical Clustering (poiščemo skupine podobnih prijateljev in jih vidimo v drevesu).

Shemo, ki smo jih sestavili v Feature Constructorju, najdete [tu](https://github.com/ajdapretnar/poletna-sola/blob/master/Vpra%C5%A1alnik/feature-constructor-vprasalnik.ows). Lahko jo naložite v Orange in pogledate.


**Primer stavkov za Feature Constructor (v Pythonu):**

`'Facebook' in Katera_družabna_omrežja_uporabljaš_`

Vrni mi 1, če je v tekstu beseda Facebook, sicer 0. Dobimo nov stolpec Facebook, kjer je vrednost 1, če človek uporablja Facebook, sicer je vrednost 0.

`Matrica__Matrix__1999_ if Matrica__Matrix__1999_ != 0 else None`

Vrni mi vrednost polja Matrica__Matrix__1999_, v primeru da to polje ni enako 0, sicer mi vrni vprašaj (?).


**Vprašanja:**
- Kako ločimo med vrstami perunik (irisa)?
- Kaj je aritmetična sredina? Kaj je mediana? Kakšna je razpršenost podatkov? Kaj nam to pove o podatkih?
- S katerimi vizualizacijami najlažje vidimo posebnosti v podatkih?
- Katere kombinacije atributov (lastnosti) so najbolj zanimive?
- Kakšen je pomen ničel v podatkih iz vprašalnika (stolpci o filmih)?
- Kako izračunamo podobnosti med uporabniki? (Manhattanska razdalja in druge)
- Kako razdelimo uporabnike v skupine?

_p.s. Sepal so čašni listi, petal pa venčni._ :smile: 

# Dan 2

**Kaj smo počeli?**
- Prenesli smo Facebook podatke. (Prijaviš se na Facebook - klikneš trikotnik zgoraj desno - Settings - spodaj po General Account Settings klikneš na 'Download a copy of your Facebook data.'.
- Pogledali smo si strukturo HTML-ja.
- Spoznali smo Regexe in jih uporabili v programu.
- Raziskali smo podatke v Orangeu (Box Plot, Distributions, TimeSeries Add-on: As Timeseries - Aggregate - Line Chart)


**HTML**

Je jezik, v katerem so napisane spletne strani. Mi smo ga spoznali preko naših podatkov s Facebooka, saj smo vsebino naše časovnice (Timeline) dobili v formatu .htm. Html ima čisto na vrhu glavo, `<head>`, kjer povemo stvari o dokumentu. Nato lahko tam najdemo še cel kup stvari, recimo `<title>` in kakšne oblikovne elemente v .css formatu. Najbolj pa nas zanima `<body>`, ki je vsebina našega dokumenta.

Ugotovili smo tudi, da so naši podatki ujeti med `<p>` in `</p>`. P označuje odstavek (po angleško 'paragraph'). Torej vsaka naša objava se nahaja v svojem odstavku. Znotraj samega odstavka pa imamo 3 stvari, ki so ponavadi ujete v oznako `<div>` (ang. division oz. razdelek). V prvem razdelku imamo vedno datum in uro objave. V drugem razdelku, ki NI ujet v `<div>`, najdemo akcije (npr. 'Janez Novak je dodal sliko v album: Poletna šola'). Zadnji razdelek pa je komentar oz. besedilo z naše časovnice (naša objava, objava prijateljev na naš zid ali komentar na sliko).


Html smo ''[sparsali](https://en.wikipedia.org/wiki/Parsing)'' oz. izluščili iz teksta s pomočjo [programa](https://github.com/ajdapretnar/poletna-sola/blob/master/Facebook/get-facebook-data.py). 


**Regularni izrazi ali regexi ali pravila, po katerih iščemo po tekstu:**

`"(.*?) and (.*?) are now friends\.": ("friends", 1)`

(Jaz) in (moj prijatelj) sta sedaj prijatelja\. Torej iščemo ujemanje z nečim nedefiniranim ((.*)) + 'and' + nedefinirano + 'are now friends.' Če se besedilo ujema, dodamo v stolpec 'tags' oznako 'friends' in izluščimo še drugo ujemanje po vrsti. Računalničarji namreč štejemo od ničle, zato smo zraven 'friends' napisali 1. :smile: To oznako damo v stolpec 'objects'.

`"(.*) added a new photo to the album\: ([^.]*)\.(.*)": ("photos", 1)`

Tukaj ujemamo tri neznane stvari. Najprej imamo svoje ime, nato ime albuma (do pike!) in nato še komentar na album. [^.] tale hecko pomeni 'ujemaj mi vse do pike, ampak brez pike'. Nato napišemo piko z \. in nato dodamo še neznan komentar z (.*).

`"(.*) updated (.*)\.": ("update", "")`

Pri tem regexu ne bom izluščili ničesar (če nas recimo nič specifičnega ne zanima), zato napišemo "".

`"(.*) shared a photo to your Timeline\.": ("share", 0)`

Za konec smo našli tudi primer, ko pa želimo izluščiti prvo stvar, ki se ujema. Zato napišemo 0, saj kot smo rekli, računalničarji štejemo od 0.

Več o Regexih najdeš [tukaj](http://regexr.com/).


**Uporaba v Orangeu**

Gremo v našo mapo, kjer imamo shranjene podatke s Facebooka (kjer imamo index.htm). Zraven prilepimo naš program get-facebook-data.py. Držimo shift in v mapi uporabimo desni klik. Odpre se nam meni, kjer izberemo 'Open command window here' (Odpri ukazno okno tukaj). Pojavi se nam črno okno, terminal, kamor vpišemo `python get-facebook-data.py`. Predhodno moramo seveda na svojem računalniku imeti nainštaliran Python, ki pa že pride s programom Orange. Ko pritisnemo Enter, se bo naš program izvedel.

V mapi se nam pojavi nova datoteka z imenom 'facebook.tab', kjer so shranjeni naši podatki. Odpremo Orange in podatke naložimo v File widget. Pogledamo si jih v Data Table.

Box Plot nam recimo lepo pokaže, koliko različnih aktivnosti smo imeli na Facebooku.

![](http://i.imgur.com/kW9hvZl.png)  


Potem sestavimo našo shemo.

![](http://i.imgur.com/ceVGKMO.png)


In si pogledamo Line Chart, kjer vidimo, kdaj smo dodajali prijatelje, kdaj smo bili na dogodkih, itd. Če smo imeli veliko slik, smo bili recimo na potovanju. Če smo naenkrat dobili veliko prijateljev, smo bili na izmenjavi. Če imamo na en dan v letu izredno veliko komentarjev, lahko sklepamo, da je to naš rojstni dan. In to lahko takoj preverimo! :smile: 

![](http://i.imgur.com/igxdr2f.png)


**Dodatni materiali**
* Za učenje Pythona: [Codecademy](https://www.codecademy.com/)
* Za iskanje z API klici po Facebooku: [Facepager](http://www.ls1.ifkw.uni-muenchen.de/personen/wiss_ma/keyling_till/software.html)
* Za lepši html pogled: [Code Beautify](http://codebeautify.org/htmlviewer/)
* Za programerske tipe, da lahko iščejo s Pythonom po html dokumentih: [BeautifulSoup](https://www.crummy.com/software/BeautifulSoup/bs4/doc/)


_Če vam program ne teče gladko, je verjetno problem v obliki datuma, ki ga imate v vašem html-ju. V programu lahko poiščete vrstico 19, final = datetime.strptime((date + " " + time), "%Y-%B-%d %I:%M%p").strftime("%Y-%m-%d %H:%m"). Prvi izraz s procenti, "%Y-%B-%d %I:%M%p", je v tem primeru potrebno popraviti. Tukaj povemo programu, kako izgleda naš datum. Če je npr. vaš datum zapisan kot 2016-28-June 22:05, morate izraz zamenjati z "%Y-%d-%B %H:%M". Torej obrnemo %d in %B, kar pomeni, da zamenjano dan in mesec, %I spremenimo v %H, kar pomeni, da je ura 22:05 in ne 10:05 kot v ZDA, nato pa še pobrišemo %p, ker nimamo oznak PM ali AM._


# Dan 3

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


