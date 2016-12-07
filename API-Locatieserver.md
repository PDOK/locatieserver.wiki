# Inleiding
Dit document beschrijft de API van Locatieserver. Alle ondersteunde endpoints die via deze service beschikbaar komen, worden hier beschreven. Het doel van dit document is om afnemers inzicht te verschaffen hoe ze de services van Locatieserver kunnen aanspreken.

# 1.	Generieke parameters Solr-services
Een aantal parameters van de services die gebruik maken van Solr zijn generiek. Dit betreft alle services, m.u.v. de reverse geocoding-service.

## 1.1.	URL-parameters
Optioneel:  
`rows=<aantal>`  
Hiermee wordt opgegeven wat het maximale aantal rijen (ofwel resultaten) is dat teruggegeven moet worden op deze bevraging. De default-waarde is 10.

Optioneel:  
`start=<index>`  
Hiermee wordt opgegeven wat de index is van het eerste resultaat dat teruggegeven wordt. Dit is zero-based. In combinatie met de rows-parameter kunnen deze services gepagineerd worden bevraagd. De default-waarde is 0.

Optioneel:  
`wt=<formaat>`  
Hiermee wordt opgegeven wat het outputformaat is van de bevraging. Geldige waarden zijn “json” en “xml”. De default-waarde is json.

Optioneel:  
`indent=<waarde>`  
Hiermee kan worden opgegeven of de teruggegeven JSON ingesprongen (geïndenteerd) moet worden. Geldige waarden zijn “true” en “false”. De default-waarde is false.

Optioneel:  
`lat=<latitude>`  
`lon=<longitude>`  
Hiermee kan een coördinaat (in lat/lon, ofwel WGS84) worden opgegeven. Met behulp van deze parameters worden de gevonden zoekresultaten gesorteerd op afstand van het meegegeven punt. Wanneer de locatie van de gebruiker bekend is, kan op deze manier effectiever worden gezocht.

Het meegeven van een coördinaat is met name nuttig voor de suggest- en vrije geocoder-services. Hier worden meestal meerdere resultaten teruggegeven. Als decimaal scheidingsteken moet een punt worden opgegeven i.p.v. een komma.

Voorbeeld: `lat=52.09&lon=5.12`  
De resultaten worden gesorteerd op afstand van een bepaald punt in het centrum van Utrecht.
