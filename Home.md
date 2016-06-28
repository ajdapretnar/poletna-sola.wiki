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

Regexi, ki smo jih uporabili:
`"(.*?) and (.*?) are now friends\.": ("friends", 1)`

(Jaz) in (moj prijatelj) sta sedaj prijatelja\. Torej iščemo ujemanje z nečim nedefiniranim ((.*)) + 'and' + nedefinirano + 'are now friends.' Če se besedilo ujema, dodamo v stolpec 'tags' oznako 'friends' in izluščimo še drugo ujemanje po vrsti. Računalničarji namreč štejemo od ničle, zato smo zraven 'friends' napisali 1. :smile: To oznako damo v stolpec 'objects'.

`"(.*) added a new photo to the album\: ([^.]*)\.(.*)": ("photos", 1)`

Tukaj ujemamo tri neznane stvari. Najprej imamo svoje ime, nato ime albuma (do pike!) in nato še komentar na album. [^.] tale hecko pomeni 'ujemaj mi vse do pike, ampak brez pike'. Nato napišemo piko z \. in nato dodamo še neznan komentar z (.*).

`"(.*) updated (.*)\.": ("update", "")`

Pri tem regexu ne bom izluščili ničesar (če nas recimo nič specifičnega ne zanima), zato napišemo "".

`"(.*) shared a photo to your Timeline\.": ("share", 0)`

Za konec smo našli tudi primer, ko pa želimo izluščiti prvo stvar, ki se ujema. Zato napišemo 0, saj kot smo rekli, računalničarji štejemo od 0.

Več o Regexih najdeš [tukaj](http://regexr.com/).


