**Kaj smo počeli?**

- Risanje mrež za Twitter uporabnike
- Tekstovno rudarjenje s Twitter widgetom
- Napovedovanje avtorja
- Pregled podatkov v času (nadaljevanje)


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