## Analyseren

Tijdens het analyseren van de opdracht ben ik erachter gekomen dat we deze sprint gaan leren hoe we iets kunnen toevoegen aan de api met een formulier, waarna we de toegevoegde info weer kunnen weergeven op onze web pagina. Wij gaan dat voor onze Vini Mini opdracht doen met notities plaatsen en weergeven. Hiervoor kunnen we een formulier gebruiken met method="post" om het te kunnen posten.

### Wat is progressive enhancement?

Ik vroeg aan de chatgpt of die het kon beschrijven:

"Progressive enhancement is een ontwikkelingsmethode voor het bouwen van websites en applicaties waarbij de basisfuncties van de site of app eerst worden gebouwd en vervolgens stapsgewijs worden verbeterd met geavanceerde functies en ontwerpopties.

Het idee is dat de website of app eerst zo wordt gebouwd dat het functioneert op alle apparaten en browsers, inclusief oudere apparaten en browsers met beperkte functionaliteit. Vervolgens worden meer geavanceerde functies toegevoegd voor gebruikers met meer moderne apparaten en browsers.

Het doel van progressive enhancement is om een betere gebruikerservaring te bieden aan alle gebruikers, ongeacht welk apparaat of browser ze gebruiken, terwijl tegelijkertijd de site of app kan profiteren van de meer geavanceerde functies van moderne apparaten en browsers."


### Leervragen
Tijdens deze opdracht wil ik ook heel graag gaan werken aan mijn leervragen, misschien dat ze nog niet allemaal lukken, maar zou dat wel fijn vinden:

* De komende tijd zou ik meer willen leren over node.js en het data ophalen, bijvoorbeeld hoe ik meerdere API url's kan laden in 1 pagina.

* Verder zou ik meer willen oefenen met JavaScript en er meer over leren, zoals beter begrijpen hoe een for loop werkt.

* Ik ben nu ook nieuwsgierig geworden naar map(), filter() en reduce().

* Hoe kan ik alle ejs pagina's dynamisch laten maken?

* dotenv toepassen

## Ontwerpen

Ik heb een aantal schetsen gemaakt en een wireflow:

<img src="https://user-images.githubusercontent.com/101579892/226973223-57908535-b0ca-404c-b61a-c8b5936d0613.jpg" width="300">
<img src="https://user-images.githubusercontent.com/101579892/226973563-824da996-459a-456c-9664-f56d67274ca6.jpg" width="300">
<img src="https://user-images.githubusercontent.com/101579892/226973703-3cdb0734-8522-4924-aa56-a0762209d14e.jpg" width="300">
<img src="https://user-images.githubusercontent.com/101579892/226973772-c0ee9b15-b7be-4077-a057-896109efab74.jpg" width="300">

Ik heb ook 3 lagen uitegeschetst voor de progressive enhancement:

Core functionality:

<img src="https://user-images.githubusercontent.com/101579892/228292729-b99b74f9-958b-4722-9b9a-dff1172de9aa.jpg" width="300">

Usable laag:

<img src="https://user-images.githubusercontent.com/101579892/228292965-813998df-3b92-4887-b976-98f30fc2329e.jpg" width="300">

Pleasurable laag:

<img src="https://user-images.githubusercontent.com/101579892/228293178-229ad3be-4f6c-4a0d-8e31-9b2ab1c1de88.jpg" width="300">


Ik heb ook een idee uitgewerkt in Figma:


<img src="https://user-images.githubusercontent.com/101579892/226966894-e89079b2-3d75-4773-ab37-0cba41446530.png" width="300">


## Bouwen

### NPM install error
![image](https://user-images.githubusercontent.com/101579892/226663049-dc249342-6d90-400a-875e-b0033d3b7b6d.png)

Ik kreeg een error nadat ik in de terminal npm install had ingevoerd, dit komt omdat ik nog geen package.json bestand in de root heb gezet. Hierdoor weet npm niet welke afhankelijkheden er geïnstalleerd moeten worden. Ik heb een package.json aangemaakt door 'npm init' in te voeren en de stappen te doorlopen. Hierna kon ik 'npm install express ejs dotenv' doen. Ik heb de node_modules en .env in de .gitignore gezet. 

### Nodemon

Tijdens de les vertelde de docent over nodemon. Nodemon start automatisch opnieuw de server op als er wijzigingen zijn aangebracht in het JS bestand. Ik heb het gedownload en gebruik het nu. Ik aan de chatgpt hoe ik het kon downloaden, en dat kan als volgt:

typ dit in de terminal: `npm install --save-dev nodemon`.
Dit download nodemon.

Daarna is het belangrijk om het toe te voegen in de 'package.json':
`"scripts": {
  "dev": "nodemon index.js"
}
`
Daarna om nodemon te gaan gebruiken moet je dit typen in de terminal: `npm run dev`.

### fetchJson

Ik heb een tijdje problemen gehad met het ophalen van data uit de API. Dit kwam omdat ik eerst niet doorhad dat fetchJson uit het voorbeeld een functie was. Ik dacht dat dit gewoon JS taal was, hierdoor kreeg ik de error dat ik eerst fetchJson moest definieren. Dit heb ik daarna gedaan. Bekijk mijn volgende code:

```JS
// Maak een route voor de index
server.get('/', (request, response) => {
  const baseUrl = "https://api.vinimini.fdnd.nl/api/v1/"
  const pepijnId = "notities?id=clemozv3c3eod0bunahh71sx7"
  const url = `${baseUrl}${pepijnId}`

  fetchJson(url).then((data) => {
    response.render('index', data)
  })
  })

// definieer de fetchJson functie
  async function fetchJson(url) {
    return await fetch(url)
      .then((response) => response.json())
      .catch((error) => error)
  }
```

### POST

Het maken van 'post' vond ik heel erg moeilijk, ik heb hier heel lang mee zitten werken om het goed te laten functioneren. Het was belangrijk om eerst goed de API te bestuderen om daar uit op te maken welke gegevens er gevraagd worden.
![image](https://user-images.githubusercontent.com/101579892/229313022-8e02c2b0-722a-4aa2-bb8d-ce70bc3364d8.png)

Dit betekend dat we deze gegevens mee moeten sturen met post. Als er een van deze gegevens mist krijg je een error. 
De volgende code heb ik in mijn index.js staan met post:

```JS
server.post('/', function (req, res, next) {
  const baseurl = "https://api.vinimini.fdnd.nl/api/v1/"
  const url = `${baseurl}`
  req.body.afgerond = false
  req.body.persoonId = 'clemozv3c3eod0bunahh71sx7'
  req.body.datum = req.body.datum + ':00Z';
  req.body.herinnering = [req.body.herinnering + ':00Z']
  console.log(req.body)
  postJson(url + '/notities', req.body).then((data) => {
    console.log(JSON.stringify(data))
    let newNotitie = { ... req.body }

    if (data.success) {
      res.redirect('/new') 
      // TODO: squad meegeven, message meegeven
      // TODO: Toast meegeven aan de homepagina
    } else {
      const errormessage = `${data.message}: Mogelijk komt dit door de slug die al bestaat.`
      const newdata = { error: errormessage, values: newData }
      
      res.render('index', newdata)
    }
  })
})
```

Deze code heb ik gekopieerd van de docent en van een klasgenoot die post al werkend had staan. In deze code kan je zien dat 
`req.body.afgerond = false
 req.body.persoonId = 'clemozv3c3eod0bunahh71sx7'
 req.body.datum = req.body.datum + ':00Z';
 req.body.herinnering = [req.body.herinnering + ':00Z']` automatisch wordt meegestuurd.
De `body` hier is de inhoud van het formulier.

Wat ik niet goed had gedaan is dat ik in het formulier vergeten was namen te geven aan de verschillende formulier onderdelen. Hieronder een formulier voorbeeld met `name`:

```EJS
        <label for="titel">titel<span>(verplicht)</span></label>
        <input name="titel" id="titel" type="text" required>
```

Onderaan de pagina in mijn JS bestand heb ik het de functie postJson gedefinieerd:

```JS
  export async function postJson(url, body) {
    return await fetch(url, {
      method: 'post',
      body: JSON.stringify(body),
      headers: { 'Content-Type': 'application/json' },
    })
      .then((response) => response.json())
      .catch((error) => error)
  }
```

Stringify houdt in dat de data naar een `string` word omgezet.
Fetch is een ingebouwde JavaScript functie. Met fetch kan je gegevens van een server ophalen en verzenden. Met fetch kan je http verzoeken doen.

Ik heb de chatgpt om hulp gevraagd om de code beter te begrijpen. En dit is wat ik ervan leer:

'Fetch werkt asynchroon, wat betekent dat de functie een Promise-object retourneert. Je kunt de then() methode gebruiken om de respons te verwerken en de catch() methode gebruiken om eventuele fouten af te handelen. Een Promise-object is een JavaScript-object dat wordt gebruikt om asynchrone operaties te beheren en om te gaan met hun resultaten. Een asynchrone operatie is een taak die niet onmiddellijk wordt uitgevoerd en waarvan de uitvoeringstijd onbekend is, zoals het ophalen van gegevens van een server.

Een Promise-object vertegenwoordigt de voltooiing of het falen van een asynchrone taak en heeft drie toestanden:

* Pending (in afwachting): de initiële toestand, wanneer de taak nog niet is voltooid.
* Fulfilled (voltooid): de toestand waarin de taak is voltooid en het resultaat beschikbaar is.
* Rejected (geweigerd): de toestand waarin de taak is mislukt en er een fout is opgetreden.'




### JavaScript disabled

We hebben op school een les gehad over dat er ook mensen zijn die hun JavaScript uitgeschakeld hebben. Helaas kwam deze les voor mij iets te laat omdat ik al allemaal JavaScript in mijn website had verwerkt. Maar ondanks dat heb ik toch nog een mooie website weten te maken voor als de JavaScript niet zou werken. Ik heb dan namelijk ipv de notitie carrousel gewoon alle notities onder elkaar staan en dan helemaal onderaan het formulier waar je notities kan invullen en opsturen. Omdat het nogal veel scrollen is heb ik ook nog 2 buttons toegevoegd waardoor je in een keer naar beneden kan gaan naar het invulformulier, of in een keer naar boven weer kan gaan. Dit heb ik gedaan met de volgende code:

```EJS
<a class="naar-beneden" href="#form">notitie toevoegen</a>
```
In deze code heb ik de link een `href="#form"` gegeven. Dit betekend dat je naar het element met het id="form" toegaat. En als je dan aan de html de volgende CSS code geeft gaat dat heel smooth:

```HTML
html{
    scroll-behavior: smooth;
}
```

Dit is een plaatje van mijn website als de JS disabled is:

<img src="https://user-images.githubusercontent.com/101579892/229312771-ee3da61b-0f94-47c8-b09c-9126c6bf22e9.png" width="300">

Omdat het mij goed gelukt was heb ik andere teamleden ook geholpen om de JavaScript op disabled te zetten:
![IMG_20230331_110928 3229](https://user-images.githubusercontent.com/101579892/230351072-12204f58-12f2-4c73-ac96-5f6b89649d7f.jpg)



## Integreren

Omdat ik al mijn 3 gratis online publicaties van cyclic had gebruikt moest ik er eentje wissen. Dus nu staat deze opdracht ook online met een livelink.

[dull-pear-swallow-coat.cyclic.app](https://dull-pear-swallow-coat.cyclic.app/)

## Testen

Ik heb mijn website getest op allemaal oude apparaten. Bekijk [TEST devices](https://github.com/r20222/the-web-is-for-everyone-interactive-functionality/wiki/TEST-devices)

### Lighthouse test

Bekijk hieronder de lighthouse test die ik heb gedaan voor accessibility:

![image](https://user-images.githubusercontent.com/101579892/229359292-751e8dbd-95d1-4def-b7dc-82020445ae76.png)
