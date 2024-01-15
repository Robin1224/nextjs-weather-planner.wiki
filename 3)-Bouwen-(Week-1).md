# Week 1

## Vercel initialisatie
De website is gecreëerd en gehost op Vercel. Dit is naar mijn mening de makkelijkste manier om React met NextJS toe te passen. Ik heb via Vercel een nieuw project aangemaakt met de NextJS template. Dit betekent dat ik naast NextJS & React ook een vooringestelde installatie van Tailwind en van Typescript op mijn website krijg.

### Typescript
Persoonlijk vind ik Typescript een fijne manier van werken. Het helpt mij vooral om inzicht te krijgen in de vorm van mijn data en om ervoor te zorgen dat deze ook consistent blijft. Ik ben er onderhand redelijk aan gewend geraakt; ook al ging het eerst vrij stroef, is mijn productiviteit met Typescript nu vrijwel hetzelfde. 

### Tailwind
Tailwind vind ik persoonlijk ook een erg fijne library om mee te werken. Het helpt mij om mijn designs veel sneller op mijn pagina te krijgen. Ook al zorgt het voor een nogal rommelige class list op mijn elementen, vind ik dit persoonlijk niet zo'n probleem. Omdat mijn pagina via React opgedeeld is in componenten, kan ik alles alsnog makkelijk vinden. Het feit dat ik deze elementen nu niet kan labelen voor middel van classes is daarom voor mij persoonlijk niet zo'n probleem.

## Hooks
Op mijn website maak ik veel gebruik van APIs, om de data op te halen die de website toont. Wanneer ik deze data echter ophaal, moet ik het vervolgens ook muteren om zo te zorgen dat de data bruikbaar is voor mijn website. Omdat ik deze data dus iedere keer weer moet muteren wanneer ik een fetch request uitvoer naar de API, heb ik ervoor gekozen om al deze logica in hooks te zetten. Dit betekent dat ik deze code dan iedere keer kan hergebruiken wanneer ik de data nodig heb.

Ik heb in de eerste week drie hooks gemaakt.

### Caching
NextJS heeft een erg uitgebreide caching functie, waar ik goed gebruik van wilde maken. Eigenlijk hoeft de pagina namelijk maar eens per dag opnieuw gerenderd te worden, en kan het vervolgens als statische HTML geserveerd worden. Hoe ik dit voor elkaar heb gekregen is door middel van een paar stappen:

1. **Cache fetch requests**
2. **Invalidate cache dagelijks**
3. **Pagina geopend met invalid cache = nieuw fetch request**


Fetch requests worden door NextJS automatisch gecached. Hier hoef ik in principe weinig aan te veranderen, behalve dat ik bij iedere fetch request een tag toevoeg. Met deze tag kan ik dan vervolgens zelf ervoor zorgen dat de cache geïnvalideerd wordt wanneer dat nodig is. De tag voeg ik toe aan mijn fetch request met de volgende code:

```ts
fetch('URL', { next: { tags: ['TAG'] } })
```

Dit is mogelijk in Next, omdat de fetch functie die aangeroepen wordt niet de originele basis fetch functie is; wanneer een fetch functie aangeroepen wordt binnen Next, roept het eigenlijk een Next functie aan die de originele fetch API extend, en daar meer functies aan toevoegt. Dit is ook hoe Next er voor zorgt dat de requests automatisch gecached worden.

_Invalidate cache dagelijks_

### useForecast
Mijn eerste hook `useForecast`, is voor de API endpoint `/get-forecast`. 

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

1. 