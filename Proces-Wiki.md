Welcome to the my-app-project wiki!
# Voor de TechTrack 
Voor de techtrack begon was ik al bezig met data visualiseren van de Schiphol API. Dit wilde in doen om data te hebben voor het eerder deel van de minor information design(datavis). Wat ik allemaal hiervoor had gedaan staat ook beschreven in deze wiki.


Toen ik begon met het werken aan de Schiphol API, was mijn eerste stap om de documentatie goed door te nemen en te begrijpen hoe de API functioneert. Dit hielp me om inzicht te krijgen in de benodigde endpoints, parameters en mogelijke beperkingen zoals authenticatievereisten. Het leek in eerste instantie vrij eenvoudig om vluchtgegevens op te halen, maar ik merkte al snel dat er meer bij kwam kijken, zoals het goed opzetten van een HTTPS-verzoek en het omgaan met bepaalde technische uitdagingen.

De Schiphol API is eigenlijk niet gebouwd voor eenvoudige JavaScript-aanroepen vanuit de browser. Dit komt doordat de API vaak beveiligingsmechanismen heeft die niet goed samenwerken met de CORS-beperkingen van browsers. Dit maakt het lastig om direct via JavaScript vanuit de browser data op te halen. Door een server als tussenstation in te stellen, kan ik de API op de juiste manier aanroepen, de benodigde headers toevoegen en de data vervolgens veilig naar mijn frontend sturen, zonder dat ik tegen deze beperkingen aanloop.
### Node.js
Ik heb een server opgezet met Node.js en Express om data van de Schiphol API op te halen. Dit was nodig omdat de API beveiligd is en alleen verzoeken accepteert met specifieke headers, zoals app_id en app_key. Bovendien liep ik tegen een probleem aan met CORS-beperkingen (Cross-Origin Resource Sharing), waardoor directe verzoeken vanuit de browser werden geblokkeerd.

Door een proxy-server te maken, kon ik deze beperkingen omzeilen. De server stuurt mijn verzoeken door naar de API, inclusief de vereiste headers, en retourneert de response naar mijn frontend. Op deze manier kan ik de vluchtgegevens die ik nodig heb correct ophalen en weergeven op mijn website.
```
const express = require("express");
const axios = require("axios");
const cors = require("cors");
```
https://webbrowsertools.com/test-cors/ (bron voor het debuggen van het CORS probleem) 
https://github.com/OzgurKarakas/Schiphol ( iemand anders die ook heeft gewerkt met de schiphol API en die tegen CORS aan liep)



Toen ik eenmaal een respons van de API kreeg, werd ik geconfronteerd met nieuwe uitdagingen. De JSON-structuur van de respons was gedetailleerd en vereiste dat ik me goed verdiepte in hoe ik deze data kon verwerken. Daarnaast ontdekte ik dat de vluchtgegevens verdeeld waren over meerdere pagina’s, wat betekende dat ik een script moest schrijven om de paginatie af te handelen. Hierbij heb ik ook een rate-limit mechanisme toegevoegd om ervoor te zorgen dat ik niet te veel verzoeken in korte tijd verstuurde, wat tot blokkeringen had kunnen leiden.




## Data connectie zichtbaar maken 

Vervolgens heb ik gewerkt aan het dynamisch weergeven van de opgehaalde vluchtgegevens op een HTML-pagina. Hiervoor heb ik een script geschreven dat de data overzichtelijk toont in een container op de pagina. Het was belangrijk om de gegevens leesbaar en visueel aantrekkelijk te maken, dus ik besteedde extra aandacht aan styling en het ontwerpen van een intuïtieve layout. Dit proces liet me ook zien hoe belangrijk foutafhandeling is, zodat gebruikers duidelijke feedback krijgen als er iets misgaat.

Elk van deze kaartjes was een apart HTML-element, vaak met een gestructureerd formaat zoals een <div>, waarop ik CSS toepaste om ze visueel aantrekkelijk te maken. Zo kreeg elke vlucht een eigen ‘blok’ op de pagina, en werd de informatie duidelijk gepresenteerd.
# Tijdens de Tech-Track

## GeoJson 

Ik was al begonnen met experimenteren met de Geojson voordat we daar les van hebben gehad. Het proces begon met het ophalen van de juiste GeoJSON-gegevens, die coördinaten en andere geografische informatie bevatten. Ik wilde deze data gebruiken om locaties visueel weer te geven op de kaart.

Het eerste obstakel was het begrijpen van de structuur van de GeoJSON-data, omdat het verschillende soorten geografische objecten bevat, zoals punten, lijnen en polygonen. Ik moest ervoor zorgen dat de data goed werd geladen en correct werd geïnterpreteerd door de kaartbibliotheek die ik gebruikte (D3.js).

Uiteindelijk kreeg ik het voor elkaar om de GeoJSON-gegevens correct in mijn webapplicatie te integreren, waardoor de kaart interactief en werd voor de gebruiker. 

## Twee GeoJson's combineren 
Ik wilde twee verschillende GeoJSON-bestanden combineren om een meer gedetailleerde en informatieve kaart te maken. Het eerste bestand bevatte de tekening van de wereld, een geometrische representatie van de continenten en landen, terwijl het tweede bestand een lijst van vliegvelden over de hele wereld bevatte, gepresenteerd als punten op de kaart.

Mijn doel was om de wereldkaart als achtergrond te gebruiken en de vliegvelden als interactief laag bovenop die kaart te plaatsen. Dit zou de gebruikers in staat stellen om zowel de geografische indeling van de wereld te zien, als de locaties van de luchthavens te verkennen. Het combineren van deze twee bestanden was niet zo eenvoudig als het gewoon laden van de data. Ik moest ervoor zorgen dat de coördinaten van de vliegvelden precies overeenkwamen met de juiste locatie op de wereldkaart.
Uiteindelijk heb ik voor nog extra interactiviteit ervoor gezorgd dat waar de gebruiker overheen hovert het land onder de muis een andere kleur krijgt.
```
// Load the geographical data and airport data
const geoResponse = await fetch("/custom.geo.json");
geoData = await geoResponse.json();
```
const airportResponse = await fetch("/airport.geojson");
airportData = await airportResponse.json();

## hover data toevoegen 

Ik wilde ervoor zorgen dat de juiste gegevens van de landen en vliegvelden getoond werden wanneer ik er met de muis overheen hoverde. Dit zou de gebruikerservaring verbeteren door interactieve informatie te bieden zonder dat ze hoeven te klikken.

Om dit te bereiken, heb ik een hover-effect toegevoegd aan de landen op de kaart en aan de luchthavens. In de Svelte-component heb ik de on:mouseover- en on:mouseout-evenementen gebruikt voor de landen en luchthavens. Wanneer de gebruiker over een land hovert, wordt het land benoemd in een tooltip, en ik filterde de luchthavens die in dat land lagen. Deze luchthavens worden dan ook weergegeven in de tooltip, zodat de gebruiker direct ziet welke vliegvelden er binnen het geselecteerde land vallen.

Daarnaast heb ik de positie van de tooltip dynamisch aangepast aan de muispositie met behulp van de pageX en pageY coördinaten. Hierdoor blijft de tooltip altijd dichtbij de cursor, zonder de kaart te blokkeren. Dit alles werkt samen om de interactie intuïtief te maken, waarbij de gebruiker met de muis over de landen en luchthavens kan bewegen om meer informatie te krijgen, zoals de lijst van luchthavens in dat specifieke land. Het was een vrij eenvoudige implementatie, maar het maakte de kaart een stuk meer interactief. 

## Vluchten optellen
Het doel was om inzichtelijk te maken hoeveel vluchten er vanuit Schiphol naar elk land gingen.

Eerst haalde ik de vluchtgegevens op via de API, waarin voor elke vlucht de bestemming werd gegeven met een IATA-code. Deze data bevatte ook aanvullende informatie zoals de route en het aantal stops. Vervolgens heb ik de GeoJSON-data van de luchthavens ingeladen. Elk vliegveld in deze data was gekoppeld aan een land via eigenschappen zoals de IATA-code en de landnaam. Dit maakte het mogelijk om de bestemmingscodes van de vluchten te koppelen aan de luchthavens en uiteindelijk aan de landen.

Daarna schreef ik een functie die alle bestemmingen in de vluchtdata doorliep. Voor elke bestemming controleerde de functie welke luchthaven in de GeoJSON-data overeenkwam met de IATA-code. Vervolgens keek ik naar het bijbehorende land van die luchthaven en verhoogde ik een teller voor dat land. Dit alles werd opgeslagen in een object waarin de landnamen als sleutel dienden en het totaal aantal vluchten als waarde werd opgeslagen.

## Dark mode
De achtergrond van de kaart is aangepast naar een diepe, bijna zwarte kleur, terwijl de landen en andere elementen contrasterende tinten kregen. Zo wordt Nederland bijvoorbeeld geaccentueerd met een opvallende turquoise kleur, terwijl andere landen een subtiele donkere tint behouden. Dit zorgt ervoor dat belangrijke gebieden onmiddellijk opvallen zonder overweldigend te zijn. De luchthavens worden weergegeven als kleine paarse punten, die goed zichtbaar zijn op de donkere achtergrond.
```
paars (vliegvelden)  - #bb86fc
turquoise(Nederland_ - #03DAC5 
landen kleur - #1F1B24
```
## lijnen
Het maken van de lijnen die Schiphol verbinden met de bestemmingsluchthavens was een uitdagend maar leerzaam proces. Het idee was om met D3.js dynamische lijnen te tekenen die vanuit Schiphol naar de locaties van de bestemmingen lopen. Hoewel het concept eenvoudig leek, liep ik tegen een aantal technische obstakels aan tijdens de implementatie.

Eerst gebruikte ik de GeoJSON-data van de luchthavens om de coördinaten van de bestemmingen te achterhalen. Met D3’s geoMercator-projectie kon ik deze coördinaten omzetten naar pixelposities op de kaart. Schiphol kreeg een vaste coördinaat, terwijl de bestemmingen dynamisch werden berekend op basis van de vluchtdata.

De eerste uitdaging kwam bij het tekenen van de lijnen. Mijn initiële poging was om eenvoudige SVG-lijnen te tekenen en deze met een standaard d3.transition()-animatie te laten groeien. Dit werkte echter niet zoals verwacht: de lijnen begonnen niet netjes vanaf Schiphol of bewogen op onvoorspelbare manieren. Na wat debugging realiseerde ik me dat de problemen vooral lagen in het werken met projectiecoördinaten en het combineren van animaties met de juiste data-binding.

Om dit op te lossen, zorgde ik ervoor dat de lijnen eerst volledig op Schiphol begonnen, met zowel hun start- als eindpunt op dezelfde plek. Daarna gebruikte ik een transitie om de eindpunten naar de bestemmingen te laten bewegen. Hierbij heb ik een aangepaste overgangsfunctie toegepast met easeLinear, zodat de animatie vloeiend verliep. Tegelijkertijd implementeerde ik een schaal om de dikte van de lijnen aan te passen aan het aantal vluchten naar elke bestemming. Dit maakte de visualisatie niet alleen dynamisch maar ook informatief.

```
function drawSimplePaths(svg) {
    if (!airportData || !flightData) return;

    // Schiphol's geprojecteerde coördinaten
    const schipholProjected = projection(schipholCoords);

    // Aggregaat vluchten op basis van bestemmings-IATA
    const destinationCounts = {};
    flightData.forEach(flight => {
        const destinations = flight.route?.destinations || [];
        if (destinations.length > 0) {
            const destinationIATA = destinations[0];
            if (!destinationCounts[destinationIATA]) {
                destinationCounts[destinationIATA] = 0;
            }
            destinationCounts[destinationIATA]++;
        }
    });

    // Schaal voor lijndikte
    const lineWidthScale = d3.scaleLinear()
        .domain([1, d3.max(Object.values(destinationCounts))])
        .range([0.5, 5]); // Pas de range aan voor de gewenste dikte

    // Teken de lijnen
    Object.entries(destinationCounts).forEach(([destinationIATA, count]) => {
        const destinationAirport = airportData.features.find(airport => airport.properties.iata === destinationIATA);

        if (destinationAirport) {
            const destinationCoords = destinationAirport.geometry.coordinates;
            const destinationProjected = projection(destinationCoords);

            if (schipholProjected && destinationProjected) {
                const line = svg.append("line")
                    .attr("x1", schipholProjected[0])
                    .attr("y1", schipholProjected[1])
                    .attr("x2", schipholProjected[0]) // Start bij Schiphol
                    .attr("y2", schipholProjected[1]) // Start bij Schiphol
                    .attr("stroke", "orange")
                    .attr("stroke-width", lineWidthScale(count)) // Gebruik geschaalde dikte
                    .attr("opacity", 0.7);

                // Animeren van de lijn
                line.transition()
                    .duration(2000) // Duur van de animatie
                    .ease(d3.easeLinear) // Linear animatie voor een vloeiend effect
                    .attr("x2", destinationProjected[0]) // Eindpositie
                    .attr("y2", destinationProjected[1]);

                // Sla de lijnen op voor latere updates
                lineElements.push({
                    line,
                    schiphol: schipholProjected,
                    destination: destinationProjected
                });
            }
        }
    });
}
```
## Optimalisatie
Tijdens het ontwikkelen van de kaartvisualisatie maakte ik bewust de keuze om één lijn per bestemming te trekken in plaats van een lijn voor elke afzonderlijke vlucht. De reden hiervoor was simpel: prestaties.

Elke vlucht visualiseren met een aparte lijn klinkt aantrekkelijk en zou technisch mogelijk zijn, maar het genereren van honderden of zelfs duizenden lijnen tegelijk bleek een enorme belasting voor de browser en de computer. Dit leidde niet alleen tot een merkbare vertraging, maar maakte de kaart ook onoverzichtelijk. Een teveel aan lijnen zorgde voor een chaotisch beeld waarin patronen en belangrijke routes moeilijk te onderscheiden waren.

Daarom besloot ik om alle vluchten naar dezelfde bestemming te groeperen en slechts één lijn per bestemming te tekenen. De dikte van de lijn werd bepaald door het aantal vluchten naar die specifieke locatie, wat een visueel overzicht gaf van drukke routes zonder de prestaties te beïnvloeden. 

```
const lineWidthScale = d3.scaleLinear()``
    .domain([1, d3.max(Object.values(destinationCounts))]) // Van 1 vlucht naar het maximale aantal``
    .range([0.5, 5]); // Pas bereik aan voor lijndikte indien nodig``

//atribuut bij de lijnen``
.attr("stroke-width", lineWidthScale(count)) // Gebruik de geschaalde waarde``
```



