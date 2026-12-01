# Toimintasuunnitelma

## Adam Hussain (Metropolia-Adam) & Mark Tamm (MarkMetropol)

## Palautteen perusteella sovelluksen peruskäyttö on toimiva, mutta kehityskohteita löytyy kommenttien perusteella. Vertaispalautteesta saadut kommentit olivat loistavia ideoita, joita emme projektin aikana harkinneet. Sovelluksen käytettävyyttä voitaisiin kuitenkin parantaa lisäämällä näistä toimivia toiminnallisuuksia. Valitsimme kaksi tärkeintä kehityskohdetta: reseptiosion hakutoiminnon ja ruokien vanhenemisesta ilmoittavan muistutusominaisuuden.

Ensimmäisenä kehityskohteena on reseptien hakutoiminto, sillä se helpottaisi käyttäjää löytämään haluamansa reseptit nopeasti ilman, että kaikkia reseptejä tarvitsee selata läpi.

Toisena kehityskohteena on ilmoitusominaisuus, joka muistuttaisi käyttäjää esimerkiksi vuorokautta ennen elintarvikkeen vanhenemista. Tämä tukisi suoraan sovelluksen päätavoitetta eli ruokahävikin vähentämistä.

Kehityskohteiden toteuttamisen lisäksi varmistetaan sovelluksen toimivuus testaamalla sen keskeisiä ominaisuuksia ja myös mahdollisia virhetilanteita.
## Toimenpiteet

1. Reseptien hakutoiminnon lisääminen
Havainto ja merkitys:

Reseptien etsiminen voi olla hidasta, jos käyttäjä joutuu selaamaan kaikki reseptit yksitellen. Hakutoiminto parantaisi sovelluksen käytettävyyttä ja nopeuttaisi reseptien löytämistä.

Toimenpide ja järjestys:
1. Lisätään hakukenttä reseptiosioon.
2. Toteutetaan hakutoiminto, joka suodattaa reseptejä nimen tai hakusanan perusteella.
3. Testataan toimintaa erilaisilla hakusanoilla.
Vastuu ja työmäärä:

Toteuttaminen vaatisi tekoälyavusteisesti realistisesti useampia tunteja. Todennäköisesti hakutoiminto aiheuttaisi bugeja. 

Onnistumiskriteeri ja tarkistustapa:

Käyttäjä löytää haluamansa reseptin kirjoittamalla hakusanan. Testataan sekä olemassa olevilla että hakua vastaamattomilla hakusanoilla. Onnistumiskriteerinä on, että hakutulokset vastaavat hakua ja tyhjä hakutulos käsitellään oikein.

2. Ilmoitustoiminnon lisääminen ruokien vanhenemisesta
Havainto ja merkitys:

Käyttäjä ei välttämättä muista kaikkien elintarvikkeiden vanhenemispäiviä. Tämä voi aiheuttaa turhaa ruokahävikkiä. Ilmoitustoiminto auttaisi käyttäjää hyödyntämään tuotteet ajoissa.

Toimenpide ja järjestys:
1. Suunnitellaan ilmoitustoiminnon toteutus.
2. Lisätään toiminto, joka tarkistaa tuotteiden vanhenemispäivät.
3. Toteutetaan muistutus esimerkiksi vuorokautta ennen vanhenemista.
4. Testataan ilmoitusten oikea-aikaisuus ja toiminta.
Vastuu ja työmäärä:

Tämä vaatisi jo huomattavasti enemmän työtä. Todennäköisesti useampi päivä.

Onnistumiskriteeri ja tarkistustapa:

Käyttäjä saa ilmoituksen ennen tuotteen vanhenemista. Testataan tuotteella, jonka vanhenemispäivä on seuraavana päivänä. Varmistetaan myös, ettei poistetuista tuotteista lähetetä turhia ilmoituksia.
3. Sovelluksen testaamisen ja virhetilanteiden dokumentoinnin parantaminen
Havainto ja merkitys:

Sovelluksen toimivuudesta ja virhetilanteiden käsittelystä tarvitaan tarkempaa näyttöä, jotta voidaan varmistaa, että sovellus täyttää sille asetetut vaatimukset.

Toimenpide ja järjestys:
1. Määritellään testattavat vaatimukset.
2. Testataan tuotteen lisääminen, tallentaminen, poistaminen ja vanhenemispäivän näyttäminen.
3. Testataan virhetilanne, kuten tuotteen tallentaminen ilman nimeä.
4. Kirjataan todelliset testitulokset.
Vastuu ja työmäärä:

Onnistuminen:

Kun sovellus on testattu toimivaksi tai silleen niinku sitku ollaan varmoja et se on ok. Tietysti myös dokumentointi muutoksista yms.
