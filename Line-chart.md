Ik wil nu een linechart gaan maken met het totaal aantal automaten in de loop der jaren. Ik wil daarvoor eerst de array met jaren kunnen omzetten naar Dates en deze kunnen sorteren.
Dat heb ik gedaan met 
```js
const sellingPointDate = arrayManipulations.filterArray(verkoopPuntenArray, columnStartDateSellingpoint)
const refactoredSellingPointDates = cleanData.refactorDates(sellingPointDate)
const sellingPointDatesFormattedAmerican = refactoredSellingPointDates.map(date => {
        if (date != -1) {
            const factoredDate = `${date.year}-${date.month}-${date.day}`
            return new Date(factoredDate)
        } else {
            console.log(date)
            return -1
        }
    })
    const sellingPointDatesFormattedAmericanSorted = arrayManipulations.sortArraySmallToLarge(sellingPointDatesFormattedAmerican)
```

Op deze manier heb ik dates die ik kan gebruiken voor de x-as van een line-chart.
Nu wil ik nog het totale aantal toegevoegde automaten hebben, hiervoor moet ik een beginpunt nemen en hier steeds bij optellen wanneer er een nieuwe wordt toegevoegd.

