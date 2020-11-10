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

## Zoomen

### clip path
Door het zoomen komen bolletje nu ook buiten de svg en over de axis labels. Na het googelen en het scannen door andere voorbeelden zag ik hoe ze dit gedaan hebben. Er is een aparte groep gemaakt bij het tekenen van de bolletjes, dus deze groep staat los van de groep van de axis. Vervolgens wordt er een clip-path gemaakt, waardoor de bolletjes buiten het kader als het ware afgesneden worden. 