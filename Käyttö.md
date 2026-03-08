## Kirjanpitoraportion luonti

Raportin luonti onnistuu yksinkeraisimmillaan seuraavasti

```bash
tampio kirjanpito.tamp -o tilinpäätös.html
```

Komento lukee `kirjanpito.tamp`-tiedoston ja luo raportin tiedostoon `tilinpäätös.html`. Tulostetiedoston voi jättää määrittämättä, jolloin raportti tulostetaan suoraan stdoutiin.

Tampiolle voi syöttää useamman tiedoston, jolloin ensimmäiselle luodaan raportti jossa jälkimmäisiä käytetään vertailutietoina.

```bash
tampio kirjanpito2000.tamp talousarvio2000.tamp kirjanpito1999.tamp -o tilinpäätös2000.html
```

Vertailutiedot näkyvät raportissa käänteisessä järjestyksessä kuin komennossa.

Pelkän taseen ja tuloslaskelman voi luoda `--tt`-lipulla.

Raportin värimaailma on kaunis luonnonläheisen ruskea.

## Talousarvio

Talousarvion luontiin voi käyttää apuna Tampion talousarviotyökalua. Työkalun saa auki komennolla

```bash
tampio kirjanpito2000.tamp talousarvio2000.tamp -B talousarvio2001.tamp
```

Komennolla Tampio aukeaa palvelintilassa ja verkkosivun osoite tulostetaan konsoliin. Sivun voi avata selaimessa. Portin voi määrittää `--port`-argumentilla, oletuksena käytetään porttia 3995.

 Sivulla voi täyttää talousarvion summia syötteen kirjanpitoja hyödyntäen ja tallentaa ne `-B`-argumentin tiedostoon **Tallenna**-napilla. Jos tiedostoa ei ole olemassa se luodaan tallentamisen yhteydessä. Tällöin tulee huolehtia, että kyseisen tiedostopolun kansio on olemassa. Jos tiedosto on jo olemassa, esitäytetään sen tiedot työkaluun. Jos tiedostoa muokkaa tekstieditorissa, sen tiedot voi päivittää työkaluun lataamalla sivun uudestaan.

 Tällä hetkellä tiedosto luodaan aina tallentaessa kokonaan uudestaan, eli omat muotoilut ja kommentit menetetään silloin.

Kenttien välillä voi hyppiä omien mieltymysten mukaan joko nuoli-, ASDW- tai HJKL-näppäimillä.

Toinen vähemmän kätevä vaihtoehto on käyttää `-b`-lippua, jolloin tulostetiedoston kenttiin voi täyttää talousarvion tiedot. **Näytä**-napista saa auki tekstikentän, josta valmiin talousarvio-osion voi kopioida.

```bash
tampio kirjanpito2000.tamp talousarvio2000.tamp -o budjetointi2001.html -b
```