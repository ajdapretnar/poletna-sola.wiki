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


**Zagon programov iz terminala**

Gremo v našo mapo, kjer imamo shranjene podatke s Facebooka (kjer imamo index.htm). Zraven prilepimo naš program get-facebook-data.py. Držimo shift in v mapi uporabimo desni klik. Odpre se nam meni, kjer izberemo 'Open command window here' (Odpri ukazno okno tukaj). Pojavi se nam črno okno, terminal, kamor vpišemo `python get-facebook-data.py`. Predhodno moramo seveda na svojem računalniku imeti nainštaliran Python, ki pa že pride s programom Orange. Ko pritisnemo Enter, se bo naš program izvedel. To velja za izvajanje vseh programov s končnico .py.

V mapi se nam pojavi nova datoteka z imenom 'facebook.tab', kjer so shranjeni naši podatki.


**Uporaba podatkov v Orangeu**

Odpremo Orange in podatke _facebook.tab_ naložimo v File widget. V widgetu kliknemo ikono z mapo in se preklikamo do naše datoteke. Če se datoteka pravilno naloži, bomo že v File widgetu videli vse stolpce, ki jih naši podatki vsebujejo. Iz File widgeta potegnemo ven Data Table in ga odpremo. Tako imamo že prvi vpogled v podatke, ki smo jih dobili s Facebooka.

Nadalje bomo podatke vizualizirali. Box Plot nam recimo lepo pokaže, koliko različnih aktivnosti smo imeli na Facebooku.

![](http://i.imgur.com/kW9hvZl.png)  


Pogledamo lahko tudi porazdelitev z Distributions widgetom. 
Potem sestavimo našo shemo.

![](http://i.imgur.com/ceVGKMO.png)


**Pregled podatkov v času**

Za pregled objav po času uporabimo add-on Timeseries, kjer si ogledamo Line Chart. Zanima nas, recimo, kdaj smo dodajali prijatelje, kdaj smo bili na dogodkih, itd. Zaenkrat Line Chart deluje zgolj z zveznimi vrednostmi, zato v widgetu Continuize izberemo 'One attribute per value' v razdelku 'Multinomial Attributes'. Nato moramo podatke pretvoriti v časovne vrednosti, kar storimo z As Timeseries widgetom. V njem nastavimo stolpec, ki bo naša časovna spremenljivka. Nato želimo naše podatke prešteti po časovnih oknih.

Npr. zanima nas koliko objav smo imeli na dan, koliko stvari smo delili, koliko prijateljev smo dobili. Da lahko preštejemo objave znotraj časovnih okvirjev, uporabimo Aggregate widget, ki združi podatke za definiran okvir. Npr. izberemo 'day', če želimo prikazati podatke za vsak dan posebej. Nato definiramo še funkcijo, po kateri želimo vrednotiti podatke - ker jih želimo prešteti, bo to 'sum'. To naredimo za vse stolpce, ki nas zanimajo. Nato končno pripeljemo podatke v Line Chart.

V Line Chart widgetu izberemo 'Add Plot', s čimer se nam pokažejo spremenljivke, ki jih želimo prikazati. Izberemo recimo 'comment'. Na desni strani že vidimo izris časovne krivulje. Če želimo primerjati dve vrednosti med sabo, jih hkrati izberemo z držanjem gumba Ctrl. Če pa bi radi prikazali več grafov hkrati, pa zopet izberemo 'Add Plot' in izberemo spremenljivko za nov graf.

Časovne premice so zelo zanimive za raziskovanje družabnih omrežij. Npr. če smo imeli v enem obdobju veliko slik, lahko sklepamo, da smo bili recimo na potovanju. Če smo naenkrat dobili veliko prijateljev, smo bili na izmenjavi. Če imamo na en dan v letu izredno veliko komentarjev, lahko sklepamo, da je to naš rojstni dan. In to lahko takoj preverimo! :smile: 

![](http://i.imgur.com/igxdr2f.png)


**Dodatni materiali**
* Za učenje Pythona: [Codecademy](https://www.codecademy.com/)
* Za iskanje z API klici po Facebooku: [Facepager](http://www.ls1.ifkw.uni-muenchen.de/personen/wiss_ma/keyling_till/software.html)
* Za lepši html pogled: [Code Beautify](http://codebeautify.org/htmlviewer/)
* Za programerske tipe, da lahko iščejo s Pythonom po html dokumentih: [BeautifulSoup](https://www.crummy.com/software/BeautifulSoup/bs4/doc/)


_Če vam program ne teče gladko, je verjetno problem v obliki datuma, ki ga imate v vašem html-ju. V programu lahko poiščete vrstico 19, final = datetime.strptime((date + " " + time), "%Y-%B-%d %I:%M%p").strftime("%Y-%m-%d %H:%m"). Prvi izraz s procenti, "%Y-%B-%d %I:%M%p", je v tem primeru potrebno popraviti. Tukaj povemo programu, kako izgleda naš datum. Če je npr. vaš datum zapisan kot 2016-28-June 22:05, morate izraz zamenjati z "%Y-%d-%B %H:%M". Torej obrnemo %d in %B, kar pomeni, da zamenjano dan in mesec, %I spremenimo v %H, kar pomeni, da je ura 22:05 in ne 10:05 kot v ZDA, nato pa še pobrišemo %p, ker nimamo oznak PM ali AM._

