Functional programming principes

## kleine return functies
zoals:
```js
//returns copy from given array
export function copyArray(array) {
    let newArray = [...array]
    return newArray
}

//returns filtered array on given column
export function filterArray(array, column) {
    return array.map(arrayItem => arrayItem[column])
}
```
Op deze manier ontwikkel je leesbare code zonder dat er bijwerking aan je functies zitten.

## hou leesbare code bovenaan en functies onderaan
Zo hou je de code leesbaar voor anderen, zonder dat zij precies hoeven te weten hoe de functies in elkaar zitten.
Zoals:
```js
const averageInCity = calculations.calculateAverageInArrayOfObjects(verkoopPuntenArray, 'uurPrijs')
    //gemiddelde groei per stad
    const growthPerCity = calculations.calculateAverageGrowthPerCity(verkoopPuntenArray)
    //vul verkooppunten met beide gemiddelden
    fillSellingpointsWithAverages(verkoopPuntenArray, averageInCity, growthPerCity)
    //filter verkooppunten op benodigde data
    const scatterPlotData = arrayManipulations.filterArrayThreeColumns(verkoopPuntenArray, 'city', 'gemiddeldeUurPrijs', 'gemiddeldeGroeiPerJaar')
```
Alle functie aanroepingen staan bovenaan, waarbij je de daadwerkelijke functie declaraties niet afleiden van de flow
## geen floating variabelen
zoals
```
const uurPrijsKolom = 'uurPrijs'
joinObjects(tariefDeelArray, verkoopPuntenArray, areamanageridKolom, areamanageridKolom, uurPrijsKolom, uurPrijsKolom)
```
Op deze manier kun je variabelen herbruiken, is je code leesbaarder en makkelijker aan te passen

## algemene functies
Hou functies en naamgeving algemeen, zodat deze herbruikbaar zijn in zowel het huidige project als andere projecten
zoals:
```js 
export function sortArrayLargeToSmall(array, property) {
    let newArray = copyArray(array)
    //check of er een property is meegegeven voor sorteren van objecten
    if (typeof property == 'undefined') { //geen property meegegeven
        let newArray = copyArray(array)
        return newArray.sort((a, b) => {
            return b - a
        })
    }
    //wel property meegegeven
    return newArray.sort((a, b) => {
        return b[property] - a[property]
    })
}
```
De namen zijn hier zo gegeven zodat dit in een andere plaats ook logisch zou zijn. Ook kan de functie zowel voor een enkele array gebruik worden, of voor een property uit een array. De functie werkt ook wanneer er geen property is meegegeven.
