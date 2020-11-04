In deze pagina leer ik de assen van een bar chart aan te passen, doormiddel van https://www.youtube.com/watch?v=c3MCROTNN8g&list=PL9yYRbwpkykvOXrZumtZWbuaXWHvjD8gi&index=9

Formatting axis numbers: ```d3.axisLeft(yScale).tickFormat(d3.format('.2s')```

Het verwijderen van lijnen, lijnen worden opgeslagen in de ticks en als domain.
op de groep waarop de ass gecalled wordt kun je deze op een volgende eenvoudige manier verwijderen:
```   g.append('g')
            .call(yAxis)
            .selectAll('.domain, .tick line').remove()```

