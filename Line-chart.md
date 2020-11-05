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

Dat kon ik op deze manier doen 
```js 
 let count = 0;
    const totalOverDates = sellingPointDatesFormattedAmericanSorted.map(date => {
        count++
        return {
            date: date,
            amount: count
        }
    })
```
Het probleem is nu dat heel veel datums dubbel zijn, dat heb ik geprobeerd op te lossen door identieke data's niet toe te voegen, alleen ging dit niet helemaal goed, doordat ik op een object value moest zoeken in een array, en ik kreeg het niet voor elkaar om te kijken of deze al bestond. Ik heb het op deze manier geprobeerd:
```js 
   const newResultArray = []
    totalOverDates.forEach((date) => {
        if (newResultArray.indexOf(date) == -1) {
            newResultArray.push(date)
        }
    })

```
Alleen is de date hier altijd uniek, omdat een herhaalde datum altijd een ander totaal aantal automaten bezit.

## line chart werkt niet
Wel kwam ik hierdoor tot de realisatie dat dit geen continue data is, waardoor een line chart eigenlijk geen erg geschikte optie is, wanneer er van een datum namelijk geen data is, lijkt het in de grafiek alsnog alsof je deze kunt aflezen, dus dit zou niet correct zijn. 


