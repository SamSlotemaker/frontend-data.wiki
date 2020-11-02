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

Het eerste probleem was het returnen van een promise