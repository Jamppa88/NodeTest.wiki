## Implementointi Azureen
Tämä puoli onnistui yllättävän helposti, koska Azuressa on paljon automatisoitua logiikkaa. Lyhyesti loin Azureen tietokannan, Web App-pohjan ja muut riippuvuudet, jonka jälkeen määritin lähteeksi Githubin, josta tämän repositorion sekä master-branchin. Tämän jälkeen Azure haki automaattisesti uudet muutokset suoraan Gitistä, ja latasi tarvittavat node moduulit sekä ajoi käynnistys-scriptin. Paljoa helpommalla ei olisi voinut päästä.

Kuitenkin matkalla tuli sudenkuoppia, kuten en ole vielä implentoinut automaattista Webpack-bundlausta, koska en ole vielä tutustunut tarpeeksi Azuren omiin deployment-scripteihin. Tällä hetkellä Gitissä on valmiiksi pakattu bundle.js.

## Muita huomioita työstä
Tietoturvallisuus on yritetty ottaa huomioon mahdollisiman tehokkaasti. Tämä näkyy Tokenien käytön määrällä, ja Token itsessään sisältää käyttäjätietoja, kuten käyttäjänimen ja oikeudet. Tokenilla on erikseen määritetty "salasana", jonka olen piilottanut versionhallinnan ulkopuolelle. Salasanat häshätään tietokantaan bcryptjs:n avulla, ja samalla moduulilla tarkistetaan käyttäjän antama salasana selaimelta. Salasanaa ei koskaan tallenneta sovelluksen sisällä, ja kaikki Input-elementit ovat laitettu "password"-moodiin. Myös lähes jokainen kutsu tehdään POST-metodia hyödyntäen, joten salasanat ja muut pysyvät hyvin piilossa. Tietokannan yhteyskonffit olen samaan tapaan kuin tokenin piilottanut versionhallinnan ulkopuolelle.

Vaikka käyttäjä käyttäisi developer toolseja yms. sivustolla muokatakseen esim. statejen tiloja, ei käyttäjä silti saa eri oikeuksia itse tietokantaan. Vaikka muuttaisi boolean-arvon "rights" suoraan käyttöliittymässä, se ei vaikuta tietokantakutsuihin, koska itse tokeniin on häshätty oikeuksien taso.

Sivustolle on mahdollista luoda "vierailija"-profiili, jolla pääsee katsomaan itse käyttöliittymää sekä tekemään avoimia hakuja kantaan. Tällä hetkellä on mahdollista hakea kannasta, sekä vaihtaa oma salasana. Tietokanta-muutospyynnöt ovat evätty näiltä käyttäjiltä.

Sivusto on suunniteltu responsiiviseksi, eli sivusto muokkautuu käyttölaitteen mukaan, jotta saadaan mahdollisimman käyttäjäystävällinen kokemus aikaiseksi. Kaikki sivuston ulkoasussa on suunniteltu "Mobile First"-ajatusmallilla. Bootstrapin käyttö sivuston tyylittelyssä saa aikaiseksi komean ulkoasun, jonka toiminnot ovat tuttuja kaikille modernejä web-käyttöliittymiä käyttäville.

|[<- Edellinen](https://github.com/Jamppa88/NodeTest/wiki/UML-kaavio)|[Seuraava ->](https://github.com/Jamppa88/NodeTest/wiki/Loppusanat)|
|:-:|:-:|
 