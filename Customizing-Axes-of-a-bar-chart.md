In deze pagina leer ik de assen van een bar chart aan te passen, doormiddel van https://www.youtube.com/watch?v=c3MCROTNN8g&list=PL9yYRbwpkykvOXrZumtZWbuaXWHvjD8gi&index=9

Formatting axis numbers: ```d3.axisLeft(yScale).tickFormat(d3.format('.2s')```

Het verwijderen van lijnen, lijnen worden opgeslagen in de ticks en als domain.
op de groep waarop de ass gecalled wordt kun je deze op een volgende eenvoudige manier verwijderen:
```
g.append('g')
         .call(yAxis)
         .selectAll('.domain, .tick line')
         .remove()
```
Om later nog een label toe te kunnen voegen heb je de groep weer nodig, dus moet je deze opdelen in variabelen

```
 const xAxisG = g.append('g')
     .call(xAxis)

 xAxisG
     .attr('transform', `translate(0, ${innerHeight})`)
     .selectAll('.domain, .tick line').remove()
```

Labels
Labels toevoegen is gebeurt op een zelfde manier. Je voegt deze toe aan de groep van de assen, met x en y waardes. 
```
  xAxisG.append('text')
            .attr('y', 40)
            .attr('x', innerWidth / 2)
            .attr('fill', 'white')
            .text('jaar')
```

Je kunt ook eenvoudig classes toevoegen om deze later te stylen.
```
.attr('class', 'axis-label')
```

Om de tick strepen aan te passen kun je ```.tickSize()``` gebruiken op de assen. 
```
    .tickFormat(xAxisTickFormat)
            .tickSize(-innerWidth)
```

## Resultaat
![Imgur](https://imgur.com/9ngWB6y.png)