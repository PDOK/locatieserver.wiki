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

# 2.	Gebruik van zoektermen bij Solr-services
Het gebruik van zoektermen bij de Solr-services verdient een eigen hoofdstuk. Dit is vanwege de complexiteit en de regels die hierop toegepast worden. Bij de suggest- en vrije geocoder-services wordt de q-parameter gebruikt om zoektermen op te geven. Bij de lookup-service wordt de id-parameter gebruikt (alleen voor de unieke ID).

## 2.1.	Matchen van straat- en plaatsnamen
Om de kans op succesvolle matches bij met name adressen en straatnamen te verhogen, wordt toegestaan dat waarden niet exact overeen komen. De volgende regels worden losgelaten op velden waarin straatnamen en woonplaatsen zitten. Deze zijn ook van toepassing op het vrije-tekstveld (tekst) bij de vrije geocoder-service.
* De zoektermen zijn niet hoofdlettergevoelig. In de index en bij het bevragen worden alle zoektermen naar kleine letters omgezet, zodat de vergelijking niet hoofdlettergevoelig is.
* Accenten zijn optioneel. Karakters met accenten worden zowel bij het indexeren als bij het bevragen omgezet naar hun equivalenten zonder accenten. Voorbeeld: de Rhônedreef in Utrecht kan worden gevonden wanneer er wordt gezocht op “rhonedreef”.
* Voor titels en een aantal andere afkortingen kunnen synoniemen worden opgegeven.  Dus de Burgemeester Fockema Andreaelaan kan worden gevonden worden wanneer er wordt gezocht op “burg fockema andreaelaan”. Hetzelfde geldt voor “1e" versus “eerste”.
* Ook kunnen straatnamen worden ingekort. Dit is met name handig om adressen te zoeken vanuit een ander systeem, waar afgekorte straatnamen zijn gebruikt (de zogeheten PTT-afkortingen). Bijv. “straat” kan worden ingekort tot “str”, “weg” tot “wg”, “singel” tot “sngl”, etc.
* Alle leestekens in straat- en plaatsnamen worden genegeerd. Zo is het bij titels of voorletters niet nodig om een punt op te geven. Dit geldt ook voor de apostrof en het koppelteken in “’s-Gravenhage”. De officiële BAG-schrijfwijze is hier niet eenduidig in.

Let op dat deze regels niet in het algemeen gelden. Het omzetten naar kleine letters wordt bij meerdere velden toegepast, maar niet overal.

Bij het matchen zijn er enkele beperkingen. Bij gebruik van de q-parameter hoeven niet alle delen van een straat- of plaatsnaam te worden opgegeven. Dit is handig wanneer bijv. niet alle titels en voorletters bekend zijn (bijv. Plompstraat i.p.v. Wethouder D.M. Plompstraat), maar niet handig indien dit tot meerdere resultaten leidt. De zoekterm “Bolstraat” levert ook Ferdinand Bolstraat op, maar de Bolstraat heeft een hogere score.

Een andere beperking is dat voorletters en –namen niet uitwisselbaar zijn, dus de “Maarten Trompstraat” kan niet worden gevonden wanneer er op de “M. Trompstraat” wordt gezocht. Dit zou een heel lange synoniemenlijst opleveren. Het risico op valse matches zou daardoor heel groot worden, wat niet wenselijk is.

Bij de vrije geocoder mogen delen van straatnamen worden weggelaten. Als er wordt gezocht op “weth plompstraat”, zal ook de Wethouder D.M. Plompstraat gevonden worden. Bij de unieke adressen-service is dit niet mogelijk, zoals hierboven vermeld is.

Postcodes kunnen zowel met als zonder spatie worden opgegeven tussen de cijfers en letters. Ook mogen de letters met kleine letters worden opgegeven.

Enkele woonplaatsen zijn in de synoniemenlijst opgenomen. Dit zijn “Den Bosch” voor ’s-Hertogenbosch 
en “Den Haag” voor ’s-Gravenhage.

Voor provincies geldt dat zowel de namen als de afkortingen (Gr, Fr, etc.) opgegeven kunnen worden.

Naast de inhoudelijke zoekvelden, zijn er ook zoekvelden die metadata bevatten. Dit betreft het objecttype / entiteit (veld: type) en de bron (veld: bron).

Geldige waarden voor type zijn:
* adres;
* postcode;
* woonplaats;
* gemeente;
* weg.

Geldige waarden voor bron zijn:
* BAG: Basisregistratie Adressen en Gebouwen.

## 2.2.	Gebruik van de Solr q-parameter
Met Solr wordt in principe de q-parameter gebruikt om de zoekvraag te stellen. Het is mogelijk om complexe queries samen te stellen. De meest relevante mogelijkheden zijn:
* Gebruik logische operatoren. D.m.v. het toevoegen van “and” of “or” kunnen zoektermen worden gecombineerd. Met “and” moeten alle zoektermen worden gebruikt voor een match en met “or” is het voldoende dat één zoekterm een match oplevert. De default logische operator is “or”. Het mixen van logische operatoren (bijv: (a and b) or c) wordt afgeraden. Dit lijkt niet helemaal lekker te werken in Solr.
  * De not-operator kan worden toegepast door een minteken voor de zoekterm te zetten. Het is verstandig om dan de zoekterm binnen quotes te zetten, indien er geen veldnaam aan vooraf gaat, zodat de zoekterm als één term wordt beschouwd.
* Gebruik dubbele quotes voor zoektermen die uit meerdere woorden bestaan. D.m.v. het toevoegen van dubbele quotes, bijv. `“De Bilt”` wordt afgedwongen dat er pas een match is als de woorden “de” en “bilt” achtereenvolgens voorkomen. Als de quotes worden weggelaten, wordt dit in principe door Solr geïnterpreteerd als `de or bilt`.
* Gebruik veldnamen (context gevoelig zoeken). D.m.v. het toevoegen van veldnamen voor de daadwerkelijke zoektermen kan het default zoekveld worden aangepast. Bijv. bij `q=Utrecht` wordt gezocht in het default zoekveld (tekst bij de vrije geocoder), maar bij `q=woonplaatsnaam:Utrecht` wordt gezocht in het veld woonplaatsnaam.
  * Als bij een veldnaam een asterisk wordt opgegeven, bijv. `huisletter:*`, dan worden alle waarden geaccepteerd, mits de waarde niet null is (dus gevuld).
  * In combinatie met het minteken (not-operator) kan worden afgedwongen dat een veld een null-waarde bevat (dus leeg is), bijv. `-huisletter:*`.

# 3.	Suggest-service
Deze service is bedoeld voor het vinden van suggesties voor verschillende geo-referentieobjecten o.b.v. een opgegeven zoekterm. Deze service is specifiek bedoeld om te implementeren in combinatie met de lookup service in een zoekveld voor geo-referentieobjecten in een applicatie. In het zoekveld zullen dan steeds op basis van het al ingetypte deel van de zoekterm enkele suggesties worden gegeven voor mogelijk gezochte objecten (wegen, adressen, plaatsen, gebieden e.d.). De lijst wordt verkort of meer exact naarmate een groter deel van het gezochte object wordt ingetypt. Vervolgens kan het gezochte object worden gekozen, waarna met behulp van de lookup service de details van het object worden opgehaald. 

## 3.1.	Request URL
De URL van het request voor de suggest-service wordt als volgt opgebouwd:  
`http://<server>/geosearch/suggest?q=<zoektermen>`

Let op dat voor parameterwaarden de normale URL-encodingregels in acht genomen moeten worden, dus een spatie dient onder water vervangen te worden door het plus-teken.

De volgende parameters zijn in de suggest-service gefixeerd. Deze kunnen niet worden gewijzigd.
* fl (fieldlist): waarde = “id,weergavenaam,type”. Alleen deze velden worden teruggegeven.
* df (default field): waarde = “suggest”. Er wordt alleen in het suggest-veld in de index gezocht.

## 3.2.	URL-parameters
Verplicht:  
`q=<zoektermen>`  
Hiermee worden de zoektermen opgegeven. De Solr-syntax voor zoektermen kan hier worden toegepast, bijv. combineren met “and”, en het gebruik van dubbele quotes voor opeenvolgende zoektermen. Zoektermen mogen incompleet zijn. Ook wordt er gebruik gemaakt van synoniemen. Strikt genomen is de q-parameter niet verplicht, maar dan worden alle records in de achterliggende index teruggegeven.

Voorbeelden:
`q=Utrecht`: geeft resultaten terug met de zoekterm Utrecht, bijv. adressen in de stad Utrecht, woonplaatsen en gemeenten in de provincie Utrecht.

`q="De Bilt"`: geeft resultaten terug met de zoekterm De Bilt, bijv. de woonplaats en gemeente De Bilt, of adressen in deze woonplaats. Let op dat bij het daadwerkelijk verzenden van het request onder water de URL-encodingregels toegepast worden, dus een spatie wordt verzonden als een plusteken.

`q="Sint Jacob" Utre`: geeft o.a. adressen terug waarvan er delen achtereenvolgens beginnen met “Sint” en “Jacob”, of met “St” (synoniem) en “Jacob”, en waar ook een deel met “Utre” begint. Een voorbeeld is het adres St.-Jacobsstraat 200 (officiële schrijfwijze) in Utrecht.

## 3.3.	Success response
Wanneer er één of meerdere hits gevonden worden, wordt het volgende bericht teruggestuurd met HTTP status code 200. Standaard is de output in JSON-formaat.
```javascript
{
  "response":{"numFound":<aantal>,"start":0,"docs":[
  {
        "id":"<id>",
        "weergavenaam":"<weergavenaam>",
        "type":"<objecttype>"},
      ...]
  },
  "highlighting":{
    "<id>":{
      "suggest":["<spellingssuggestie>"]},
    ...},
  "spellcheck":{
"suggestions":[]}}
```

Het docs-attribuut bevat de zoekresultaten. Per zoekresultaat worden de attributen id, weergavenaam en type weergegeven. Het highlighting-attribuut bevat een lijst met de volledige zoektermen, waarbij de matches aangegeven zijn d.m.v. HTML b-tags (bold). Het spellcheck-attribuut is leeg wanneer er resultaten gevonden zijn.

## 3.4.	Error response
Wanneer de opgegeven zoekterm geen resultaten oplevert, wordt het volgende JSON-bericht teruggestuurd met HTTP status code 200. Hierbij zijn suggesties opgegeven in het spellcheck attribuut.
```javascript
{
  "response":{"numFound":0,"start":0,"docs":[]
},
  "highlighting":{},
  "spellcheck":{
    "suggestions":[
      "<zoekterm>",{
        "numFound":<aantal>,
        "startOffset":0,
        "endOffset":<aantal>,
        "suggestion":["<suggestie 1>",
          "<suggestie 2>",
      ...]},
      "collation",[
        "collationQuery","<suggestie 1>",
        "hits",<aantal>,
        "misspellingsAndCorrections",[
          "<zoekterm>","<suggestie>"]],
      ...]}}
```

## 3.5.	Voorbeelden
Zoekterm: `http://<server>/geosearch/suggest?q="Sint Jac" Utre`   
Resultaat:
```javascript
{
  "response":{"numFound":107,"start":0,"docs":[
      {
        "id":"bag-0344010000126651-0344200000161072",
        "type":"adres",
        "weergavenaam":"St.-Jacobsstraat 1, 3511BR Utrecht"},
      ...]
  },
  "highlighting":{
    "bag-0344010000126651-0344200000161072":{
      "suggest":["<b>St</b>.-<b>Jacobsstraat</b> 1, 3511BR <b>Utrecht</b>"]},
...},
"spellcheck":{
    "suggestions":[]}}
```

Er zijn 107 zoekresultaten gevonden. Dit zijn allemaal adressen in de Sint Jacobsstraat in Utrecht. Bij de highlighting is te zien voor welke zoektermen er een match is. In de browser wordt dit als volgt weergegeven: **St**.-**Jacobsstraat** 1, 3511 BR **Utrecht** (zonder extra formattering).

Zoekterm: `http://<server>/geosearch/suggest?q=Utreg`  
Resultaat:
```javascript
{
  "response":{"numFound":0,"start":0,"docs":[]
  },
  "highlighting":{},
  "spellcheck":{
    "suggestions":[
      "utreg",{
        "numFound":5,
        "startOffset":0,
        "endOffset":5,
        "suggestion":["utrec",
          "streg",
          "uterg",
          "utre",
          "treg"]},
      "collation",[
        "collationQuery","utrec",
        "hits",154801,
        "misspellingsAndCorrections",[
          "utreg","utrec"]],
      "collation",[
        "collationQuery","streg",
        "hits",31,
        "misspellingsAndCorrections",[
          "utreg","streg"]],
      "collation",[
        "collationQuery","uterg",
        "hits",26,
        "misspellingsAndCorrections",[
          "utreg","uterg"]]]}}
```

Er zijn nu geen zoekresultaten gevonden. Wanneer de zoekterm “Utreg” wordt gebruikt, is te zien dat de zoekterm “utrec” veruit de meeste resultaten op zal leveren.

# 4.	Lookup-service
Deze service is bedoeld voor het opvragen van informatie over één geo-referentieobject dat eerder was gevonden met behulp van de suggest-service. Deze service is specifiek bedoeld om te implementeren in combinatie met de suggest-service in een zoekveld voor geo-referentieobjecten in een applicatie. In het zoekveld zullen dan steeds op basis van het al ingetypte deel van de zoekterm enkele suggesties worden gegeven voor mogelijk gezochte objecten (wegen, adressen, plaatsen, gebieden e.d.). De lijst wordt verkort of meer exact naarmate een groter deel van het gezochte object wordt ingetypt. Vervolgens kan het gezochte object worden gekozen, waarna met behulp van de lookup-service de details van het object worden opgehaald. 

# 4.1.	Request URL
De URL van het request voor de lookup-service wordt als volgt opgebouwd:  
`http://<server>/geosearch/lookup?id=<object-id>`

Bij de lookup-service moet de id-parameter worden gebruikt om het ID op te geven van het object waar naar gezocht dient te worden. De waarde van het ID kan worden bepaald door gebruik te maken van de suggest-service, of deze kan uit een extern systeem komen waar dit ID eerder in is opgeslagen.

Let op: het ID dat gebruikt wordt, is het ID dat in Solr opgeslagen is. Dit is niet gelijk aan het BAG-ID of het ID uit een andere dataset. De reden is dat bij het indexeren de ID’s uniek gemaakt zijn. Hierbij is gebruik gemaakt van prefixen.

De volgende parameters zijn in de lookup-service gefixeerd. Deze kunnen niet worden gewijzigd.
* fl (fieldlist): bevat een groot aantal attributen van de gegevens die in de index zijn opgeslagen. Alleen deze velden worden teruggegeven. Dit betreft: id,identificatie,weergavenaam,bron,type,subtype,openbareruimte_id,openbareruimtetype,straatnaam,straatnaam_verkort,adresseerbaarobject_id,nummeraanduiding_id,huisnummer,huisletter,huisnummertoevoeging,huis_nlt,postcode,woonplaatscode,woonplaatsnaam,gemeentecode,gemeentenaam,provinciecode,provincienaam,provincieafkorting,geometrie_ll,geometrie_rd,centroide_ll,centroide_rd,boundingbox_ll,boundingbox_rd.

# 4.2.	URL-parameters
Verplicht:  
`id=<object-id>`  
Hiermee wordt het object-ID opgegeven.

Voorbeelden:  
`id=adr-0344010000006589-0344200000128086`: geeft het bijbehorende object terug. Dit is een adres-object (type = adres) uit de BAG van het adres Europalaan 93 te Utrecht.

`id= weg-0344300000000177`: geeft het bijbehorende object terug. Dit is een weg-object (type = weg) uit het NWB van de Europalaan te Utrecht.

# 4.3.	Success response
Wanneer er een document met het opgegeven ID gevonden wordt, wordt het volgende bericht teruggestuurd met HTTP status code 200. Standaard is de output in JSON-formaat.
```javascript
{
  "response":{"numFound":1,"start":0,"maxScore":16.353699,"docs":[
      {
        "straatnaam":"Europalaan",
        "huis_nlt":"93",
        "geometrie_ll":"POINT (5.10711003821071 52.0641428894647)",
        "adresseerbaarobject_id":"0344010000006589",
        "postcode":"3526KP",
        "provincienaam":"Utrecht",
        "straatnaam_verkort":"Europalaan",
        "provinciecode":"PV26",
        "huisnummer":93,
        "nummeraanduiding_id":"0344200000128086",
        "openbareruimtetype":"Weg",
        "gemeentenaam":"Utrecht",
        "id":"adr-0344010000006589-0344200000128086",
        "type":"adres",
        "bron":"BAG",
        "geometrie_rd":"POINT (135782.745 452910.011)",
        "woonplaatscode":"3295",
        "identificatie":"0344010000006589-0344200000128086",
        "woonplaatsnaam":"Utrecht",
        "openbareruimte_id":"0344300000000177",
        "provincieafkorting":"UT",
        "weergavenaam":"Europalaan 93, 3526KP Utrecht",
        "gemeentecode":"0344",
        "score":16.353699}]
  }}
```

Het docs-attribuut bevat de zoekresultaten. De teruggegeven velden zijn de standaard velden zoals hierboven genoemd. De velden met null-waarden worden weggelaten door Solr.

Let op: de volgorde van de velden is random. Bij het opnieuw indexeren van de data kan de volgorde wijzigen. 

# 4.4.	Error response
Wanneer het opgegeven ID geen resultaten oplevert, wordt het volgende JSON-bericht teruggestuurd met HTTP status code 200.
```javascript
{
  "response":{"numFound":0,"start":0,"maxScore":0.0,"docs":[]
  }}
```

Wanneer het ID wordt weggelaten, wordt het volgende JSON-bericht teruggestuurd met HTTP status code 400.
```javascript
{
  "error":{
    "msg":"org.apache.solr.search.SyntaxError: Mandatory 'id' parameter is missing",
    "code":400}}
```

# 4.5.	Voorbeelden
Zoekterm: `http://<server>/geosearch/lookup?id=adr-0344010000006589-0344200000128086`  
Resultaat:
```javascript
{
  "response":{"numFound":1,"start":0,"maxScore":16.353699,"docs":[
      {
        "straatnaam":"Europalaan",
        "huis_nlt":"93",
        "geometrie_ll":"POINT (5.10711003821071 52.0641428894647)",
        "adresseerbaarobject_id":"0344010000006589",
        "postcode":"3526KP",
        "provincienaam":"Utrecht",
        "straatnaam_verkort":"Europalaan",
        "provinciecode":"PV26",
        "huisnummer":93,
        "nummeraanduiding_id":"0344200000128086",
        "openbareruimtetype":"Weg",
        "gemeentenaam":"Utrecht",
        "id":"adr-0344010000006589-0344200000128086",
        "type":"adres",
        "bron":"BAG",
        "geometrie_rd":"POINT (135782.745 452910.011)",
        "woonplaatscode":"3295",
        "identificatie":"0344010000006589-0344200000128086",
        "woonplaatsnaam":"Utrecht",
        "openbareruimte_id":"0344300000000177",
        "provincieafkorting":"UT",
        "weergavenaam":"Europalaan 93, 3526KP Utrecht",
        "gemeentecode":"0344",
        "score":16.353699}]
  }}
```

Dit is het voorbeeld dat bij de success response getoond wordt.

# 5.	Vrije geocoder-service
Deze service is bedoeld voor het vinden van zo goed mogelijke matches voor alle typen geo-referentieobjecten die in de voorziening beschikbaar zijn (t.z.t. adressen, wegen, woonplaatsen, gemeenten, points of interest, enz.) op basis van een opgegeven zoekterm, eventueel in combinatie met een XY-coördinaat van een locatie. 

## 5.1.	Request URL
De URL van het request voor de vrije geocoder-service wordt als volgt opgebouwd:  
`http://<server>/geosearch/free?q=<zoektermen>`

Let op dat voor parameterwaarden de normale URL-encodingregels in acht genomen moeten worden, dus een spatie dient onder water vervangen te worden door het plus-teken, enz.

## 5.2.	URL-parameters
Verplicht:  
`q=<zoektermen>`  
Hiermee worden de zoektermen opgegeven. De Solr-syntax voor zoektermen kan hier worden toegepast, bijv. combineren met “and”, en het gebruik van dubbele quotes voor opeenvolgende zoektermen. Zoektermen mogen incompleet zijn. Ook wordt er gebruik gemaakt van synoniemen. Strikt genomen is de q-parameter niet verplicht, maar dan worden alle records in de achterliggende index teruggegeven.

Voorbeelden:
`q=Utrecht`: geeft resultaten terug met de zoekterm Utrecht, bijv. adressen in de stad Utrecht, woonplaatsen en gemeenten in de provincie Utrecht.

`q="De Bilt"`: geeft resultaten terug met de zoekterm De Bilt, bijv. de woonplaats en gemeente De Bilt, of adressen in deze woonplaats.

`q="Bolstraat" and Utrecht`: geeft objecten (straten en adressen) terug die zowel de string “Bolstraat” als “Utrecht” bevatten. Dit zijn de straten Bolstraat en Ferdinand Bolstraat in Utrecht en alle bijbehorende adressen.

Optioneel:  
`fl=<velden>`  
Hiermee worden de velden opgegeven die teruggegeven dienen te worden. De default-waarde is “id,identificatie,weergavenaam,bron,type,subtype,openbareruimte_id,openbareruimtetype,straatnaam,straatnaam_verkort,adresseerbaarobject_id,nummeraanduiding_id,huisnummer,huisletter,huisnummertoevoeging,huis_nlt,postcode,woonplaatscode,woonplaatsnaam,gemeentecode,gemeentenaam,provinciecode,provincienaam,provincieafkorting,geometrie_ll,geometrie_rd,centroide_ll,centroide_rd,boundingbox_ll,boundingbox_rd,score”.

Let op dat alleen de velden worden teruggegeven die ook daadwerkelijk een waarde bevatten. Null-waarden worden niet teruggegeven.

Optioneel:  
`df=<zoekveld>`  
Hiermee wordt het default zoekveld opgegeven. Dit is het veld waar standaard in gezocht wordt, wanneer de veldnaam niet wordt meegegeven. De default-waarde is “tekst".

## 5.3.	Success response
Wanneer er één of meerdere hits gevonden worden, wordt een vergelijkbaar bericht zoals hieronder teruggestuurd met HTTP status code 200. Standaard is de output in JSON-formaat.
```javascript
{
  "response":{"numFound":167,"start":0,"maxScore":1.690414,"docs":[
      {
        "straatnaam":"Bolstraat",
        "huis_nlt":"1",
        "geometrie_ll":"POINT (5.13302547016468 52.0888338139047)",
        "adresseerbaarobject_id":"0344010000158578",
        "postcode":"3581WS",
        "provincienaam":"Utrecht",
        "straatnaam_verkort":"Bolstraat",
        "provinciecode":"PV26",
        "huisnummer":1,
        "nummeraanduiding_id":"0344200000159102",
        "openbareruimtetype":"Weg",
        "gemeentenaam":"Utrecht",
        "id":"adr-0344010000158578-0344200000159102",
        "type":"adres",
        "bron":"BAG",
        "geometrie_rd":"POINT (137569.474 455650.561)",
        "woonplaatscode":"3295",
        "identificatie":"0344010000158578-0344200000159102",
        "woonplaatsnaam":"Utrecht",
        "openbareruimte_id":"0344300000002883",
        "provincieafkorting":"UT",
        "weergavenaam":"Bolstraat 1, 3581WS Utrecht",
        "gemeentecode":"0344",
        "score":1.690414},
      ...]
  }}
```

Het docs-attribuut bevat de zoekresultaten. De teruggegeven velden zijn de standaard velden zoals hierboven genoemd. De velden met null-waarden worden weggelaten door Solr.

Let op: de volgorde van de velden is random. Bij het opnieuw indexeren van de data kan de volgorde wijzigen.

## 5.4.	Error response
Wanneer de opgegeven zoekterm geen resultaten oplevert, wordt het volgende JSON-bericht teruggestuurd met HTTP status code 200.
```javascript
{
  "response":{"numFound":0,"start":0,"maxScore":0.0,"docs":[]
  }}
```
 
## 5.5.	Voorbeelden
Zoekterm: `http://<server>/geosearch/free?q=Bolstraat and Utrecht and type:adres`  
Resultaat:
```javascript
{
  "response":{"numFound":167,"start":0,"maxScore":1.690414,"docs":[
      {
        "straatnaam":"Bolstraat",
        "huis_nlt":"1",
        "geometrie_ll":"POINT (5.13302547016468 52.0888338139047)",
        "adresseerbaarobject_id":"0344010000158578",
        "postcode":"3581WS",
        "provincienaam":"Utrecht",
        "straatnaam_verkort":"Bolstraat",
        "provinciecode":"PV26",
        "huisnummer":1,
        "nummeraanduiding_id":"0344200000159102",
        "openbareruimtetype":"Weg",
        "gemeentenaam":"Utrecht",
        "id":"adr-0344010000158578-0344200000159102",
        "type":"adres",
        "bron":"BAG",
        "geometrie_rd":"POINT (137569.474 455650.561)",
        "woonplaatscode":"3295",
        "identificatie":"0344010000158578-0344200000159102",
        "woonplaatsnaam":"Utrecht",
        "openbareruimte_id":"0344300000002883",
        "provincieafkorting":"UT",
        "weergavenaam":"Bolstraat 1, 3581WS Utrecht",
        "gemeentecode":"0344",
        "score":1.690414},
      ...]
  }}
```

Er zijn 167 zoekresultaten gevonden. Dit zijn allemaal adressen (vanwege het type-veld) in de Bolstraat of de Ferdinand Bolstraat in Utrecht. De wegen worden hier niet teruggegeven, omdat er is gezocht op type=adres.

Zoekterm: `http://<server>/geosearch/free?q=Bolstraat Utrecht`  
Resultaat:
```javascript
{
  "response":{"numFound":176253,"start":0,"maxScore":1.8616892,"docs":[
      {
        "geometrie_ll":"POLYGON ((4.97036739964106 52.1226602773804, ...))",
        "provincienaam":"Utrecht",
        "provinciecode":"PV26",
        "identificatie":"0344",
        "gemeentenaam":"Utrecht",
        "geometrie_rd":"POLYGON ((126443.204 459465.548, ...))",
        "id":"gem-0344",
        "provincieafkorting":"UT",
        "weergavenaam":"Gemeente Utrecht",
        "gemeentecode":"0344",
        "type":"gemeente",
        "bron":"BAG",
        "score":1.8616892},
      ...]
  }}
```

Nu is het duidelijk wat er gebeurt als tussen de zoektermen geen “and” wordt opgegeven. Dan wordt de default logical operator “or” toegepast. Alle objecten die Bolstraat of Utrecht bevatten worden teruggegeven. Combinaties hebben uiteraard wel een hogere score, dus de straat Bolstraat in Utrecht zal de weg met de hoogste score zijn in het zoekresultaat, na de gemeente en woonplaatsen. Maar ook andere adressen in Utrecht, of de woonplaats Utrecht, of zelfs de adressen aan de Ferdinand Bolstraat in Amsterdam worden teruggegeven, omdat ze met de zoektermen matchen.
