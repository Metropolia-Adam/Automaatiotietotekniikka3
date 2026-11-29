## Alkuprompt, työkaluluettelo, työnjako ja kummankin konkreettinen osuus, AI-tuotoksen tarkistusesimerkki; linkki AGENTS.md:hen tai vastaava prosessikuvaus
## Tekoälyn hyödyntäminen projektissa

Projektin toteutuksessa hyödynnettiin tekoälyä ohjelmoinnin tukena. Tekoälyä käytettiin erityisesti JavaScript-logiikan suunnitteluun, reseptitietokannan toteutukseen, virhetilanteiden tunnistamiseen, koodin rakenteen selkeyttämiseen sekä yksittäisten toimintojen kehittämiseen.
Toteuksessa käytettiin VS code:n sisäänrakennettua tekoälyä koodin luomista sekä muokkaamista varten. 

Tekoälyn avulla tarkasteltiin esimerkiksi seuraavia kokonaisuuksia:

- Tuotteen parasta ennen -päivämäärän perusteella tehtävä päivälaskenta.
- Tuotteiden kiireellisyysluokittelu punaisiin ja keltaisiin hälytyksiin.
- Raaka-aineiden nimien yhtenäistäminen reseptivertailua varten.
- Reseptien pisteytys ja puuttuvien ainesosien tunnistaminen.
- Käyttäjälle näytettävien virheilmoitusten käsittely.

### Tekoälylle annetut tehtävät

Tekoälyltä pyydettiin apua esimerkiksi seuraavilla tehtävillä:

1. Suunnittele JavaScript-funktio, joka laskee tuotteen vanhenemiseen jäljellä olevat päivät.
2. Toteuta logiikka, jossa 0–2 päivän sisällä vanhenevat tuotteet merkitään punaisella ja 3–5 päivän sisällä vanhenevat keltaisella.
3. Ehdota tapaa vertailla jääkaapin tuotteita paikallisen JSON-reseptitiedoston raaka-aineisiin.
4. Tarkastele lomakkeen syötteiden validointia ja ehdota tapaa estää tyhjien tai jo vanhentuneiden tuotteiden lisääminen.
5. Reseptien JSON-tiedoston tekemisessä.

### Ehdotusten arviointi ja tarkistaminen

Tekoälyn tuottamia ehdotuksia ei hyväksytty sellaisinaan, vaan niiden toimivuutta arvioitiin projektin vaatimusmäärittelyn perusteella.

Erityisesti tarkistettiin, että:
- Sovellus ei tarvitse ulkoisia rajapintoja tai palvelimia.
- Tuotteiden tiedot säilyvät selaimen LocalStoragessa.
- Reseptit haetaan paikallisesta JSON-tiedostosta.
- Tuotteiden kiireellisyys vaikuttaa reseptien suositteluun.
- Virheelliset syötteet eivät päädy jääkaapin tuoteluetteloon.

Lopullinen toteutus koostuu HTML-, CSS- ja JavaScript-tiedostoista. Vastuut on jaettu käyttöliittymän, sovelluslogiikan ja tallennettavan reseptiaineiston kesken.

### Tekoälyn käytön arviointi

Tekoäly nopeutti erityisesti ohjelmointiongelmien ratkaisemista ja vaihtoehtoisten toteutustapojen arviointia. Ihmisen vastuulle jäi kuitenkin ehdotusten sovittaminen projektin vaatimuksiin, toteutuksen tarkistaminen ja lopullisten ratkaisujen valinta.
