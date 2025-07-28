Alla on kuvattu Tampion tilinpitolausekkeet pääpiirteissään. Hieman tarkempi katsaus kieliopin perusteisiin [täällä](../Yleistä-tampion-kieliopista).

## Tilikartta

Tilikarttaosio alkaa otsikolla `§ TILIKARTTA` ja koostuu listasta päätilien tilimääritelmiä. Tilimääritelmän otsake sisältää tilin numeron, mikäli sellainen on, sekä tilin nimen merkkijonona. Juuritilien otsake voi lisäksi alkaa `+`- tai `-`-merkillä, jolloin tiliä ja sen alatilejä käsitellään joko vastaavaa- tai vastattavaa-tileinä. Muuten tiliä käsitellään tulostilinä. Tilimääritelmän vartalo sisältää tilin alatilit, joilla voi puolestaan olla omia alatilejä.

```
+ "Vastaavaa"
    100 "Pankkitili"
    120 "Säästöpossu"
- "Vastattavaa"
    810 "Velat"
    900 "Edellisten tilikausien tulos"
"Tulos"
    "Varsinainen toiminta"
        200 "Varsinaisen toiminnan menot"
        205 "Varsinaisen toiminnan tulot"
    400 "Avustukset"
        415 "Leijonakerhon avustus"
        425 "Äidin avustus"
        435 "Muut avustukset"
```

## Tilikausi

Varsinainen kirjanpitodata kuvataan tilikausiosiossa. Osion otsikko voi olla mikä tahansa, kunhan se ei ole käytössä muunlaisen osion nimenä. Myös ennen yhdenkään osion aloittamista olevat lausekkeet käsitellään tilikausiosioon kuuluvina. Tilikausi muistuttaa kirjanpidon päiväkirjaa ja koostuu seuraavanlaisista lohkoista.

### Tilitapahtuma

Tärkein lohkotyyppi on *tilitapahtuma*. Sen otsake sisältää tilitapahtuman päivämäärän ja tilitapahtuman kuvausmerkkijonon. Tilitapahtuman sisältö on lista lohkoja, joiden otsake on jonkin kirjanpitotilin numero ja sisältö kyseiselle tilille tilitapahtumassa kirjatut summat. Positiivinen summa tarkoittaa debetiä ja negatiivinen kreditiä.

```
1.1.1970 "Karkkia"
    100: -2,56
    200:  2,56
```

Vaihtoehtoisesti voit käyttää perinteisempiä *kredit*- ja *debet*-merkintöjä. Sallittuja merkintätapoja ovat kreditille `CR`, `Cr`, `cr.`, `CREDIT`, `KREDIT` ja `C`; debetille vastaavasti `DR`, `Dr`, `dr.`, `DEBIT`, `DEBET` ja `D`. Puolen voi merkitä joko ennen rahasummaa tai sen jälkeen.

```
1.1.1970 "Karkkia"
    100: 2,56 KREDIT
    200: DEBET 2,56
```

Tampio tarkastaa, että kunkin tilitapahtuman kredit- ja debetkirjausten summat täsmäävät. Yhden tilin summan voi myös korvata merkinnällä `AUTO`, jolloin Tampio laskee sen automaattisesti siten, että kirjauksen summat ovat tasapainossa.

```
2.2. "Viikkoraha kolikot"
    425
        -2,00; -0,50
    120
        AUTO
```

Tapahtumalla voi olla myös itse määritetty tositetunnus, jonka täytyy olla samaa muotoa kuin tunnisteen. Tositetunnuksen voi kirjoittaa joko tapahtuman kuvauksen jälkeen tai ennen päivämäärää.

```
1.5. "Laina vappupalloa varten" V1
    100: 12,99
    810: AUTO
```

Itsemääritelty tositenumerointi on kätevää mm. liitettäessä pääkirjanpitoon osakirjanpitoja, joilla on oma numerointijärjestelmänsä.

Jos tunnistetta ei ole määritty, Tampio luo tapahtumalle automaattisen tositenumeron. Jos useammalla tapahtumalla on sama tositetunnus, niille luodaan yksilölliset alaindeksit.

### Päivämäärälohko

Päivämäärälohkon otsake on yksittäinen päivämäärä. Lohkon sisällä voi tilitapahtumien päivämäärän jättää määrittämättä, jolloin päivämääräksi asetetaan otsakkeen päivämäärä.
```
23.12.
    "Joululahja Matiakselle"
        100: AUTO
        200: 19,49
    "Joululahja Tarmolle"
        100: AUTO
        200: 49,95
```

### Auto-lohko

Otsakkeella `AUTO nnnn`, jossa `nnnn` on jonkin kirjanpitotilin numero, määritellyssä lohkossa kaikki tapahtumat tasapainotetaan käyttäen otsakkeen tiliä.

```
pankki = 100
23.12. ( AUTO pankki
    "Joululahja Matiakselle"
        200: 19,49
    "Joululahja Tarmolle"
        200: 49,95
)
```

Huomaa myös, että lohkoja voi laittaa sisäkkäin.

## Tiedot-osio

Tiedot-osio alkaa otsikolla `§ TIEDOT`. Osio sisältää erilaisia määritelmiä, joita käytetään raportin luonnissa. Määritelmä on muotoa `avain = "arvo"`. Tällä hetkellä ainoa määritelmä on avaimelle `lyhenne`, jonka arvoa käytetään taseen ja tuloslaskelman otsikoissa nykyisen ja vertailutilikausien yksilöintiin.

## Talousarvio

Talousarvio-osion voi aloittaa joko `§ TALOUSARVIO` tai `§ BUDJETTI` -otsikolla. Osion sisältö on yksinkertainen: lista lohkoja, joiden otsakkeina on tilinumero ja sisältönä kyseisen tilin arvioidut tulot/menot. Tilipahtumista poiketen positiivinen luku on tuloa ja negatiivinen menoa. Voit myös käyttää credit- ja debit-merkintöjä, jotka toimivat odotetulla tavalla. Talousarvio säilötään omaan tiedostoon ja sitä voi käyttää joko vertailu"kirjanpitona" tai luoda sen pohjalta oman raportin mahdollisine vertailukirjanpitoineen.

```
§ budjetti
200: -280
205: 10
415: 0
425: 130
435: 10000
```