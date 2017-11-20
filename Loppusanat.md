### Työmäärä
|Tehtävä|Kuvaus|Tunnit|
|:-:|:-:|:-:|
|Testaus|NodeJS testejä ja opettelua, eri teknologioiden käyttöönotto|20h|
|Suunnittelu|Kokonaisuuden suunnittelu ja hahmottaminen|10h|
|Tietokanta|Suunnittelu ja toteutus|6h|
|Serveri|Serveripään implementointi|20-30h|
|Käyttöliittymä|Käyttöliittymän toteutus|30-40h|
|Viimeistely ja testaus|Bugien etsintää ja ratkomista|10h|
|Raportointi|Raportin teko|6h|
|Yhteensä||112-132h|

Ennen varsinaisen työn aloittamista käytin paljon aikaa NodeJS:n opetteluun ja erinäisiin testeihin yksinkertaisen tietokannan kanssa. Tein myös kokeiluja eri moduulien parissa, että saisin toimivan ratkaisun tehtyä heti alkutekijöistä. Vaikka tämä kyseinen työ ei ole läsnä lopputuloksessa, se on silti hyvin tärkeä osa varsinaista suunnittelutyötä.

### Itsearvio
Olen henkilökohtaisesti tyytyväinen lopputulokseen. Sivuston on toimiva, responsiivinen ja suurimmilta osin tietoturvallinen. Työ on tehty modulaarisesti, joten projektin jatkojalostaminen on mahdolliseta ilman suurempia tarvittavia muutoksia. Työ on mielestäni 5 arvoinen, ottaen huomioon käytettyjen tekniikoiden käytön ja sovelluksen nykyaikaisten tyylien ja tekniikoiden puolesta. Olen nähnyt todella paljon vaivaa lopputulksen aikaansaamiseksi, ja joutunut opettelemaan paljon uusia asioita haluttujen toiminnallisuuksien aikaan saamiseksi.

### Kehityskohteita
- Bundlaus

Vaikka Webpack onkin toimiva ratkaisu, olisin alunperin halunnut bundlauksen toimivan automaattisesti Azuressa. Tämä ei kuitenkaan koskaan tullut toteen. Jos lähden jatkamaan sovelluksen kehittämistä, aloittaisin vaihtamalla Webpackin Gulppiin, josta saisin mahdollisesti toimivan bundlauksen Azuressa, sekä vielä paremman minifioinnin työssä käytettävälle koodille.

- Tietokanta

Kannan puolesta sovellus on hyvin yksinkertainen, joten jos tuotetta lähtisi jatkokehittämään tietokanta vaatii uudistuksen. D&D on pullollaan informaatiota, jota voi vapaasti käyttää omissa sovelluksissa, ja tämä sovellus on hyvä alkupiste mahdollisesti paljonkin laajemalle kokonaisuudelle.

- Redux

Yksi asia, joka pyöri mielessäni koko kehitystyön aikana, oli että ottaisinko Redux-kirjaston käyttöön tietomallin hallinnointiin. Jätin Reduxin pois projektista sen aikataulun takia, mutta pitkällä tähtäimellä Redux yksinkertaistaisi tietomallia hallittavammaksi ja yksiselitteisemmäksi.

- Käyttäjätiedot

Tämä olisi ehkä helpoin toteuttaa, koska alkuperäiseen koodiin ei tarvitse lähteä sorkkimaan tämän implentoinnissa. Toteuttaminen olisi hyvinkin yksinkertaista.

### Outro
Työtä oli todella mielenkiintoista tehdä, ja valitsemani aihe itselleni mielenkiintoinen. Tulen mahdollisesti käyttämään tämän avointa rajapintaa toisessa projektissani, jos aikataulu sen sallii.

Jatka alta tarkastelemaan lähdekoodia.


|[<- Edellinen](https://github.com/Jamppa88/NodeTest/wiki/Azure)|[Lähdekoodiin ->](https://github.com/Jamppa88/NodeTest/)|
|:-:|:-:|