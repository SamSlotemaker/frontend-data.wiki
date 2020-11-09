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
