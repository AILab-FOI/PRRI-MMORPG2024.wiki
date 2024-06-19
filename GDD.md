# Game Design Document
* **Naslov igre:** Age of Dogma
* **Datum:** 19. lipnja 2024.

## DEV TEAM 
* LEAD: Tomas Anić
* Server-side:  Thomas Anić Tin Račić Vili Vugrinec Vinko Bohnec
* Communications: Thomas Anić Vili Vugrinec
* Database: Ivan Šušnjara Tin Račić
* Accounts: Tin Račić
* Utility:  Tin Račić Iris Stare Vinko Bohnec
* Client-side:  Iris Stare Ivan Šušnjara Tin Račić Vinko Bohnec
* System dev:  Iris Stare Ivan Šušnjara Tin Račić Vinko Bohnec
## ART TEAM 
* ART LEAD: Ariana Slaviček
* Tileset: Ivan Šušnjara Leon Lipovac Lovro Banić
* Sprite:  Ariana Slaviček Lara Rakić Iris Stare
* 3d model:  Ariana Slaviček Iris Stare Leon Lipovac Vinko Bohnec Lovro Banić
* UI:  Ivan Šušnjara Leon Lipovac Vinko Bohnec
* Splash art:  Ariana Slaviček Iris Stare

SOUND 
* LEAD: Viktor Mikulan
* OST:   Fran Garafolić Viktor  Mario Horvat Marko Vrščak Ivan Novosel
* Sound effects: Fran Garafolić Viktor Mario Horvat Ivan Novosel Marko Vrščak

STORY
* LEAD: Lara Rakić
* Quest writing: Ariana Slaviček Lara Rakić Sebastian Kanižaj Lovro Banić
* World building: Ariana Slaviček Lara Rakić Sebastian Kanižaj Lovro Banić
* General story: Ariana Slaviček Lara Rakić Sebastian Kanižaj Lovro Banić

## SYSTEM DESIGN TEAM 
* LEAD:  Ivan Šušnjara
* Quest design:  Lara Rakić
* Enemy design: Iris Stare 
* Itemisation: Ivan Šušnjara 
* Gear: Ivan Šušnjara 
* Class design: Ivan Šušnjara Iris Stare
* Level design:  Iris Stare Leon Lipovac Lovro Banić Ivan Šušnjara

# Sadržaj
## Sažetak
Koncept igre je razvoj MMORPG-a, igre gdje velik broj igrača može istovremeno igrati u istom virtualnom okruženju. Cilj je stvoriti igru sa osnovnim funkcionalnostima kao što je komunikacija između igrača, rješavanje zadataka unutar igre. 
Ciljana publika su ljudi koji su zainteresirani za doživljavanje multiplayer doživljaja, ljudi koji vole uloge u igrama i ljudi koji vole žaner MMORPG. Pretpostavlja se da ciljana publika ima osnovnu razinu znanja o igrama te da razumije sustave i načine igre koji se pojavljuju u multiplayer igrama. 
Igranje
Osnovne mehanike igre: Napadanje, preuzimanje questova, završavanje questova, chatting
Progresija igre: Priča, izvršavanje questova
Sučelje i korisničko iskustvo (UI/UX): Keyboard za kretanje, interakcije sa UI-em preko miša i tipki
Priča i okruženje
Narativ: Kratki pregled priče igre
	
Svijet pun magije, podijeljen sukobima i ratom. U prošlosti cijeli svijet je bio prekriven magijom koja postoji u svim bićima. Danas su ostali samo tragovi te magije - u zabačenim dijelovima svijeta i u starim ruševinama. Čarobnjaci i svećenici su jedini koji je još uvijek mogu prizivati - kroz učenje i kroz vjeru. Religijska dogma vlada te ju uzdržava kraljevstvo, ali postoje sekte. Najzloglasniji su Blood Cultist, koji pokušavaju zavladati svijetom.

Igrač se budi u mračnoj ćeliji. Zarobljen od strane kulta i izgubljen u divljini, mora pronaći svoj put natrag u civilizaciju. Uspije izaći iz tamnice i pronalazi satira koji mu pomaže. Satir ga odvodi do lokalnog sela - Breeze’s End. 

Breeze’s End - selo na rubu svijeta. Mjesto puno lovaca, avanturista, ali i satira, herbalista i povijesničara. Mjesto u kojem igrač može kupiti opremu ili posjetiti lokalnu gostionica. 

## Opis svijeta igre

### Čelija

Tamna prostorija gdje su kultisti zatočili igrača da umre. Igrač se budi bez sjećanja, okružen ruševinama.

### Breeze’s End

Malo selo koje služi kao utočište za ljude koji bježe od sukoba, smješteno na rubu svijeta.
Selo je skromno, gdje se okupljaju avanturisti i sadrži tri zgrade: gostionica, herbalist i tržnica.

## Likovi
### Player Character
Igrači preuzimaju ulogu glavnog lika koji se budi bez sjećanja u mračnom zatvoru. Biraju class, race i backstory svog lika te to oblikuje interakcije s NPC-ima. Tijekom igre, protagonist istražuje svijet, ubija čudovišta i suočava se s izazovima koji oblikuju njegovu sudbinu.

### Satyr
Stanovnik sela Breeze’s End koji je vodič igračima za početni area igrice. On je Quest giver za prve levele.

## Vizuali
Vizualni stil: pixel art, stacked sprites, old-school inspiracije
Dizajn likova: likovi su inspirirani gotičkim stilovima u igrama kao Dark Souls i Elden Ring, skupa sa overworld environmentom koji podsjeća na Runescape



## Zvuk i glazba
Zvučni efekti
Zvuci koji su korišteni u igri: Napad, nanošenje štete (bol), smrt protivnika, pozadinska glazba.
Zvukovi su ručno generirani pomoću alata za generiranje 8-bit sound efekata.

## Glazba
Neki od zvukova koji su korišteni u igri, kreirani su pomoću inovativnog alata, koji koristi umjetnu inteligenciju udio.io. Alat omogućuje stvaranje glazbe iz pojedinih stilova ili unosom teksta. Korištene je i alat Lmms, koji služi za uređivanje i stvaranje glazbe.
  
**Stil glazbe :** #retro #electro #synthwave #piano #fantasy 
**Način izrade :** Composed/ AI generated / Both Referenca za OST : https://www.youtube.com/watch?v=BoQzAQyUjGY

## Tehnički opis
* **Stroj igre:** Py Game.
* **Platforma:** Windows - itch.io
* **Sistemski zahtjevi:** server za hostanje, baza podataka, osobno računalo za igranje igre, prikladni periferijski uređaji
* **ERA model:**
![](https://i.imgur.com/HLU1OYc.png)

## Plan razvoja
**Pregled proračuna:** Mjesečni troškovi održavanja servera i baza podataka, troškovi potencijalnih back-upova podataka

## Rizici
Osiguravanje besprijekorne interakcije u stvarnom vremenu može dovesti do kašnjenja i problema s izvedbom
* Kako bismo izbjegli takve probleme, imat ćemo minimalne metrike performansi koje određene komponente moraju zadovoljiti kako bismo osigurali smanjenje kašnjenja i problema s izvedbom.


Održavanje stabilne poslužiteljske infrastrukture za rad s bazom igrača određene veličine, što predstavlja rizik od problema s:
* Skalabilnost,
* Kašnjenje mreže
* Sigurnosne ranjivosti.
Buduće planiranje i provjera budućnosti ključnih komponenti kao što je infrastruktura baze podataka pomoći će u daljnjem rješavanju ovih problema kada postoji veća baza igrača.


Kompliciranost mehanike igre može dovesti do:
* Neuravnoteženost težine,
* manja zainteresiranost igrača,
* Poteškoće u privlačenju i zadržavanju pozornosti igrača.
Taj će se rizik riješiti internim testiranjem i pažljivim određivanjem opsega kako bi se uvijek provjeravala jednostavnost igranja i značajke kvalitete igre kako bi se osiguralo da je složenost igre dovoljno niska da ne zbuni igrače, ali dovoljno visoka da zadrži njihov interes.


_Vremenski rizici:_
Između predaje projekta i konačne verzije igrice ostavljeno je dovoljno "buffer" vremena kako bi se veći ili manji problemi mogli izgladiti uz dovoljno vremena s obzirom na kraj semestra.
U biti, snalaženje u ovim izazovima zahtijeva precizno planiranje, jaku tehničku stručnost i stalnu prilagodbu kako bi se rizici sveli na najmanju moguću mjeru i postigao uspjeh u razvoju i uspješnom stvaranju MMORPG-ova.

## Marketing i monetizacija
* Marketinška strategija: online marketing, preko itch.io i platforma za oglašavanje igara
* Strategija monetizacije: Mjesečna pretplata na server

## Korišteni alati
* udio.io - AI za generiranje zvuka
* MagicaVoxel - za izradu voxel modela koji će se pretvoriti u stacked sprites
* ZEO - Baza podataka
* ArcWeave - planiranje i pisanje priče
* Bfxr - za generiranje 8 bit sound effect-a
* LMMS - za editanje zvukova i glazbe

Samostalno je napravljen alat u sklopu projekta za izradu i editiranje mapa igre.
