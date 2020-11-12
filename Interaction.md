## Interaction toevoegen in mijn scatterplot

je kunt in d3 eventlisteners toevoegen doormiddel van: ```   .on('mouseover', mouseOverEvent)```
Dit is een soort eventlistener in vinalla JavaScript. MouseOverEvents wordt hier getriddert op een mouse move. Deze voeg je toe op de circles wanneer je deze tekent. 

Mijn mousemove functie heb ik op deze manier vormggegeven: 
```js
       function mouseOverEvent(d, i) {
            //verwijder alle niet letter en numerieke charachters als id's
            let city = i.city;
            let id = city.replace(/[\W_]+/g, "");

            //vergroot circle radius * 2
            d3.select(this).transition().attr('r', circleRadius * 2)
                .attr('fill', 'orangered')
            //voel label toe met id om later te verwijderen
            svg.append('text')
                .attr('id', "t" + id)
                .attr('x', d.pageX - 30)
                .attr('y', d.pageY - 50)
                .text(i.city)
        } 
```
met .select(this) selecteer je de scope waarin je werkt, in de event listener is dat de circle. Op de circle voeg ik een transition toe en vergroot ik de circle radius. Daarnaast wilde ik de plaatsnaam toevoegen op de hover. Dit heb ik gedaan door simpelweg een text element toe te voegen, op de plaats waar de muis zich bevindt. Dit is namelijk de plaats waar het element moet verschijnen.
Ook voeg ik een id toe, bestaande uit de plaatsnaam, deze is namelijk altijd uniek. Met dit id kan ik het label op de mouseLeave namelijk weer verwijderen. 

### geen spaties in id's 
Ik had in het begin problemen met dat de id's niet altijd verwijderd werden bij de mouseOut, en na het zoeken van een verband leek het aan de plaatsnamen met spaties te liggen. Spaties zijn blijkbaar niet valide in html id's, dus doormiddel van ```  let id = city.replace(/[\W_]+/g, "");``` verwijder ik nu eerst de spaties voordat ik het id gebruik. 

### Meer informatie onder elkaar
Om meer informatie toe te voegen had ik enters nodig. Ik kon geen goed voorbeeld vinden om enters toe te voegen aan het text element, dus heb ik simpelweg meerdere text elementen toegevoegd, met oplopende Y attributes, zodat deze onder elkaar komen. Ook heb ik deze meerdere id's gegeven die ik later weer kon verwijderen. Deze heb ik in functies gestopt zodat ik in de hover callbacks enkel deze 2 regels nodig heb: 
```addHoverLabels(d, i, id)```
```removeHoverLabels(d, id)```


## Zoomen
Voorbeeld gebruikt: https://bl.ocks.org/aleereza/d2be3d62a09360a770b79f4e5527eea8

### inzoomen en draggen
Ik wil mijn grafiek kunnen inzoomen, om de cluttered circles beter te kunnen bekijken selecteren. Bij het imzoomen hoort uiteraard ook een drag. Het voorbeeld van de map van Danny was hierbij niet genoeg, omdat de assen ook moeten schalen. Via bovenstaand voorbeeld is dit mij gelukt.
Ik moest wel wat kleine dingen aanpassen, bijvoorbeeld het opnieuw declareren van points, in plaats van simpelweg te chainen, zodat de points attributes ook buiten de functie geraadpleegd konden worden door de zoom.
Ik call zoom nu op de svg 
```js 
var zoom = d3.zoom()
            .scaleExtent([1, 20])
            .extent([
                [0, 0],
                [width, height]
            ])
            .on("zoom", zoomed)
        svg.call(zoom);
``` 
Op zoom wordt vervolgens een eventlistener zoom toegevoegd, die een functie aanroept. 
Deze functie ziet er nu als volgt uit 
```js
function zoomed(e) {
            // create new scale ojects based on event
            var new_xScale = e.transform.rescaleX(xScale);
            var new_yScale = e.transform.rescaleY(yScale);
            // update axes
            xAxisG.call(xAxis.scale(new_xScale));
            yAxisG.call(yAxis.scale(new_yScale));
            //update points
            points = points_g.selectAll('circle').data(data)
            points
                .attr('cx', (d) => new_xScale(xValue(d)))
                .attr('cy', function (d) {
                    return new_yScale(yValue(d))
                });
        }
```
De schalen wordt opnieuw aangemaakt na een transition, 'e' is in dit geval het zoom event. Ook worden beide assen opnieuw gecalled met de getransformeerde schalen, zodat deze ook updaten. Als laatst en het belangrijkste worden de points geupdate, waardoor de CX en CY waardes geupdate kunnen worden aan de getransformeerde scales. 

### Maximale drag
Ik wilde dat er niet oneindig gedragd kon worden, omdat de gebruiker op deze manier de grafiek kwijt zou kunnen raken. In principe kun je namelijk zo ver de min in gaan als je zou willen. Na een tijd googelen heb ik clamp() gevonden, die alle waardes buiten de range terug zou brengen. Echter, samen met de drag van de zoom, zorgde dit voor een ongewenste transformatie van de grafiek, waardoor alles erg onoverzichtelijk werd.

Nadat ik zelf het event ging loggen, zag ik dat er simpelweg x en y waardes uit te lezen zijn, waarop de transform wordt toegepast. Ik heb een functie geschreven die checkt hoe ver een gebruiker voorbij de grafiek gaat, en wanneer dit gebeurt schiet de grafiek terug naar de default waarde van de as. 
```js 
 function checkMaxDragDistance(e) {
            //enkel wanneer niet ingezoomd
            if (e.transform.k == 1) {
                if (e.transform.x > maxDragDistance) {
                    e.transform.x = 20
                }
                if (e.transform.y < -maxDragDistance) {
                    e.transform.y = -20
                }
            }
        }
```
Dit gebeurt alleen wanneer de gebruiker niet is ingezoomd, zodat de gebruiker wel ingezoomd gedetailleerder en vrij kan kijken. Wanneer deze zich daarna bij het uitzoomen buiten de grafiek bevindt zal deze alsnog terugschieten.

### clip path
Door het zoomen komen bolletje nu ook buiten de svg en over de axis labels. Na het googelen en het scannen door andere voorbeelden zag ik hoe ze dit gedaan hebben. Er is een aparte groep gemaakt bij het tekenen van de bolletjes, dus deze groep staat los van de groep van de axis. Vervolgens wordt er een clip-path gemaakt, waardoor de bolletjes buiten het kader als het ware afgesneden worden. 

