## Wat is een Template Engine?
Een template engine is een manier op templates te maken. Met een template engine kun je dus ook makkelijk en snel goede templates schrijven. Vaak gebruiken we een template engine in combinatie met NODE omdat je zo makkelijk je front-end kan genereren op basis van je back-end code.

## Onderzoek
Voor de mijn feature heb ik verschillende template engines onderzocht, maar heb ik vooral gekeken naar EJS en PUG. Wat mij voornamelijk opviel was dat de voorbeelden in de les vooral met EJS werden gedaan en ook veel mensen daardoor EJS kiezen. Dit is ook waarom ik EJS heb gekozen als mijn templating enige. Dit is mijn eerste ervaring met Back-End en vind dit blok dan ook behoorlijk lastig, omdat naar mijn idee veel afhangt van de Back-End. Daarom leek EJS mij een goede templating Engine, omdat dit veel op HTML lijkt en wanneer ik er niet uit kom bij mensen kan aankloppen voor hulp.

## EJS
Toen ik bij Pug aan het kijken was zag ik dat de manier van code schrijven heel anders was dan dat ik gewend was bij codes. Omdat ik Back-end best lastig vind heb ik dan ook gekozen voor EJS puur om deze reden. EJS gebruikt dezelfde manier van code als dat we gewend zijn. Om iets uit de database te halen is ook super makkelijk.

Een voorbeeld van EJS code:
```ejs
<section>
  <h1><%= dbCollection.title %></h1>
  <img src="<%= dbCollection.img">
</section>
```

EJS maakt dus gebruik van <% %> om templates te maken!