## function chain transformeren / opschonen data

### Start belangrijkste function chain functional programming:
```js
const favorieteKleurArray = cleanColorData(favorieteKleuren, "Lievelingskleur")
const kleurOgenArray = cleanColorData(kleurOgen, kleurOgenPropertyName)
```
Deze triggert een chain van functions die alle kleuren checkt en er valide hashes van maakt om te gebruiken in mijn applicatie
https://github.com/SamSlotemaker/functional-programming/blob/d0305a1ff1dffa78417e065044e9dcdb19e925f1/SURVEYdata/dataOpschonen/kleurenOpschonen.js#L35

### Belangrijkste function Chain frontend Data: 
```js
//ophalen arrays uit de data
    const verkoopPuntenArray = data[0]; //array met verkooppunten
    const tariefDeelArray = data[1] //array met prijs informatie

    //schoon stadsnamen op
    const vermogenPerGemeenteClean = cleanVermogenInfo(vermogenPerGemeente)
    //vul tariefobjecten met uurprijs
    fillPricePerHour(tariefDeelArray)
    //voeg uurprijs toe aan verkooppunten gejoind met areamanagerid
    joinObjects(tariefDeelArray, verkoopPuntenArray, areamanageridKolom, areamanageridKolom, uurPrijsKolom, uurPrijsKolom)
    //voeg steden toe aan rdw locaties
    fillCities(verkoopPuntenArray, batchData)
    //gemiddelde uurprijs per stad
    const averageInCity = calculations.calculateAverageInArrayOfObjects(verkoopPuntenArray, uurPrijsKolom)
    //gemiddelde groei per stad
    const growthPerCity = calculations.calculateAverageGrowthPerCity(verkoopPuntenArray)
    //vul verkooppunten met beide gemiddelden
    fillSellingpointsWithAverages(verkoopPuntenArray, averageInCity, growthPerCity)
    //filter verkooppunten op benodigde data
    const scatterPlotData = arrayManipulations.filterArrayThreeColumns(verkoopPuntenArray, cityKolom, gemiddeldeUurPrijsKolom, gemiddeldeGroeiPerJaarKolom)
    //verkrijg alle unieke steden
    const uniqueScatterPlotData = arrayManipulations.uniqueArrayOfObjects(scatterPlotData, cityKolom)
    //vul een lege array met een object per unieke stad
    const useScatterPlotData = formatScatterPlotData(uniqueScatterPlotData, scatterPlotData, vermogenPerGemeenteClean)
    //verwijder laadscherm wanneer berekeningen klaar zijn
    document.querySelector('.loading').classList.add('hidden')
    //create scatterplot in dom
    scatterPlot.createScatterPlot(useScatterPlotData, gemiddeldeGroeiPerJaarKolom, gemiddeldeUurPrijsKolom)
```

## Update pattern

```js 
//this is the form element, zet naar standaard wanneer er geen change is uitgevoerd (eerste keer)
yVar = this ? this.value : yVar
//call nieuwe Y-as
yAxisG.call(yAxis)
yAxisG.selectAll('.domain').remove()
//update y-as label
yAxisG.select('text').text(yVar)

//update selection
points.transition().attr('cy', d => yScale(yValue(d)))

//enter selection
points = points.enter().append('circle')
  .on('mouseover', mouseOverEvent)
  .on('mouseout', mouseOutEvent)
  .attr('cy', d => yScale(yValue(d))) //y attribute wordt geset voor ieter item
  .attr('cx', d => xScale(xValue(d))) //x attribute wordt geset voor ieter item
  .attr('r', circleRadius) //circle radius
  .attr('fill', 'white')
//exit selection
points.exit().remove()
```