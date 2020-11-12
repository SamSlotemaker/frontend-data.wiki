Ik ben begonnen met het maken van een scatterplot om mijn concept uit te werken, met behulp van Curran zijn tutorial op https://www.youtube.com/watch?v=M2s2jowLkUo&t=2s.
Ik heb eerst even een array gevuld met object om te gebruiken als test data.

```js 
 const testObject = []
    //maak random test object
    for (let i = 0; i < 40; i++) {
        testObject.push({
            vermogen: Math.floor(Math.random() * 200 + 1),
            groei: Math.floor(Math.random() * 40 + 1)
        })
    }
```
Op deze manier heb ik twee quantitatieven waardes die ik kan gebruiken in de scatter plot

## Omgebouwde bar chart
Eigenlijk is de scatterplot een omgebouwde bar chart. Wel heb ik de bar chart even moeten ombouwen naar zijn normale variant, de verticale. Dit was pijnlijker dan ik dacht omdat ik steeds in de war raakte met het omwisselen van de x en y waardes. Na anderhalf uur knoeien was het gelukt en kon ik hem gaan ombouwen naar de scatter plot

## Scatter plot
het grootste verschil in de scatter plot zit hem in het tekenen van rondjes, in plaats van rectangles. 
Oftewel: 
```js 
 g.selectAll('circle')
            .data(data)
            .enter().append('circle') //voeg rectangles toe wanneer deze niet bestaan
            .attr('cy', d => yScale(yValue(d))) //y attribute wordt geset voor ieter item
            .attr('cx', d => xScale(xValue(d))) //height wordt betpaald en geset voor ieder item
            .attr('r', circleRadius)
```
```append('circle')``` voegt de circles toe, en in plaats van een width geef je nu een x coordinaat mee. Daarnaast wordt de height vervangen door de radius die de circel moet worden. Ook worden 'x' en 'y' bij circles aangegeven met 'cy' en 'cx'. 

Ook gebruik je geen ```bandScale()``` meer maar een ```linearScale()``` bij quantitatieve waardes. De linear scale kan geen padding meer ontvangen als method. 
Omdat een scatter plot niet perse van 0 hoeft te beginnen, kun je deze vervangen door de minimale waarde. ```[d3.max(data, yValue), d3.min(data, yValue)]``` Ik heb hier zelf max en min omgedraaid, om de scatterplot vanaf links onder te laten beginnen, in plaats van links boven
d3 heeft een ingebouwde functie die een array returned van minimale waardes, namelijk: ```d3.extent(data, xValue)```
Ook heb ik de ticks nu bij beide assen toegevoegd omdat dit help met het aflezen van een scatterPlot.

## resultaat met testArray
![Imgur](https://imgur.com/F3j7XQf.png)

Ik wil nu:
* allereerst de code iets netter / meer herbruikbaar maken.
* daarna wil ik mijn data gaan formatteren zodat ik de daadwerkelijke data kan gebruiken.

## Transformeren data 
Ik ga meerdere functies schrijven om de data te transformeren naar het preciece format dat ik nodig heb. Dit was lastiger dan ik gehoopt had.
To-do:
* Uurprijs berekenen per automaat
* Uurprijs tabel combineren met Verkooppunten
* Gemiddelde uurprijs berekenen per plaats
* Gemiddeld vermogen toevoegen per plaats
* Gemiddelde groei per jaar per gebied (ik denk dat dit het totale aantal toegevoegde automaten wordt, gedeeld door het aantal zelfgekozen jaren)
* Array van objecten maken met: plaats, gemiddelde groei, gemiddeld vermogen, gemiddelde uurprijs

### gemiddelde uurprijs berekenen per plaats:
Ik heb met de gemiddelde uurprijs berekenen een soortgelijke functie kunnen gebruiken als die van het tellen van de items in een array. Alleen heb ik deze moeten ombouwen naar een functie die een array aanneemt, waarbij naar het totaal aantal getelde items ook steeds de prijs bij het object werd opgeteld. Hierdoor kon ik uiteindelijk de prijs delen door het totaal aantal keren dat de stad voorkwam. Het was even vervelend en erg goed nadenken maar uiteindelijk is het gelukt.
LINK NAAR CODE

### gemiddelde groei per jaar berekenen per plaats:
Dit is iets lastiger, omdat ik nu naar het tellen hoe vaak een stad voorkomt, ook moet bijhouden in welke jaren dit gebeurt. In pseudocode zal het zoiets moeten worden:

* tel aantal keer dat een stad voorkomt (dit is de totale hoeveelheid toegevoegde automaten)
* kijk naar het vroegte waarin een automaat is toegevoegd, en trek deze af van het laatste jaar (dit is het verschil in jaren)
* deel aantal toegevoegde automaten door het verschil in jaren (gemiddelde groei per jaar)

de grootste uitdaging hier was een probleem dat ik had met max en min. Max en Min neemt een array van nummers, maar heeft blijkbaar moeite met daadwerkelijke arrays, hierdoor kreeg ik als waarde vaan NaN. Het probleem heb ik weten op de lossen door de spread operator te gebruiken. Hierdoor kunnen de max en min functies de arrays lezen als losse getallen.

## uiteindelijke chain 
```js 
 //vul tariefobjecten met uurprijs
    fillPricePerHour(tariefDeelArray)
    //voeg uurprijs toe aan verkooppunten gejoind met areamanagerid
    joinObjects(tariefDeelArray, verkoopPuntenArray, 'areamanagerid', 'areamanagerid', 'uurPrijs', 'uurPrijs')
    //voeg steden toe aan rdw locaties
    fillCities(verkoopPuntenArray, batchData)
    //gemiddelde uurprijs per stad
    const averageInCity = calculations.calculateAverageInArrayOfObjects(verkoopPuntenArray, 'uurPrijs')
    //gemiddelde groei per stad
    const growthPerCity = calculations.calculateAverageGrowthPerCity(verkoopPuntenArray)
    //vul verkooppunten met beide gemiddelden
    fillSellingpointsWithAverages(verkoopPuntenArray, averageInCity, growthPerCity)
    //filter verkooppunten op benodigde data
    const scatterPlotData = arrayManipulations.filterArrayThreeColumns(verkoopPuntenArray, 'city', 'gemiddeldeUurPrijs', 'gemiddeldeGroeiPerJaar')
  ```
met deze chain kan ik uiteindelijke alle tabellen samenvoegen en vullen met de juiste omgerekende informatie die ik nodig heb voor mijn scatter plot.

de daadwerkelijke functions staan in https://github.com/SamSlotemaker/frontend-data/blob/main/public/script/modules/calculations.js
