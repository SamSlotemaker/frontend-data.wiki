Ik wilde een manier om geoData om te zetten naar plaatsnamen. Ik ben uitgekomen op een reverse geocoding api van:
https://apidocs.geoapify.com/docs/geocoding/getting-started/geocoding

Hierbij kun je een fetch doen op een api met meegegeven coordinaten, waarbij je alle informatie terugkrijgt over deze plek (straat, plaatsnaam, land, etc.)
```https://api.geoapify.com/v1/geocode/reverse?lat=49.332184526818025&lon=11.27818147303799&lang=de&limit=10&apiKey=YOUR_API_KEY```
De API key heb ik vervangen met een eigen key door een account aan te maken. lat en lon ga ik zelf vervangen met steeds eigen coordinaten.

Ik heb om te testen even de coordinaten van een willekeurige plek in nederland gepakt, heerhuguwaard in dit geval, en deze op een volgende manier met de API getest: 

```js 
let lat = "52.654419"
let lon = "4.802728"
let reverseGeoURL = 'https://api.geoapify.com/v1/geocode/reverse?lat=' + lat + '&lon=' + lon + '&lang=en&limit=1&apiKey=3f7178ec150147b68f8f7517b79b7ebe'
getData(reverseGeoURL)
    .then(result => {
        return result.json()
    })
    .then(data => {
        const city = data.features[0].properties.city
        console.log(city)
    })
```
Ik krijg een object terug uit de result.json() waar ik vervolgens zelf de plaatsnaam uit ophaal. 
Ik console log hier heerhugowaard. Ik wil in mijn eigen programma de lat en lon variabele zelf gaan vullen door de locaties van de verschillende plaatsen in nederland. 

## Lokaal opslaan
Voor iedere locatie de api raadplegen is enorm langzaam en ook niet mogelijk, omdat ik met een gratis account geen oneindig aantal requests mag doen. Ik denk er aan om de geo locaties in 1 keer om te zetten naar plaatsnamen, en deze lokaal op te slaan. Zodat ik de geolocatie vervolgens altijd lokaal terug kan zoeken met de bijbehorende plaatsnaam.

Het eerste probleem was het returnen van een promise. 

```js 
        function arrayGeoToPlace(array) {
            const emptyArray = []
            array.forEach(verkoopPunt => {
                const latitude = verkoopPunt.location.latitude
                const longitude = verkoopPunt.location.longitude
                const placeName = reverseGeo.geoToPlacename(latitude, longitude)
                console.log(placeName)
                placeName.then(
                        data => {
                            emptyArray.push({
                                latitude: latitude,
                                longitude: longitude,
                                city: data
                            })
                            return emptyArray
                        }
                    )
                    .then(data => {
                        console.log(data)
                    })
            })
        }

```
Ik probeerde het eerst op deze manier. Maar het was op deze manier niet mogelijk om een array te vullen, omdat er gebruik wordt gemaakt van asynchrone code. Ik heb het uiteindelijk op deze manier opgelost, door een array te vullen met de Promises en deze te resolven met Promise.all
```js const arrayTest = [verkoopPuntenArray[0], verkoopPuntenArray[1], verkoopPuntenArray[3]]

        function arrayGeoToPlacename(array) {
            const promiseArray = []
            array.forEach(verkoopPunt => {
                const latitude = verkoopPunt.location.latitude
                const longitude = verkoopPunt.location.longitude
                promiseArray.push(reverseGeo.geoToPlacename(latitude, longitude))
            });
            Promise.all(promiseArray).then((data) => {
                const newArray = [];
                data.forEach((element, index) => {
                    newArray.push({
                        latitude: array[index].location.latitude,
                        longitude: array[index].location.longitude,
                        city: element
                    })
                })
                console.log(newArray)
            })
        }
        arrayGeoToPlacename(arrayTest)
```

de array is hier alleen nog steeds enkel beschikbaar binnen de promise.all.then, dus ik wil hem eigenlijk nog iets netter maken. uiteindelijk is het me gelukt door de volledige promise.all functie te returnen, waardoor ik deze in het andere bestanden kan resolven met promise.all

Nu heb ik nog een manier nodig om mijn object op te slaan naar mijn computer, zodat ik de api niet meer hoef raad te plegen.

## File lokaal opslaan
Ik heb op stackoverflow een simpele manier gevonden om mijn object op te slaan. Ik maak er simpelweg eerst JSON van, waarna ik een button simuleer waar direct op geklikt wordt en de json download in een lokaal file.
https://stackoverflow.com/questions/34156282/how-do-i-save-json-to-local-text-file


## Verwijderde manier

```js 

//returns array with promises with geolocation and placename from given array
export function arrayGeoToPlacename(array) {
    const promiseArray = []
    //voer op elk item in de array de API call uit
    array.forEach(place => {
        const latitude = place.location.latitude
        const longitude = place.location.longitude
        promiseArray.push(geoToPlacename(latitude, longitude))
    });
    //return array of promises with place information
    return Promise.all(promiseArray).then((data) => {
        const newArray = [];
        data.forEach((element, index) =>
            //push object naar array met informatie over plaats
            {
                newArray.push({
                    latitude: array[index].location.latitude,
                    longitude: array[index].location.longitude,
                    city: element
                })
            })
        return newArray;
    })
}

//returns promise with placename from given geolocation
export function geoToPlacename(lat, lon) {
    let reverseGeoURL = 'https://api.geoapify.com/v1/geocode/reverse?lat=' + lat + '&lon=' + lon + '&lang=nl&limit=1&apiKey=3f7178ec150147b68f8f7517b79b7ebe'
    return getData(reverseGeoURL)
        .then(result => {
            return result.json()
        })
        .then(data => {
            const city = data.features[0].properties.city
            return city
        })
}
```
## Batch ophalen

Ik heb afgelopen 2 dagen gewerkt met een zelfgebouwde constructie, waarbij de API steeds opnieuw geraadpleegd zou moeten worden. Laurens kwam ermee of er geen manier was om een array mee te geven en hij heeft toen een endpoint gevonden die als batch uitgevoerd kan worden. Hierdoor kan ik in 1 request meerdere locaties ophalen.
https://apidocs.geoapify.com/docs/batch/getting-started/about
Deze heeft een limiet van 1000 plaatsen per keer, dus ik ga met een limiet en offse op de RDW data werken. 

Ik moest alleerst mijn data zo formatteren zodat de api er mee kon werken:
```js 
const nieuweVerkoopArray = verkoopPuntenArray.map((punt, index) => {
        const object = {
            id: index,
            params: {
                lat: punt.location.latitude,
                lon: punt.location.longitude
            }
        }
        return object
    })
```
en deze geef ik nu op devolgende manier mee als input: 
```js
   var useApiData = {
        "api": "/v1/geocode/reverse",
        "params": {
            "lang": "nl",
        },
        "inputs": nieuweVerkoopArray
    };
  //call function which returns promise of results 
   reverseGeo.batchGeo(useApiData).then(data => {
        console.log(data)
    })
```
Ik heb de code van de API omgebouwd zodat hij de resulaten precies teruggaf zoals ik dat wilde, de volledige code kun je vinden op: PLAATS LINK
Uiteindelijk ben ik nu overgebleven met 15 .txt bestanden die ik nu ga samenvoegen tot 1 javascript bestand 
![Imgur](https://imgur.com/5ae27lK.png)