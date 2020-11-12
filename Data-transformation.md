voorbeelden van verkregen objecten

### Tabel met informatie over verkooppunte
```js
{areamanagerid: "299",
sellingpointid: "8711",
startdatesellingpoint: "20180604", 
sellingpointdesc: "Parkeerterrein Didamsestraat", 
location: {latitude: "51.928164446", longitude: "6.078784008"}
sellingpointdesc: "Parkeerterrein Didamsestraat",
sellingpointid: "8711",
startdatesellingpoint: "20180604"}
```

### Tabel met prijsinformatie van gebieden
```js
{amountcumulative: "0",
amountfarepart: "0",
areamanagerid: "34",
enddatefarepart: "20170102",
enddurationfarepart: "4",
farecalculationcode: "BEZVGBZ",
startdatefarepart: "20161101",
startdurationfarepart: "0",
stepsizefarepart: "4",
}
```

### plaatsnaam bij geodata
Ik heb zelf de plaatsnamen gezocht bij de geolocatie, het proces hiervan kun je vinden op https://github.com/SamSlotemaker/frontend-data/wiki/Geodata-omzetten-naar-plaatsnamen

```js
{latitude: "51.928164446", longitude: "6.078784008", city: "Zevenaar"}
```

### Vermogen per gemeente
```js
{gemeente: "Aalsmeer", vermogen: "114"}
```
## Doel
Ik heb een format nodig waarbij ik een array van objecten heb, met als properties:
* plaatsnaam
* gemiddelde prijs per uur van het parkeren per plaats (uitrekenen doormidden van stepsize en stepduration, door areamanagerid te koppelen met parkeerautomaten en de geolocatie om te rekenen naar plaatsnaam 
* gemiddelde groei in parkeerautomaten per jaar, uitrekenen door het totaal aantal parkeerautomaten dat is toegevoegd in een stad, en het verschil te berekenen tussen het eerste en laatste jaar uit de database waarin er hier een automaat is toegevoegd
* gemiddeld vermogen in de plaats koppelen doormiddel van plaatsnaam

### Uiteindelijke format ter visualisatie
```js
{city: "Zevenaar", gemiddeldeUurPrijs: 0.9000000000000002, gemiddeldeGroeiPerJaar: 16, vermogen: 34.8}
```

Gedetailleerder proces vind je op https://github.com/SamSlotemaker/frontend-data/wiki/Scatter-plot
De code vind je in mijn modules, met in het bijzonder: https://github.com/SamSlotemaker/frontend-data/blob/main/public/script/modules/formatData.js