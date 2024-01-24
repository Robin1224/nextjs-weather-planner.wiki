# 🧰 Vercel initialisatie
De website is gecreëerd en gehost op Vercel. Dit is naar mijn mening de makkelijkste manier om React met NextJS toe te passen. Ik heb via Vercel een nieuw project aangemaakt met de NextJS template. Dit betekent dat ik naast NextJS & React ook een vooringestelde installatie van Tailwind en van Typescript op mijn website krijg.

## - Typescript
Persoonlijk vind ik Typescript een fijne manier van werken. Het helpt mij vooral om inzicht te krijgen in de vorm van mijn data en om ervoor te zorgen dat deze ook consistent blijft. Ik ben er onderhand redelijk aan gewend geraakt; ook al ging het eerst vrij stroef, is mijn productiviteit met Typescript nu vrijwel hetzelfde. 

## - Tailwind
Tailwind vind ik persoonlijk ook een erg fijne library om mee te werken. Het helpt mij om mijn designs veel sneller op mijn pagina te krijgen. Ook al zorgt het voor een nogal rommelige class list op mijn elementen, vind ik dit persoonlijk niet zo'n probleem. Omdat mijn pagina via React opgedeeld is in componenten, kan ik alles alsnog makkelijk vinden. Het feit dat ik deze elementen nu niet kan labelen voor middel van classes is daarom voor mij persoonlijk niet zo'n probleem.

# ♻️ Hooks
Op mijn website maak ik veel gebruik van APIs, om de data op te halen die de website toont. Wanneer ik deze data echter ophaal, moet ik het vervolgens ook muteren om zo te zorgen dat de data bruikbaar is voor mijn website. Omdat ik deze data dus iedere keer weer moet muteren wanneer ik een fetch request uitvoer naar de API, heb ik ervoor gekozen om al deze logica in hooks te zetten. Dit betekent dat ik deze code dan iedere keer kan hergebruiken wanneer ik de data nodig heb.

Ik heb in de eerste week drie hooks gemaakt.

## - Caching
NextJS heeft een erg uitgebreide caching functie, waar ik goed gebruik van wilde maken. Eigenlijk hoeft de pagina namelijk maar eens per dag opnieuw gerenderd te worden, en kan het vervolgens als statische HTML geserveerd worden. Hoe ik dit voor elkaar heb gekregen is door middel van een paar stappen:

1. Cache fetch requests
2. Invalidate cache dagelijks
3. Pagina geopend met invalid cache = nieuw fetch request

### + Cache fetch requests
Fetch requests worden door NextJS automatisch gecached. Hier hoef ik in principe weinig aan te veranderen, behalve dat ik bij iedere fetch request een tag toevoeg. Met deze tag kan ik dan vervolgens zelf ervoor zorgen dat de cache geïnvalideerd wordt wanneer dat nodig is. De tag voeg ik toe aan mijn fetch request met de volgende code:

```ts
fetch('URL', { next: { tags: ['TAG'] } })
```

Dit is mogelijk in Next, omdat de fetch functie die aangeroepen wordt niet de originele basis fetch functie is; wanneer een fetch functie aangeroepen wordt binnen Next, roept het eigenlijk een Next functie aan die de originele fetch API extend, en daar meer functies aan toevoegt. Dit is ook hoe Next er voor zorgt dat de requests automatisch gecached worden.

### + Invalidate cache dagelijks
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

### + Nieuw request

Wanneer een gebruiker vervolgens weer de pagina opent, merkt Next dat de cache invalid is, en voert het automatisch weer een nieuw fetch request uit naar de API endpoint. Deze wordt dan opnieuw gecacht, waarna het proces zich de volgende dag weer herhaalt.

## - useForecast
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

## - useTemperature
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

Bij het maken van de fetch request, gebruiken ik `, { cache: 'no-store'})`. Dit betekent dat ik de response ervan **niet** wil cachen. Dit omdat de API endpoint niet de daadwerkelijke temperatuur van vandaag geeft. Het geeft echter iedere keer dat het aangeroepen wordt een andere willekeurige temperatuur. Zo is het makkelijker te zien of de website wel of niet goed werkt. Dit betekent dus dat de response iedere keer dat we de endpoint aanroepen anders zal zijn, dus willen we het niet cachen.

Wanneer het fetch request gemaakt wordt, moet de response eerst gemuteerd worden voordat ik het kan gebruiken. Er gebeuren een aantal dingen:

1. Nieuw, leeg object aanmaken
2. Temperatuur omrekenen naar celsius & toevoegen aan object
3. `null` values omzetten voor berekingen
4. Juiste beschrijving zoeken
5. Beschrijving knippen tot twee delen & toevoegen aan object
7. Nieuwe object returnen

### + Null values omzetten
De response die ik van de API krijg, heeft een paar keys met value `null`. Dit betekent in dit geval dat het een oneindig getal is; zo is er een beschrijving met `minTemp: null` en `maxTemp: 0`. Dit houdt in dat deze beschrijving past bij _alle_ temperaturen onder 0.

Om ervoor te zorgen dat ik deze values alsnog kan gebruiken bij het vergelijken met mijn temperatuur vandaag, zet ik ze om naar values die altijd buiten de temperatuur zullen zitten die we van de API krijgen.

`minTemp: null` wordt dan bijvoorbeeld `minTemp: -100` en `maxTemp: null` wordt bijvoorbeeld `maxTemp: 100`.

### + Juiste beschrijving zoeken

De juiste beschrijving voor de gegeven temperatuur zoek ik door alle beschrijvingen in de response een voor een langs te gaan. Bij iedere beschrijving kijk ik of mijn temperatuur dan boven de minTemp is, en onder de maxTemp. Als dit het geval is, betekent het dat de temperatuur binnen de range van de beschrijving zit, en voeg ik die beschrijving toe aan mijn return object.

### + Beschrijving knippen

De beschrijvingen die ik van de API krijg hebben echter een plek middenin voor de temperatuur. Dit is aangegeven met de syntax `{{ CELCIUS }}`. De makkelijkste manier om ervoor te zorgen dat ik zelf de temperatuur op deze plek kon zetten, vond ik om de beschrijving op te splitsen in twee delen; het deel vòòr het variabele en het deel ná het variabele. 

Vervolgens voeg ik beiden van deze delen toe aan mijn return object.

## - useActivities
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

### + Null values omzetten

Sommige activiteiten hebben een `null` value in de `maxTemp` of de `minTemp` key. Als dit het geval is, willen we net als bij de useTemperature hook de values omzetten naar -100 en 100 zodat wij ze kunnen gebruiken voor onze vergelijkingen met de temperatuur.

### + Activiteiten sorteren

Om te checken of de activiteiten wel of niet mogelijk zijn, willen we iedere activiteit een voor een langsgaan, en vervolgens onze temperatuur te vergelijken met de `minTemp` en `maxTemp` van de activiteit. Als het binnen de range zit, voegen we de activiteit toe aan onze mogelijke activiteiten array. Is dit niet het geval, dan voegen we het toe aan onze niet mogelijke activiteiten array. 

Ook zijn er activiteiten die een `minTemp` value van `null` hebben, én een `maxTemp` value van `null`. Dit houdt in dat deze activiteit altijd mogelijk is. Daarom checken we altijd eerst of beiden van deze values `null` zijn, en als dit het geval is, zetten we de activiteit meteen in onze mogelijke activiteiten array.

# 🧱 Components
<img src="https://github.com/Robin1224/nextjs-the-startup/assets/81151231/e5a96030-22bd-4869-a91f-7d5622d65f4e" width="300px" align="right">

Ik heb in dit project een heel aantal components gemaakt. De meeste van deze componenten zijn vrij simpel, maar er zijn een paar die interessant zijn om te benoemen:

* CurrentTemp
> In de `CurrentTemp` component is te zien hoe ik mijn data uit de `useTemperature` hook gebruik, vooral hoe ik de twee delen van de beschrijving toepas om zo mijn temperatuur middenin de beschrijving te kunnen tonen.
* ActivitiesList
> In de `ActivitiesList` component is te zien hoe ik via de `.map` functie over mijn activiteiten itereer, en vervolgens voor iedere activiteit een `ActivityItem` component render, waar ik alleen de data van die activiteit aan meegeef.
* ActivityItem
> In de `ActivityItem` component is te zien hoe ik de data van `ActivityList` gebruik om een activiteit weer te geven.

<br clear="right"/>

## - CurrentTemp
<img src="https://github.com/Robin1224/nextjs-the-startup/assets/81151231/3457c77d-9dc0-418a-9fd4-e1ec6e689b5e" width="300px" align="right">

```tsx
interface Props {
  temperature: any;
}
const CurrentTemp = (props: Props) => {
  return (
    <section className="bg-rose pt-1 p-5 rounded-md">
      <span className="text-[5.625rem]">{props.temperature.temp}˚</span>
      <h2 className="text-lg leading-7">
        {props.temperature.title_1}
        {props.temperature.temp}
        {props.temperature.title_2}
      </h2>
      <p className="font-thin leading-7 mt-4">
        {props.temperature.description}
      </p>
    </section>
  );
};
export default CurrentTemp;
```

CurrentTemp toont de temperatuur op dit moment. Het neemt een object genaamd `temperature` als prop. Dit is het object wat we gekregen hebben van onze `useTemperature` hook, wat betekent dat er 4 keys op dit object zitten:

1. `temperature.temp` - De huidige temperatuur als getal
2. `temperature.title_1` - Het eerste deel van de beschrijving, vòòr de temperatuur
3. `temperature.title_2` - Het tweede deel van de beschrijving, ná de temperatuur
4. `temperature.description` - De uitgebreidere beschrijving, voor onder aan het component.

Binnen het component gebruik ik dan `props.temperature.temp` om de temperatuur te tonen in de grote teller boven in het component. Daarna gebruik ik `props.temperature.title_1`, `props.temperature.temp` en `props.temperature.title_2` op rij om ervoor te zorgen dat de temperatuur tussen de twee delen van de beschrijving komt te staan. Ten slotte gebruik ik dan `props.temperature.description` om de uitgebreide beschrijving te tonen onder aan het component.

<br clear="right"/>

## - ActivitiesList
<img src="https://github.com/Robin1224/nextjs-the-startup/assets/81151231/fa16bfef-f5c5-47a3-8cca-ed07ae8573d9" width="300px" align="right">

```tsx
import useActivities from "@/src/hooks/useActivities";
import ActivityItem from "./ActivityItem";

interface Props {
  possible: boolean;
  temperature: number;
}
const ActivitiesList = async (props: Props) => {
  const activities = await useActivities(props.temperature, props.possible);

  return (
    <>
      {activities.map((activity: any, index) => (
        <ActivityItem activity={activity} key={index} />
        
      ))}
    </>
  );
};
export default ActivitiesList;
```

`ActivitiesList` gebruikt de `useActivities` hook om een lijst met activiteiten op te vragen. Om ervoor te zorgen dat ditzelfde component gebruikt kan worden bij het weergeven van mogelijke èn niet mogelijke activiteiten accepteert het component twee props: `temperature` en `possible`. Temperature wordt uiteindelijk gehaald uit de data van de `useTemperature` hook, en `possible` wordt gewoon aangegeven in de parent component van ActivitiesList, en is dus hardcoded.

Deze props worden dus meegegeven wanneer de component de `useActivities` hook aanroept, zodat we alleen de activiteiten terugkrijgen die voor ons van belang zijn. 

Vervolgens gebruik ik de `.map` functie binnen Javascript om te itereren over de data die ik van `useActivities` teruggekregen heb. Voor iedere entry in deze array wil ik dan vervolgens een `ActivityItem` component renderen, waar ik de data voor de huidige iteratie aan meegeef. Daarnaast krijgt het ook een `key` attribuut. Dit kan niet worden gebruikt in de `ActivityItem` component, maar is juist een ingebouwd attribuut van React, wat React nodig heeft om de verschillende instanties van `ActivityItem` van elkaar te kunnen onderscheiden.

<br clear="right"/>

## - ActivityItem
<img src="https://github.com/Robin1224/nextjs-the-startup/assets/81151231/48443bf3-ed63-48cf-bb41-d062584fd5e0" width="300px" align="right">

```tsx
import Separator from "../utility/Separator";
import Image from "next/image";

interface Props {
  activity: any;
}
const ActivityItem = (props: Props) => {
  return (
    <div className="w-full flex flex-col relative">
      <Image
        src={props.activity.mainImageUrl}
        alt={`${props.activity.title} image`}
        className="mt-5 h-32"
        width={335}
        height={130}
        style={{objectFit: "cover",}}
      />
      <span className="mt-5 text-lg">{props.activity.title}</span>
      <span className="mt-3 leading-7 font-light">{props.activity.shortDescription}</span>
      <Separator className="mt-5 mb-1 bg-black-200 h-px" orientation="horizontal" />
    </div>
  );
};
export default ActivityItem;
```

`ActivityItem` toont 1 activiteit, en neemt daarvoor een object als prop, meegegeven door `ActivitiesList`. Op dit object zitten dan onder anderen de keys `mainImageUrl`, `title` en `shortDescription`.

Om deze data dan te tonen in ons component gebruik ik `props.activity.mainImageUrl`, `props.activity.title` en `props.activity.shortDescription`. Ik gebruik het NextJS `Image` component om de foto te renderen, omdat dit ingebouwde functionaliteit heeft voor het optimaliseren van de foto, en deze foto dan ook gecachet kan worden en lokaal geserveerd kan worden met de pagina.

# 📐 Breakpoints

Ik heb voor het maken van mijn layout een paar breakpoints (en container queries) gebruikt. Omdat ik in dit project tailwind gebruikt heb, zien mijn css en breakpoints er echter iets anders uit. Om aan te tonen dat ik breakpoints goed begrijp en dat ik deze ook buiten tailwind kan gebruiken, leek het mij goed om de code ook te schrijven zoals het zou zijn zònder tailwind.

## - Breakpoints aanmaken

Ik gebruik in mijn project twee breakpoints. Deze heb ik geconfigureerd in het `tailwind.config.ts` bestand. Dit doe ik met de volgende lijnen code:

```ts
theme: {
  screens: {
    'sm': '500px',
    // => @media (min-width: 500px) { ... }

    'md': '750px',
    // => @media (min-width: 750px) { ... }
```

Dit staat gelijk aan een CSS stylesheet, waarin onderaan de stylesheet de volgende regels staan:

```css
@media (min-width: 500px) {
  ...
}

@media (min-width: 750px) {
  ...
}
```

De reden dat ik hier `min-width` gebruik in plaats van `max-width`, is omdat ik bij dit project heb gewerkt met een mobile-first workflow. Dit betekent dat ik al mijn CSS eerst schrijf voor een mobiele layout, en dat ik er dan voor zorg dat de CSS regels aangepast worden als het scherm te groot wordt.

## - Mobiele CSS schrijven

Vervolgens schrijf ik mijn standaard CSS voor de mobiele layout. Dit doe ik in tailwind door middel van utility classes. Dit betekent dat ik mijn css regels composeer door bepaalde vooringestelde classes toe te voegen aan mijn components. Tailwind kijkt vervolgens welke van deze classes ik allemaal gebruik in mijn project, en zet alleen deze classes (met desbetreffende CSS regels) vervolgens in de stylesheet van mijn website. Dit concept heet [Atomic CSS](https://css-tricks.com/lets-define-exactly-atomic-css/). 

Als voorbeeld neem ik mijn TSX code voor de `CurrentTemp` component. Zonder mijn breakpoints ziet het er uit als volgt:

```tsx
<section className="bg-rose pt-1 p-5 rounded-md flex flex-col">
  <span className="text-[5.625rem]">{props.temperature.temp}˚</span>
  <div className="flex flex-col">
    <h2 className="text-lg leading-7">
      {props.temperature.title_1}
      {props.temperature.temp}
      {props.temperature.title_2}
    </h2>
    <p className="font-thin leading-7 mt-4">
      {props.temperature.description}
    </p>
  </div>
</section>
```

Als ik dit in vanilla CSS zou willen schrijven, zou dat er als volgt uit zien:

```tsx
<section className="currentTemp">
  <span>{props.temperature.temp}˚</span>
  <div>
    <h2>
      {props.temperature.title_1}
      {props.temperature.temp}
      {props.temperature.title_2}
    </h2>
    <p>
      {props.temperature.description}
    </p>
  </div>
</section>
```

En een apart CSS stylesheet met de volgende regels:

```css
section.currentTemp {
  background-color: var(--color-rose);
  padding: 1.25rem;
  padding-top: 0.25rem;
  border-radius: 0.375rem;
  display: flex;
  flex-direction: column;
}

section.currentTemp > span {
  font-size: 5.625rem
}

section.currentTemp > div > h2 {
  display: flex;
  flex-direction: column;
}

section.currentTemp > div > p {
  font-weight: 100;
  line-height: 1.75rem;
  margin-top: 1rem;
}
```

Uiteindelijk doen de tailwind en vanilla versie van de CSS precies hetzelfde, maar zijn ze alleen anders geschreven. Dit heeft natuurlijk het nadeel dat de code lastiger te lezen kan zijn, maar heeft het voordeel dat itereren en experimenteren met mijn code erg snel en simpel is. Alles staat op 1 plek, en ik hoef niet heen en weer te switchen tussen mijn components en stylesheets om mijn CSS aan te passen. Ook kan ik snel en gemakkelijk nieuwe elements aanspreken met CSS regels, zonder mij druk te maken over selectors.

## - Breakpoints toepassen

Dan is het nu tijd om mijn eerder gemaakte breakpoints toe te passen op mijn elementen. Mijn components veranderen relatief weinig op basis van de breakpoints, en veranderen vooral op basis van container queries. Dit betekent dat mijn breakpoint CSS regels nogal verspreid staan over mijn verschillende components. In mijn `CurrentTemp` component is er bijvoorbeeld 3 breakpoint regels. Deze stel ik met tailwind in door de prefix van de breakpoint te gebruiken voor mijn css class. De breakpoints die ik in mijn project gebruik heten `sm` (small) en `md` (medium). In `CurrentTemp` ziet dat er zo uit:

```tsx
<section className="bg-rose pt-1 p-5 rounded-md flex flex-col md:w-full md:max-w-[37rem] md:mx-auto">
...
```

Als ik dit weer in vanilla CSS zou willen schrijven, zou ik eerst dezelfde CSS code als bij de vorige stap nemen, en er dan het volgende aan toevoegen:

```css
@media (min-width: 750px) {
  section.currentTemp {
    width: 100%;
    max-width: 37rem;
    margin-left: auto;
    margin=right: auto;
  }
}
```

## - Meerdere elementen met hetzelfde breakpoint

Wanneer ik dan nog een element heb dat ook ditzelfde breakpoint gebruikt, voeg ik deze regels hier simpelweg aan toe. Op mijn body element heb ik bijvoorbeeld de volgende regels:

```tsx
<body className="w-screen md:grid md:grid-cols-2 md:auto-rows-min">{children}</body>
```

In vanilla CSS zou mijn stylesheet met de body èn de `CurrentTemp` elementen er dus als volgt uit zien:

```css
body {
  width: 100vw;
}

section.currentTemp {
  background-color: var(--color-rose);
  padding: 1.25rem;
  padding-top: 0.25rem;
  border-radius: 0.375rem;
  display: flex;
  flex-direction: column;
}

section.currentTemp > span {
  font-size: 5.625rem
}

section.currentTemp > div > h2 {
  display: flex;
  flex-direction: column;
}

section.currentTemp > div > p {
  font-weight: 100;
  line-height: 1.75rem;
  margin-top: 1rem;
}

@media (min-width: 750px) {
  body {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    grid-auto-rows: min-content;
  }

  section.currentTemp {
    width: 100%;
    max-width: 37rem;
    margin-left: auto;
    margin=right: auto;
  }
}
```