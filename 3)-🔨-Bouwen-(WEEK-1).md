# 🧰 Vercel initialisatie
De website is gecreëerd en gehost op Vercel. Dit is naar mijn mening de makkelijkste manier om React met NextJS toe te passen. Ik heb via Vercel een nieuw project aangemaakt met de NextJS template. Dit betekent dat ik naast NextJS & React ook een vooringestelde installatie van Tailwind en van Typescript op mijn website krijg.

## ⚒ Typescript
Persoonlijk vind ik Typescript een fijne manier van werken. Het helpt mij vooral om inzicht te krijgen in de vorm van mijn data en om ervoor te zorgen dat deze ook consistent blijft. Ik ben er onderhand redelijk aan gewend geraakt; ook al ging het eerst vrij stroef, is mijn productiviteit met Typescript nu vrijwel hetzelfde. 

## 🛠 Tailwind
Tailwind vind ik persoonlijk ook een erg fijne library om mee te werken. Het helpt mij om mijn designs veel sneller op mijn pagina te krijgen. Ook al zorgt het voor een nogal rommelige class list op mijn elementen, vind ik dit persoonlijk niet zo'n probleem. Omdat mijn pagina via React opgedeeld is in componenten, kan ik alles alsnog makkelijk vinden. Het feit dat ik deze elementen nu niet kan labelen voor middel van classes is daarom voor mij persoonlijk niet zo'n probleem.

# ♻️ Hooks
Op mijn website maak ik veel gebruik van APIs, om de data op te halen die de website toont. Wanneer ik deze data echter ophaal, moet ik het vervolgens ook muteren om zo te zorgen dat de data bruikbaar is voor mijn website. Omdat ik deze data dus iedere keer weer moet muteren wanneer ik een fetch request uitvoer naar de API, heb ik ervoor gekozen om al deze logica in hooks te zetten. Dit betekent dat ik deze code dan iedere keer kan hergebruiken wanneer ik de data nodig heb.

Ik heb in de eerste week drie hooks gemaakt.

## 💾 Caching
NextJS heeft een erg uitgebreide caching functie, waar ik goed gebruik van wilde maken. Eigenlijk hoeft de pagina namelijk maar eens per dag opnieuw gerenderd te worden, en kan het vervolgens als statische HTML geserveerd worden. Hoe ik dit voor elkaar heb gekregen is door middel van een paar stappen:

1. Cache fetch requests
2. Invalidate cache dagelijks
3. Pagina geopend met invalid cache = nieuw fetch request

### Cache fetch requests
Fetch requests worden door NextJS automatisch gecached. Hier hoef ik in principe weinig aan te veranderen, behalve dat ik bij iedere fetch request een tag toevoeg. Met deze tag kan ik dan vervolgens zelf ervoor zorgen dat de cache geïnvalideerd wordt wanneer dat nodig is. De tag voeg ik toe aan mijn fetch request met de volgende code:

```ts
fetch('URL', { next: { tags: ['TAG'] } })
```

Dit is mogelijk in Next, omdat de fetch functie die aangeroepen wordt niet de originele basis fetch functie is; wanneer een fetch functie aangeroepen wordt binnen Next, roept het eigenlijk een Next functie aan die de originele fetch API extend, en daar meer functies aan toevoegt. Dit is ook hoe Next er voor zorgt dat de requests automatisch gecached worden.

### Invalidate cache dagelijks
Nu hebben we de data gecached, maar willen we ervoor zorgen dat het iedere dag opnieuw gefetcht wordt. De beste manier die ik kon vinden om dit voor elkaar te krijgen, was door middel van een cron job. 

Een cron job is een API request wat telkens opnieuw uitgevoerd wordt, op basis van een schedule wat je aan de cron job meegeeft. Vercel heeft hier ingebouwde functionaliteit voor, en kan door middel van een cron schedule fetch requests uitvoeren naar je eigen website, die vervolgens dus weer een bepaalde functionaliteit uitvoeren.

Dit betekent echter dat ik op mijn website ook een API endpoint heb moeten bouwen. Dit heb ik gedaan met een Route Handler van NextJS, die er als volgt uitziet:

```ts
import { revalidateTag } from "next/cache";
import { type NextRequest } from "next/server";

export const runtime = "edge";

export async function GET(request: NextRequest) {
  const authHeader = request.headers.get('authorization');

  if (authHeader !== `Bearer ${process.env.CRON_SECRET}`) {
    console.log("Unauthorized request to revalidateData");
    return new Response('Unauthorized', {
      status: 401,
    });
  }
  console.log("Successful request to revalidateData");
  revalidateTag("weatherData");
  return Response.json({ success: true });
}
```

Ik heb ervoor gekozen om deze functie als edge-functie uit te voeren, omdat de edge runtime lichter is dan de serverless runtime, en daarom ook goedkoper is op schaal.

De endpoint voor deze API is `/api/revalidateData`. Om ervoor te zorgen dat alleen de cron job deze functie kan uitvoeren en niet een ander persoon, heb ik gebruik gemaakt van de autorisatiefunctie van Vercel's cron jobs. Ik heb in mijn .env variabelen een nieuw variabele aangemaakt genaamd CRON_SECRET. Wanneer Vercel dan een cron job uitvoert, neemt het dit variabele mee in de request header. Vervolgens kan ik in de Route Handler checken of de autorisatie token van de request overeenkomt met het environment variabele in mijn .env bestand. 

Als de autorisatie klopt, roep ik de Next functie `revalidateTag` aan om alle fetch requests met de tag `"weatherData"` te invalideren. Deze tag heb ik aan al mijn fetch requests gekoppeld.

Vervolgens geef ik als response een success, zodat de cron job weet dat de functie geslaagd is.

Ten slotte heb ik een `vercel.json` bestand aangemaakt, en hier mijn cron job in toegevoegd. Dit ziet er als volgt uit:

```json
{
  "crons": [{
    "path": "/api/revalidateData",
    "schedule": "0 0 * * *"
  }]
}
```

### Nieuw request

Wanneer een gebruiker vervolgens weer de pagina opent, merkt Next dat de cache invalid is, en voert het automatisch weer een nieuw fetch request uit naar de API endpoint. Deze wordt dan opnieuw gecacht, waarna het proces zich de volgende dag weer herhaalt.

## ⛅️ useForecast
Mijn eerste hook `useForecast` is voor de API endpoint `/get-forecast`. 

Dit API endpoint geeft het weerbericht voor de komende 7 dagen. De code voor deze hooks is als volgt:

```ts
interface Params {
  days: number;
}
const useForecast = async (params: Params) => {
  const res = await fetch('https://dtnl-frontend-case.vercel.app/api/get-forecast', { next: { tags: ['weatherData'] } }).then((response) => response.json())

  res.forecast.forEach((entry: any) => {
    if (entry.metric === 'FAHRENHEIT') {
      entry.minTemp = Math.round((entry.minTemp - 32) * 5/9);
      entry.maxTemp = Math.round((entry.maxTemp - 32) * 5/9);
      entry.metric = 'CELCIUS';
    };

    if (entry.windDirection.length > 1) {
      entry.windDirection = entry.windDirection.slice(0, 1) + "/" + entry.windDirection.slice(1);
    }
    
  });

  const sanitizedRes = res.forecast.slice(0, params.days);

  return sanitizedRes;
};

export default useForecast
```

Wanneer het fetch request binnenkomt, moet de data gemuteerd worden voordat we het kunnen gebruiken. Er gebeuren uiteindelijk 3 dingen:

1. Iedere entry in de response wordt langsgegaan, en **alle entries met de temperatuur in fahrenheit worden omgerekend naar celsius**.
2. Iedere entry met **een windrichting van twee letters (bijv. SW) krijgt een `/` tussen de letters**, zodat het overeenkomt met het design (bijv. S/W)
3. **Het aantal entries wordt ingekort**, zodat alleen de eerste aantal entries returned worden. Dit is omdat we voor het design alleen de eerste 5 dagen nodig hebben.

Vervolgens wordt het resultaat hiervan dan returned, zodat we dit kunnen gebruiken als data op de website.

## 🌡 useTemperature
Mijn tweede hook `useTemperature` is voor de API endpoint `/get-weather`.

Dit API endpoint geeft de temperatuur voor vandaag, en een lijst van beschrijvingen die getoond kunnen worden bij een bepaalde temperatuur. De code is als volgt:

```ts
const useTemperature = async () => {
  const res = await fetch('https://dtnl-frontend-case.vercel.app/api/get-weather', { cache: 'no-store'}).then((response) => response.json())
  const sanitizedRes = {temp: 0, title_1: '', title_2: '', description: ''};
  const keyword = '{{ CELCIUS }}';

  if (res.temperature.metric === 'FAHRENHEIT') {
    res.temperature.temp = Math.round((res.temperature.temp - 32) * 5/9);
    res.temperature.metric = 'CELCIUS';
    sanitizedRes.temp = res.temperature.temp;
  } else {
    sanitizedRes.temp = res.temperature.temp;
  };

  res.weatherInfo.forEach((entry: any) => {
    if (entry.minTemp === null) {
      entry.minTemp = -100;
    }
    if (entry.maxTemp === null) {
      entry.maxTemp = 100;
    }
    if (res.temperature.temp >= entry.minTemp && res.temperature.temp <= entry.maxTemp) {
      const wordIndex = entry.title.indexOf(keyword);
      sanitizedRes.title_1 = entry.title.substring(0, wordIndex);
      sanitizedRes.title_2 = entry.title.substring(wordIndex + keyword.length);
      sanitizedRes.description = entry.description;
      console.log(sanitizedRes);
    }
  });

  return sanitizedRes;
};

export default useTemperature
```

Wanneer dit request gemaakt wordt, moet de response eerst gemuteerd worden voordat ik het kan gebruiken. Er gebeuren een aantal dingen:

1. Nieuw, leeg object aanmaken
2. Temperatuur omrekenen naar celsius & toevoegen aan object
3. `null` values omzetten voor berekingen
4. Juiste beschrijving zoeken
5. Beschrijving knippen tot twee delen & toevoegen aan object
7. Nieuwe object returnen

### Null values omzetten
De response die ik van de API krijg, heeft een paar keys met value `null`. Dit betekent in dit geval dat het een oneindig getal is; zo is er een beschrijving met `minTemp: null` en `maxTemp: 0`. Dit houdt in dat deze beschrijving past bij _alle_ temperaturen onder 0.

Om ervoor te zorgen dat ik deze values alsnog kan gebruiken bij het vergelijken met mijn temperatuur vandaag, zet ik ze om naar values die altijd buiten de temperatuur zullen zitten die we van de API krijgen.

`minTemp: null` wordt dan bijvoorbeeld `minTemp: -100` en `maxTemp: null` wordt bijvoorbeeld `maxTemp: 100`.

### Juiste beschrijving zoeken

De juiste beschrijving voor de gegeven temperatuur zoek ik door alle beschrijvingen in de response een voor een langs te gaan. Bij iedere beschrijving kijk ik of mijn temperatuur dan boven de minTemp is, en onder de maxTemp. Als dit het geval is, betekent het dat de temperatuur binnen de range van de beschrijving zit, en voeg ik die beschrijving toe aan mijn return object.

### Beschrijving knippen

De beschrijvingen die ik van de API krijg hebben echter een plek middenin voor de temperatuur. Dit is aangegeven met de syntax `{{ CELCIUS }}`. De makkelijkste manier om ervoor te zorgen dat ik zelf de temperatuur op deze plek kon zetten, vond ik om de beschrijving op te splitsen in twee delen; het deel vòòr het variabele en het deel ná het variabele. 

Vervolgens voeg ik beiden van deze delen toe aan mijn return object.

## 🏃 useActivities
Mijn derde hook `useActivities` is voor het API endpoint `/get-things-to-do`.

Dit API endpoint geeft een lijst van activiteiten. De code is als volgt:

```ts
const useActivities = async (temperature: number, possible: boolean) => {
  const res = await fetch('https://dtnl-frontend-case.vercel.app/api/get-things-to-do', { next: { tags: ['weatherData'] } }).then((response) => response.json())

  let possibleActivities: Array<object> = [];
  let notPossibleActivities: Array<object> = [];

  res.activities.forEach((activity: any) => {
    if (activity.minTemp === null && activity.maxTemp != null) {
      activity.minTemp = -100;
    }
    if (activity.maxTemp === null && activity.minTemp === null) {
      activity.maxTemp = -100;
    }
    if (activity.minTemp === null && activity.maxTemp === null) {
      possibleActivities.push(activity);
    } else if (temperature >= activity.minTemp && temperature <= activity.maxTemp) {
      possibleActivities.push(activity);
    } else {
      notPossibleActivities.push(activity);
    }
  });

  if (possible) {
    return possibleActivities;
  } else {
    return notPossibleActivities;
  }
};

export default useActivities
```

Alle activiteiten hebben een bepaalde temperatuur range waarbij ze mogelijk zijn, en we willen eigenlijk dat deze functie alleen de mogelijke, of de niet mogelijke activiteiten terugstuurt in de return statement. Om dit voor elkaar te krijgen, heeft de functie twee argumenten nodig: de temperatuur, en een boolean die aangeeft of we de mogelijke of de niet mogelijke activiteiten terug moeten sturen.

Wanneer we de response krijgen van de API moet de data gemuteerd worden voordat we het kunnen gebruiken. De code doorloopt een paar stappen:

1. Nieuwe lege arrays aanmaken
2. `null` values omzetten
3. Activiteiten sorteren
4. Juiste array returnen

### Null values omzetten

Sommige activiteiten hebben een `null` value in de `maxTemp` of de `minTemp` key. Als dit het geval is, willen we [net als bij de useTemperature hook](https://github.com/Robin1224/nextjs-the-startup/wiki/3)-%F0%9F%94%A8-Bouwen-(WEEK-1)#null-values-omzetten) de values omzetten naar -100 en 100 zodat wij ze kunnen gebruiken voor onze vergelijkingen met de temperatuur.

### Activiteiten sorteren

Om te checken of de activiteiten wel of niet mogelijk zijn, willen we iedere activiteit een voor een langsgaan, en vervolgens onze temperatuur te vergelijken met de `minTemp` en `maxTemp` van de activiteit. Als het binnen de range zit, voegen we de activiteit toe aan onze mogelijke activiteiten array. Is dit niet het geval, dan voegen we het toe aan onze niet mogelijke activiteiten array. 

Ook zijn er activiteiten die een `minTemp` value van `null` hebben, én een `maxTemp` value van `null`. Dit houdt in dat deze activiteit altijd mogelijk is. Daarom checken we altijd eerst of beiden van deze values `null` zijn, en als dit het geval is, zetten we de activiteit meteen in onze mogelijke activiteiten array.

# 🧱 Components
<img src="https://github.com/Robin1224/nextjs-the-startup/assets/81151231/e5a96030-22bd-4869-a91f-7d5622d65f4e" width="300px" align="right">

Ik heb in dit project een heel aantal components gemaakt, en ik heb ook in deze eerste week al een heel aantal van deze components afgekregen. De meeste van deze componenten zijn vrij simpel, maar er zijn een paar die interessant zijn om te benoemen:

* CurrentTemp
> In de CurrentTemp component is te zien hoe ik mijn data uit [de useTemperature hook](https://github.com/Robin1224/nextjs-the-startup/wiki/3)-%F0%9F%94%A8-Bouwen-(WEEK-1)#-usetemperature) gebruik, vooral hoe ik de twee delen van de beschrijving toepas om zo mijn temperatuur middenin de beschrijving te kunnen tonen.
* ActivitiesList
* ActivityItem

