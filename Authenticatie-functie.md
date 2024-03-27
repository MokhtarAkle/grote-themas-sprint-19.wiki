# Analyseren

## Auth.js & OAuth
Nadat ik de website voor de eerste keer had geanalyseerd, realiseerde ik me dat er maar 1 overduidelijke feature miste in het huidige design, een login systeem om de upload form te beschermen. Ik had hier geen eerdere ervaring mee dus ik moest eerst uitvinden wat mijn opties waren voor een login systeem met mijn huidige tech stack. Ook moest ik uitvinden wat het beste zou werken voor mijn use case, een simpele login om de form te beschermen. 

Ik begon mijn zoektocht uiteraard door te googlen en kwam al snel tegen Auth.js aan. Blijkbaar was Auth.js eerst NextAuth.js voordat deze van Next.js only afwende richting een meer globale implementatie. Wel merkte ik meteen dat ze nog in het midden van deze verandering zaten en de documentatie rondom SvelteKit daar door erg matig was. Ik vond hier wel een tutorial voor die perfect leek aan te sluiten op mijn use case dus ik begon deze te implementeren.

**Gebruikte tutorial: https://medium.com/@uriser/authentication-in-sveltekit-with-auth-js-7ff505d584c4**

### Auth.js documentatie SvelteKit
_Auth.js is veel geupdate in de weken sinds ik begon aan dit systeem, voor een accuraat beeld heb ik een screenshot van de wayback machine_
![image](https://github.com/MokhtarAkle/grote-themas-sprint-19/assets/45001009/522f13b1-0fc3-4a61-acb3-fa90ad69e0e7)

_Huidige documentatie_
![image](https://github.com/MokhtarAkle/grote-themas-sprint-19/assets/45001009/7e445071-e269-45fc-82b3-e8598df8025e)

Ik probeerde eerst Google als provider te gebruiken om de login flow makkelijk te maken maar helaas had ik een probleem met een stap in het proces en kon ik mijn localhost niet meegeven aan Google als een geldige origin zoals in de tutorial. Uiteindelijk heb ik dit kunnen oplossen maar ik liep toen meteen tegen een probleem aan met mijn handle functie. Helaas kon ik de error moeilijk troubleshooten vanwege de weinige resources rondom de Sveltekit implementatie.

## Lucia en Prisma

Omdat ik een beginner ben met authenticatie, realiseerde ik me dat ik meer documentatie/informatie nodig zou hebben om een succesvol systeem te maken. Na wat verder te zoeken kwam ik een video van Huntabyte tegen. Een Svelte youtuber met een video over authenticatie met Lucia en Prisma. 

**Video link: https://www.youtube.com/watch?v=UMpKaZy0Rpc**  
**Prisma documentatie: https://www.prisma.io/docs**  
**Lucia documentatie: https://lucia-auth.com/**  

De youtube video leek goed in elkaar gestoken en er is ook genoeg documentatie beschikbaar voor Lucia en Prisma waardoor ik er voor koos om hier mee verder te gaan. Ik kwam erachter dat Lucia een recente update had gehad waarmee de functionaliteit in scope verminderd en verbeterd was. Prisma, een ORM waarmee je makkelijk een schema kan maken voor je database in normale typescript ipv SQL. Prisma had ook uitgebreide documentatie met duidelijke uitleg en extensieve support. Wel zijn Lucia en Prisma op Typescript gebaseerd wat betekende dat ik voor de eerste keer Typescript moest implementeren als ik deze methode wilde gebruiken.

Na een groot deel te implementeren, bleef ik tegen errors aan lopen die nergens te vinden waren in de video waarna ik me realiseerde dat de video gebruik maakte van oudere versies. Na de eerder beschreven Lucia update was een core functionaliteit in de vorm van keys verwijderd waardoor het hele concept van de video niet meer bruikbaar was voor de nieuwere versie van Lucia. Omdat ik nog steeds niet bekwaam genoeg was om dit zelf op te lossen met behulp van de beschikbare documentatie, koos ik ervoor om verder te zoeken naar een up-to-date tutorial.

## Lucia en Drizzle

Na wat meer rond te zoeken kwam ik een video tegen die recentelijk geupload was door een klein kanaal met een implementatie die gebruik maakte van Lucia en Drizzle. Drizzle is een andere Typescript gebaseerde ORM die ondersteund wordt door Lucia. De video maakt verder gebruik van een lokale sqlite database via Drizzle om data op te slaan. Ook gebruikte de video de nieuwere versies van Lucia en Drizzle waardoor het grootste deel van de functionaliteit ook lokaal werkte.

**Video link: https://www.youtube.com/watch?v=iouhcbeLe60**  

Om een goed idee te krijgen van het verschil tussen de twee ORM's en Auth methodes ben ik ook online gaan kijken op forums en websites voor pro's en cons van beide opties.

### Lucia vs Auth.js

**Reddit discussie 1: https://www.reddit.com/r/nextjs/comments/1atsah6/i_have_used_lucia_instead_of_next_auth_here_is_my/**   
**Reddit discussie 2: https://www.reddit.com/r/nextjs/comments/18dlhs8/do_you_prefer_nextauth_or_luciaauth/**  
**Vercel starter kit: https://vercel.com/templates/next.js/nextjs-lucia-auth-email-password-reset-drizzle**  

De conclusie na mijn research is dat Auth.js meer ondersteuning heeft en al een grote user base van NextAuth.js. Ook doet Auth.js eigenlijk alles voor je rondom authenticatie en JWS tokens met het nadeel dat het minder flexibel is. Desondanks is de meerderheid het eens over het feit dat de documentatie erg veel mist en een groot nadeel kan zijn. Lucia aan de andere hand is een nieuwere auth methode met een stuk minder ondersteuning en populariteit. Hierdoor is minder vaak informatie terug te vinden maar hier tegenover staat wel hun uitstekende documentatie. Verder is Lucia erg flexibel en is de werking van de functionaliteit minder abstract. Dit kan voor meer moeilijkheid zorgen maar geeft de developer ook een stuk meer controle over de werking hiervan.

### Drizzle vs Prisma

**Prisma breakdown: https://www.prisma.io/docs/orm/more/comparisons/prisma-and-drizzle#:~:text=Drizzle%20and%20Prisma%20ORM%20operate,of%20application=%20developers%20in%20mind.**    
**Reddit discussie 1: https://www.reddit.com/r/nextjs/comments/1ajorm5/prisma_or_drizzle_orm_which_one_best/**  
**Reddit discussie 2: https://www.reddit.com/r/nextjs/comments/18rwh7a/prisma_vs_drizzle_in_2024_has_prisma_gotten_any/**   

Prisma heeft zelf een extensieve side-by-side gedaan voor de twee ORM's met als conclusie dat ze eigenlijk erg op elkaar lijken en in mijn geval dezelfde functionaliteit leveren. Er zijn verschillen zoals het level van abstractie dat een verschil kan maken voor developen maar over het algemeen leveren ze dezelfde functionaliteiten in een ander jasje in mijn ogen. De community is ook verdeeld over de twee ORM's met Prisma als de huidige favoriet, vooral vanwege het feit dat het een stuk ouder is dan Drizzle en dus meer gebruikers heeft.

### Vercel postgres vs andere opties

**Drizzle docs: https://orm.drizzle.team/docs/get-started-postgresql**  
**Vergelijking Postgres vs SQL: https://cloud.google.com/learn/postgresql-vs-sql**   
**RDBMS vs DBMS: https://www.geeksforgeeks.org/difference-between-rdbms-and-dbms/**   
  
Uiteindelijk moest ik een keuze maken voor mijn gehoste db ipv de lokale db. Om te beginnen ben ik langs gegaan bij Krijn voor advies hierover. Krijn gaf hier het advies om het simpel te houden en een SQL server gebaseerde database te gebruiken zoals je kan doen bij MySQL. Omdat SQL server een oude technologie is met veel setup voor MySQL en geavanceerde documentatie, koos ik ervoor om een meer moderne, passende oplossing op te zoeken. 

Ik begon mijn zoek door de Drizzle docs te lezen voor ondersteunde implementatie aangezien drizzle vooral zou praten met de db. Hier kwam ik al snel Postgresql tegen, een soort dialect voor SQL dat in veel moderne systemen gebruikt wordt. Ik zag hier meteen twee systemen die me bekend voor kwamen, namelijk Supabase en Vercel Postgres. Supabase kwam veel voor toen ik op zoek was naar een authenticatie systeem als een goede combinatie met prisma en/ of drizzle. Vercel kwam ik uiteraard tegen omdat ik hier al meerdere keren websites heb gehost. Na de documentatie van beide te vergelijken ben ik tot de keuze gekomen om Vercel Postgres te gebruiken. Dit komt omdat ik al eerder goede ervaringen heb gehad met Vercel als host, de service gratis is en goed gedocumenteerd is. Supabase had weinig documentatie voor mijn specifieke tech stack en het voelde onnodig om nog meer nieuwe technologie toe te voegen aan een component vol met nieuwe technologieen.

# Ontwerpen

# Bouwen

# Integreren

# Testen
