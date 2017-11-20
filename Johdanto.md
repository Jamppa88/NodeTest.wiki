## Projektin kuvaus
Projekti on näyte siitä, kuinka saadaan tehtyä Microsoft Azure -pilvipalvelun alaisuuteen NodeJS-serveri, jonka käyttöliittymä toimii React-kirjaston avulla. Aihealueena on D&D hirviökanta, jolle tarjotaan visuaalista käyttöliittymää kannan ylläpitämiseksi. Pääaiheita työssä:
- React
- jQuery
- ECMAScript 6
- Bootstrap
- NodeJS
- SQL Server
- Azure ja Github CI-ketju
- Tietoturvallisuus
- Responsiivinen design

### NodeJS
Node esittää pääosaa projektissa, koska se toimii serverinä React-käyttöliittymälle ja toimittaa kaiken logiikan, jota tarvitaan rajapinnan luontiin ja tietokantayhteyteen. Työssä käytetään Express-moduulia sivuston ja rajapinnan osioimiseen sekä HTTP-yhteyden ylläpitämiseen.

Express:in lisäksi käytetään seuraavia moduuleja Node:n kanssa:
- Tedious

Tedious tarjoaa meille tavan kommunikoida tietokannan kanssa.
- Webpack

Webpack:iä käytetään React-sovelluksen bundlaamiseen, ja tällä varmistetaan sovelluksen toimivuus.
- body-parser, cookie-parser

Näitä moduuleja käytetään mahdollistaaksemme POST-pyyntöjen selvittäminen serveritasolla.
- bcryptjs, jsonwebtoken

Nämä moduulit ovat käytössä salasanojen hashaukseen, sekä tietomallin eheyden varmistamiseen ja abstraktointiin.

Näiden lisäksi työssä on käytetty myös muita moduuleja, jotka sitoutuvat toiminnaltaan yllä oleviin oleellisiin moduuleihin plugineina ja lisätyökaluina.

### React ja jQuery
Reactin ja jQueryn yhteistyöllä on luotu sivuston käyttöliittymä. jQuery tarjoaa monipuolisia tapoja käsitellä DOMia, mutta React on pääosassa sivulla, tarjoten tietomallit, näkymät sekä suurimman osan sovelluslogiikasta. Sovellus on kirjoitettu ES6 (ECMAScript 6)-standardilla, jota valitettavasti kaikki selaimet eivät vielä tue. Tämä ei kuitenkaan ole ongelma sivustolla, koska Webpack:in bundlaus muuntaa koodin toimivaksi myös vanhemmille selaimille.

|[<- Edellinen](https://github.com/Jamppa88/NodeTest/wiki/Home)|[Seuraava ->](https://github.com/Jamppa88/NodeTest/wiki/Rakenne)|
|:-:|:-:|


