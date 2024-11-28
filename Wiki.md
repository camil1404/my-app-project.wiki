Welcome to the my-app-project wiki!
# Voor de TechTrack 
Voor de techtrack begon was ik al bezig met data visualiseren van de Schiphol API. Dit wilde in doen om data te hebben voor het eerder deel van de minor information design(datavis). Wat ik allemaal hiervoor had gedaan staat ook beschreven in deze wiki.


Toen ik begon met het werken aan de Schiphol API, was mijn eerste stap om de documentatie goed door te nemen en te begrijpen hoe de API functioneert. Dit hielp me om inzicht te krijgen in de benodigde endpoints, parameters en mogelijke beperkingen zoals authenticatievereisten. Het leek in eerste instantie vrij eenvoudig om vluchtgegevens op te halen, maar ik merkte al snel dat er meer bij kwam kijken, zoals het goed opzetten van een HTTPS-verzoek en het omgaan met bepaalde technische uitdagingen.

Mijn eerste poging om verbinding te maken met de API bestond uit een simpel HTTPS GET-verzoek met JavaScript. Hier liep ik echter tegen verschillende obstakels aan. Zo kreeg ik aanvankelijk foutmeldingen omdat ik headers en queryparameters niet goed had ingesteld. Ook had ik te maken met CORS-beperkingen tijdens lokaal testen, wat mijn verzoeken blokkeerde. Door deze problemen te analyseren en te experimenteren met het toevoegen van correcte headers en configuraties, lukte het uiteindelijk om een succesvolle verbinding te maken.

Toen ik eenmaal een respons van de API kreeg, werd ik geconfronteerd met nieuwe uitdagingen. De JSON-structuur van de respons was gedetailleerd en vereiste dat ik me goed verdiepte in hoe ik deze data kon verwerken. Daarnaast ontdekte ik dat de vluchtgegevens verdeeld waren over meerdere pagina’s, wat betekende dat ik een script moest schrijven om de paginatie af te handelen. Hierbij heb ik ook een rate-limit mechanisme toegevoegd om ervoor te zorgen dat ik niet te veel verzoeken in korte tijd verstuurde, wat tot blokkeringen had kunnen leiden.

Vervolgens heb ik gewerkt aan het dynamisch weergeven van de opgehaalde vluchtgegevens op een HTML-pagina. Hiervoor heb ik een script geschreven dat de data overzichtelijk toont in een container op de pagina. Het was belangrijk om de gegevens leesbaar en visueel aantrekkelijk te maken, dus ik besteedde extra aandacht aan styling en het ontwerpen van een intuïtieve layout. Dit proces liet me ook zien hoe belangrijk foutafhandeling is, zodat gebruikers duidelijke feedback krijgen als er iets misgaat.


## 