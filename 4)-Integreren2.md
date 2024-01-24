Voor het live zetten van dit project heb ik gebruik gemaakt van Vercel. Dit is een hosting service dat goed samenwerkt met NextJS, waar mijn project in geschreven is.

# Initialisatie

De eerste stap om mijn project live te kunnen zetten is om mijn project aan te maken binnen Vercel. Dit is vrij simpel met het Vercel dashboard, en ik heb simpelweg een nieuw project aangemaakt met een aangeboden Vercel template. In dit template krijg je Tailwind, Next en Typescript vooringesteld geïnstalleerd in je project.

# Github integratie

Dit Vercel project is dan uiteindelijk gekoppeld aan een Github repository. Wanneer ik iets push naar de `main` branch van deze repository, voert Vercel automatisch het build proces opnieuw uit. Dit betekent dat alle veranderingen die ik push naar mijn repository automatisch live worden gezet.