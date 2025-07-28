

## Lohkot

Lähes kaikki kirjanpitodata kuvataan erinäisinä *lohkoina*, joilla on *otsake* ja *sisältö*. Sisältö on *erotinmerkeillä* erotettu lista lohkoja tai *atomeja*. Erotinmerkkejä ovat `;` ja rivinvaihto. Lohkon otsake on lista ennaltamääritellynlaisia atomeja, ja se määrittää lohkon merkityksen. Sisältö seuraa otsaketta, ja sen alku ja loppu voidaan määritellä kolmella tavalla. Esimerkeissä alempana voidaan käyttää mitä tahansa näistä tavoista sekaisin.

### Sulut

Lohkon sisällön voi kääriä sulkeisiin. Mitkä tahansa Unicode-standardin [Bidi-sulkeet](https://www.unicode.org/Public/16.0.0/ucd/BidiBrackets.txt) käyvät, kunhan suljet lohkon avaavaa sulkumerkkiä vastaavalla sulkevalla merkillä.

```
otsake (a; b; c)
9999 0 [1; 3; 10]
⟪"åäö"⟫
```

### Sisennys

Sisällön voi myös aloittaa sisennyksellä. Töllöin kaikkien lohkon sisällä olevien rivien tulee olla samalla sisennystasolla, ellet aloita uutta lohkoa, jolloin sisennystasoa on luonnollisesti taas nostettava.

```
abc
    1; 2; 3

abc
    1
    2
    3
```

### Kaksoispiste

Lyhyiden sisältöjen määrittämiseen voi käyttää kaksoispistettä. Kaksoispiste avaa lohkon sisällön ja se suljetaan rivinvaihtoon (tai tiedoston loppuun). Seuraavat lohkot ovat identtisiä

```
abc (1; 2; 3)

abc: 1; 2; 3
```

Kaksoispistelohkoja voi laittaa myös sisäkkäin. Esim. lohkon `1(2(3))` voi kirjoittaa

```
1: 2: 3
```

## Atomit

### Luku

Luku on kokonaisluku tai se voi sisältää desimaaliosan. Desimaalierottimena voi käyttää sekä pistettä että pilkkua.

```
1
1942
0
2,56
0.9
```

### Tunniste

Tunniste alkaa kirjainmerkillä jota voi seurata mikä tahansa määrä kirjaimia, numeroita ja alaviivoja.

```
pankki
Ö__Ä__
H2
風
```

### Merkkijono

Merkkijonot kääritään lainausmerkkien sisään. Lainausmerkeiksi käyvät `"` ja `'`, mutta myös mitkä tahansa Unicode-kategorioihin `Pi` tai `Pf` kuuluva merkki käy. Avaavan ja sulkevan lainausmerkin on oltava sama. Jos siis haluat käyttää tiettyä lainausmerkkiä merkkijonon osana, kirjoita merkkijono toisenlaisten merkkien sisään. Merkkijono ei voi sisältää rivinvaihtoja.

### Päivämäärä

Päivämäärä on muotoa `d.m.y`, jossa `d` tarkoittaa päivää, `m` kuukautta ja `y` vuotta. Vuoden voi kirjoittaa kokonaan (`1.1.2025`) tai lyhennettynä (`1.1.25`). Jälkimmäisessä tapauksessa oletetaan päivämäärän olevan 2000-luvulla. Muista kuin dokumentin ensimmäisestä päivämäärästä vuosiluvun voi myös jättää kokonaan pois (`1.1.`), jolloin vuodeksi tulkitaan dokumentissa viimeksi esiintynyt vuosi.

## Muut lausekkeet

### Alias

Tilikartan tilille voi luoda aliaksen, joka on muotoa `tilin_nimi = 1234`, eli tunniste, yhtäsuuruusmerkki ja tilin numero. Aliasta voi käyttää tilinumeron sijasta missä tahansa lausekkeessa. Lohkon sisällä määritelty alias on voimassa vain kyseisen lohkon sisällä.

### Osio

Osio avataan otsikolla. Otsikko koostuu `§`-merkistä, jota seuraa osion nimi. Muutamat nimet on varattu erityisille osioille. Kirjainkoolla ei ole väliä, eli `§ OSIO`, `§osio` ja `§ Osio` tarkoittavat kaikki samaa.

### Kommentti

Kommentti alkaa kahdella yhdysmerkillä (`--`) ja päättyy rivin päättyessä.
