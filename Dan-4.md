**Kaj smo počeli?**

- Risanje mrež za Twitter uporabnike
- Tekstovno rudarjenje s Twitter widgetom
- Napovedovanje avtorja
- Odkrivanje tem v besedilu
- Pregled podatkov v času (nadaljevanje) ter na mapi


**Mreže**

Mreže so grafi povezanosti elementov in so odlične za raziskovanje družabnih oMREŽij. :smile: Točke v mreži imenujemo vozlišča (ang. node) in predstavljajo uporabnike. Črte med vozlišči so povezave (ang. edges). Zanima nas, katera vozlišča imajo največ povezav (največjo 'stopnjo'). Ta so center mreže in prikazujejo najbolj priljubljene uporabnike ali uporabnike z največ vpliva. Povezave so lahko tudi šibkejše ali močnejše. Če npr. štejemo število omemb dveh oseb v tvitih, potem je lahko debelina povezave odvisna od tega števila. Debelejša kot je povezava, večkrat se osebi omenjata skupaj. V grafih se zelo dobro vidi tudi t.i. '_klike_' - podskupine uporabnikov. Določena vozlišča so močneje povezana med sabo, kot z drugimi deli mreže. Tako lahko npr. prepoznamo skupine najboljših prijateljev, interestne skupine (npr. hobiji, krožki), nogometne reprezentance, politične stranke, itd.

![](http://i.imgur.com/5DlCxP5.png)



**Kako zaženemo skripto?**

Poiščemo datoteko _twitter-prijatelji.py_ (v mapi Twitter). Odpremo jo s [PyCharmom](https://www.jetbrains.com/pycharm/specials/pycharm/pycharm.html?&gclid=CjwKEAjwkui7BRCf64DNtfDupgoSJAA_0LOo5pc-yHmlVo-_PusfVjewh7H8gAe4wiDf0zNFhj4HiRoCGd7w_wcB&gclsrc=aw.ds.ds&dclid=CMPwy-3j2c0CFc4QGwod6u4PQA) ali [Sublime](https://www.sublimetext.com/) urejevalnikom. Preko Twitterja si je predhodno potrebno pridobiti [avtentikacijske ključe](https://apps.twitter.com), s katerimi dostopamo do podatkov (naredi aplikacijo in zgeneriraj ključe). Ključe nato vnesemo v sledeča polja:

![](http://i.imgur.com/XifKH5r.png)

Navedemo še uporabnike, za katere želimo ustvariti mrežo. Naj imajo ti uporabniki pod 1000 sledilcev in sledenih, saj lahko presežemo limit iskanja, ki ga omogoča Twitter.

![](http://i.imgur.com/mVZWa97.png)

Skripto zaženemo v PyCharmu z zelenim gumbom 'run' ali pa s tipkami Ctrl+Shift+F10, če pa urejamo preko Sublima, pa skripto poženemo iz direktorija, kjer imamo file z ukazom v terminal: `python twitter-prijatelji.py`. V obeh primerih moramo dobiti obvestilo, da se je program izvedel brez napake. Nadalje moramo videti tudi tri nove datoteke, _all.gml_, _following.gml_ in _followers.gml_.

V Orangeu naložimo katero koli od teh datotek v Network File. Nato podatke pošljemo v Network Explorer, kjer lahko raziščemo mrežo.

![](http://i.imgur.com/wSiulg8.png)


**Tekstovno rudarjenje**

Tekstovno rudarjenje je raziskovanje besedil s pomočjo računalnika. Besede moramo najprej pretvoriti v računalniku razumljivo obliko, torej v števile. Npr. označimo vse besede, ki se pojavijo v tekstu. Če se katera beseda pojavi večkrat, to zapišemo v tabelo.


Besedilo 1: _Zunaj sije sonce. Sonce sije močno. Zunaj je vroče._ 

Besedilo 2: _S prijatelji smo bili zunaj. Bilo je vroče poletje._


|   | zunaj | sije  | sonce  | močno  | je | vroče |
|---|---|---|---|---|---|---|
| besedilo 1  | 1 | 2 | 2 | 1  | 1 | 1 |
| besedilo 1  | 1 | 0 | 0 | 0  | 1 | 1 |


Tako lahko razstavimo veliko število besedil (ali tvitov). Kot smo že omenili, razstavljanju na posamezne besede in štetju pojavitev v besedilu rečemo vreča besed (Bag of Words). Preden besedilo razstavimo, ga lahko še malce poenostavimo. Npr. spremenimo zapis vseh besed na male črke (_Bob, bob, BOB == bob, bob, bob_), odstranimo ločila, besede korenimo (_mačke, mačka, mačkin = mačka, mačka, mačka_). To naredimo s Preprocess Text widgetom. Nato iz Bag of Words lahko pogledamo najpogostejše besede v oblaku besed (Word Cloud).


![](http://i.imgur.com/uqF4sPR.png)



**Twitter widget**

Twitter widget omogoča pridobivanje tvitov zadnjega tedna. Najprej moramo pridobiti [gesla za uporabo](https://apps.twitter.com), ki jih vpišemo v 'Twitter API key' polje. Nato izberemo besede, po katerih želimo pogledati tvite. Če želimo iskati tvite prav specifičnega avtorja, potem moramo vnesti njegovo/njeno Twitter uporabniško ime in nastaviti polje Search by na 'Author'. Izberemo si lahko tudi jezik, omejimo maksimalno število tvitov (npr. da ne preobremenimo limita 180 poizvedb na 15 minut) in označimo, kaj želimo dobiti v tabelo v 'Text includes'.

Ob kliku na gumb Search bo widget začel z iskanjem tvitov. Ogledamo si jih lahko v widgetu Corpus Viewer.


**Napovedovanje avtorja**

Kot smo že večkrat omenili, računalnik mora besede pretvoriti v številke, da lahko z njimi operira. Najprej Twitter widget povežemo na Preprocess Text, kjer prilagodimo tekst našim željam (npr. odstranimo vse linke). Nato peljemo podatke v Bag of Words, kjer dobimo tabelo besed. Izbrati moramo še atribut, glede na katerega bomo ločevali primere. Mi smo si izbrali, da bo to avtor tvita. V Select Columns potegnemo atribut 'author_screen_name' pod Target Variable, iz Features pa odstranimo 'created_at' (želimo obdržati le besede iz tvitov). Select Columns prilepimo na Test & Score, vanj v ločeno potegnemo klasifikator ali dva. Spoznali smo Nearest Neighbors in Classification Tree, zato bomo uporabili kar ta dva. Test & Score nam pove, kako dobro se obneseta klasifikatorja. Napačno klasificirane primere lahko pogledamo v Confusion Matrix (matriki zmot), kjer označimo 'Misclassifications' in pogledamo tekste zopet v Corpus Viewerju.


![](http://i.imgur.com/aJrND5d.png)


**Odkrivanje tem**

Včasih bi raje kot prebrali vsa besedila zgolj vedeli kakšne teme le-ta obravnavajo. V ta namen lahko recikliramo začetni del zgornje sheme. Torej pridobimo nekaj tvitov s pomočjo Twitter widgeta ter jih poljubno predobdelamo. Nato pa izhod povežemo v widget za odkrivanje tem (ang. Topic Modelling). Ta bo besede poizkušal porazdeliti v skupine tako, da vsaka skupina predstavlja smiselno zaključeno enoto ali temo. Tema ni tako nič drugega kot skupina zanjo značilnih besed. V desnem seznamu temo izberemo s klikom nanjo. Celotna shema skupaj z widget za odkrivanje tem zgleda takole:

![](http://i.imgur.com/tTGftMP.png)

Izbrano temo bo widget poslal na izhod, tega pa za enostavnejše pregledovanje povežimo v oblak besed. Lahko uganete o čem govori tale?

![](http://i.imgur.com/CWRXxDf.png)


**Popluarnost skozi čas**

Twitter widget nam poleg vsebine tvita pove tudi, koliko ljudem je tvit všeč. Z uporabo časnovnih vrst, ki smo jih že spoznali, lahko tako ugotavljamo kako popularni so uporabniki Twitterja. Spet začnimo s Twitter widgetom. Poiščimo zgolj tvite nekega uporabnika ter pazimo, da v polju `Text Includes` obkljukamo število lajkov in retweetov. Izhod povežemo v widget As Timeseries, da tabelo pretvorimo v časovno vrsto. Vrsto nato pošljemo najprej skozi Aggregate, ki bo za vsak dan seštel število lajkov, ter jo prikažemo z widgetom Line Chart. Vidimo, da je naš avtor iz dneva v dan bolj priljubljen:

![](http://i.imgur.com/JXOfZM6.png)

Vse lepo in prav, vendar opazovanje enaga samega uporabnika ni prav preveč zanimivo. Veliko bolj zanimivo bi bilo primerjati dva, ali pa tri. Pojdimo v Twitter widget, dodajmo še kakšnega avtorja in ponovno poiščimo tvite. Ker želimo gledati več vrst, vsi lajki pa so v istem stolpcu, jih moramo najprej ločiti v več stolpcev — za vsakega avtorja rabimo ločen stolpec. Ampak, saj to pa že znamo! Se še spomnimo widgeta Feature Constructor? Podatke iz Twitteja peljimo skozi Feature Constructor, kjer naredimo dodatne stolpce. Vse ostalo je nato enako, torej najprej As Timeseries, nato Aggregate ter Line Chart na koncu. Kaj vidimo?

![](http://i.imgur.com/oxrCOvl.png)

Očitno je Donald v zadnjem tednu bolj popularen kot Hillary. 


**GeoMap**

Twitter je zgolj eden izmed widgetov, ki lahko pridobiva podatke. Obstajajo še drugi. Naprimer NY Times zna prenesti novice znanega časnika. Spet se moramo najprej [registrirati](https://developer.nytimes.com/signup). V polje Query vnesemo nekaj kar nas zanima, izberemo časovne omejitve ter prenesemo dokumente. Vsak dokument vsebuje, poleg vsebine, naslova ter ostalih stvari, tudi podatke o državah, ki jih novica omenja. Če nas torej zanima, katere države se pojavljajo prenešenih novicah bi to lahko opazovali s pregledovalnikom dokumentov (Corpus Viewer). Ampak to ni kaj preveč zabavno. Poglejmo jih raje na zemljevidu. Izhod NY Times widgeta povežimo v GeoMap. Opazimo kakšno zanimivo lastnost?

![](http://i.imgur.com/Zy5EbDf.png)




