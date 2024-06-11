# Analyseren
## Toevoeging teammate

Aan het begin van sprint 20 zijn alle CMD studenten terug gekomen van hun 10 weekse minor. Deze studenten hebben zich aangesloten bij de verschillende agency projecten om de laatste 10 weken mee te helpen. Mijn nieuwe teammate is Ivar en samen met hem ben ik een nieuwe samenwerking begonnen voor de laatste 10 weken. Om elkaar beter te leren kennen zijn we begonnen met een team canvas maken om elkaars sterktes en zwaktes te leren en wat afspraken te maken voor de samenwerking.

_Team canvas_  
![image](https://github.com/MokhtarAkle/grote-themas-sprint-19/assets/45001009/23233302-43c5-494d-b8af-aa9fa1013717)

Na deze punten te bespreken zijn we begonnen met een planning maken gebaseerd op de openstaande taken van sprint 19. Hier hebben we de keuze gemaakt om Ivar een groote variatie aan taken te geven om het project beter te leren kennen en wat terug te komen in het coderen na 10 weken niets. 

_Gemaakte planning_
![image](https://github.com/MokhtarAkle/grote-themas-sprint-19/assets/45001009/e0fa883a-aee4-4871-9c86-b04f23dfa6ac)

Persoonlijk ben ik gaan werken aan een manier om tags up te loaden met de upload form en een manier om bestanden up te loaden. Beide moesten ook terug weergeven worden bij de bestaande cards. Hiervoor moest ik de huidige structuur van tags analyseren in directus en de huidige upload structuur van de tags. Vervolgens moest ik de vraag van de opdrachtgever analyseren in de vorm van gewenste sub tags en dan uitvogelen hoe ik deze zou kunnen toevoegen aan het bestaande systeem.

## Stoppen met platform grote thema's

Na de vorige assessement en wat overleg tussen Joost en Irene, was het duidelijk dat er geen prioriteit lag bij grote thema's voor dit project. Hierdoor werd de keuze gemaakt om eerder te stoppen met het project zolang deze situatie hetzelfde bleef. Om er een succesvol project van te maken voor ons, hebben we ervoor gekozen om hier nog mee door te gaan voor de komende 3 weken om alle belangrijke openstaande taken af te ronden. Samen met Ivar zijn we dus nogmaals naar de planning gaan kijken om te prioriteren welke taken af zouden moeten en welke achter gelaten kunnen worden voor toekomstige teams. Hier heb ik er voor gekozen om mijn bestaande taken af te maken in de vorm van tags en bestanden kunnen toevoegen en weergeven. Ivar heeft ervoor gekozen om al zijn taken af te ronden buiten de responsiveness taken aangezien dat kleine veranderingen zijn. Joost heeft vervolgens nog een gesprek gehad met Irene waarin bevestigd is dat de prioriteit laag was en we zouden stoppen met het project.

## Toevoegingen formulier PE

Na een informatieve workshop van Joost te krijgen over het gebruik van use:enhance en het verbeteren van een formulier, heb ik ervoor gekozen om dit toe te voegen aan het bestaande upload formulier. De keuze hiervoor is vooral gemaakt omdat dit effectief zou kunnen communiceren dat ik een compleet component kan maken volgens de bestaande gedragscriteria. 

_Overzicht workshop_
https://github.com/MokhtarAkle/grote-themas-sprint-19/wiki/Workshops#progressive-enhanced-forms

## Intersection observer

Om de performance van de site te verbeteren heb ik er voor gekozen om lazy loading toe te voegen aan de verschillende images op de website. Om dit te doen ben ik onderzoek gaan doen naar bestaande implementaties hiervan. Ik kwam al snel tegen de intersection observer, een ingebouwde javascript functie waarmee je kan checken of een element zich bevindt in de huidige viewport. Helaas kwam ik er al snel tegen dat dit niet correct werkt in svelte projecten, waarschijnlijk door de loading order van de DOM. Hierdoor ben ik meer research gaan doen waarna ik de svelte-intersection-observer tegen kwam, een implementatie voor svelte. Hiermee is het uiteindelijk wel gelukt zoals beschreven staat in de bouw sectie.

_[Svelte intersection observer](https://www.npmjs.com/package/svelte-intersection-observer)_
  
# Ontwerpen

Om de nieuwe tag selectie te presenteren aan de opdrachtgever heb ik een figma design gemaakt om de verschillende opties te illustreren. Ook heb ik ontwerpen gemaakt voor de like functie die we uiteindelijk niet gaan maken. Ik heb al deze opties gepresenteerd en om feedback gevraagd waarna een keuze is gemaakt om de 2e optie te gebruiken voor de nieuwe tags.

_Figma designs_
![image](https://github.com/MokhtarAkle/grote-themas-sprint-19/assets/45001009/7665620d-0877-4b68-8fb8-546052e99d6d)

Terwijl ik een loading state aan het toevoegen was realiseerde ik me dat ik hier een loading symbool voor nodig zou hebben. Na wat rond te googlen kwam ik al snel tegen loading.io aan. Een site waarmee je custom animaties makkelijk kan maken en downloaden in verschillende formaten. Één van de beschikbare symbolen was uiteraard het loading symbool waarna ik deze een paar veranderingen heb meegegeven en als svg heb gedownload en toegevoegd.

_[loading.io tool](https://loading.io)_
![image](https://github.com/MokhtarAkle/grote-themas-sprint-19/assets/45001009/5f0c3f61-b471-4f64-92f1-0c7180f3f300)

_Uiteindelijke implementatie_
![image](https://github.com/MokhtarAkle/grote-themas-sprint-19/assets/45001009/acd10bf8-77c7-4ec6-9056-a3e6dcd59b95)

# Bouwen

## Performance verbeteringen

Een groot deel van de website zonder verbeteringen, was de performance. Ik ben deze dus gaan verbeteren door verschillende technieken te implementeren gebaseerd op feedback van de performance testen zoals lighthouse en webpagetest. Om layout shifts te voorkomen heb ik een width en height gegeven aan alle images op de website via css. Dit zorgt ervoor dat er geen kans is op layout shift omdat de width en height al zijn verklaard als de image wordt gedownload en weergeven.

_Veranderingen width en height_  
![image](https://github.com/MokhtarAkle/grote-themas-sprint-19/assets/45001009/bb7e8c9f-231e-4d6f-bead-26a614d4ea5c)

De gif op de voorpagina was ook erg groot en nam veel tijd om te laden, deze heb ik dus gecomprimeerd en vervangen. Vervolgens heb ik een intersectionobserver toegevoegd aan de foto's in de werkvorm cards om de pagina sneller in te laten laden. Deze observer maakt gebruik van native javascript om een observer toe te voegen aan een element waarna deze kan aangeven of het element zich in de huidige viewport bevind. Vervolgens switched de source van een lege image naar de echte content.

_Implementatie native intersection observer_  
![image](https://github.com/MokhtarAkle/grote-themas-sprint-19/assets/45001009/756ac30a-5be1-4357-92d7-e15306c44639)

Helaas werkte deze implementatie niet, waarschijnlijk door de volgorde waarin de elementen en observer worden ingeladen. Vervolgens ben ik na onderzoek de svelte-intersection-observer gaan implementeren. Het principe is hier hetzelfde maar deze module is speciaal voor svelte opgebouwd.

_Svelte intersection observer implementatie_  
![image](https://github.com/MokhtarAkle/grote-themas-sprint-19/assets/45001009/551a57d1-3f46-48f4-97cb-022bb578589d)

## Feedback opdrachtgever implementeren

Na de sprint review met de opdrachtgever heb ik een lijst aan wensen gekregen voor de site. Deze wensen heb ik gedeeltelijk geimplementeerd gebaseerd op de beschikbare tijd. Na de verandering van de tags en de toevoeging van de sub tags was er uiteraard de wens om het bestaande filter om te bouwen zodat het werkt met het nieuwe systeem. Hier heb ik gebruik gemaakt van de opgehaalde data om de tekst van de knoppen te veranderen naar de 4 nieuwe categorieën. Ik heb een nieuwe dropdown toegevoegd met de sub tags als opties gebaseerd op de bijbehorende tag. Ten slotte heb ik de verschillende sub tags een border gegeven gebaseerd op de ingevulde kleur van de sub tag doormiddel van css variabele.

_Code filter menu_  
![image](https://github.com/MokhtarAkle/grote-themas-sprint-19/assets/45001009/9d010347-3d80-4deb-a6a0-809a1817c5f3)

_Implementatie filter menu_  
![image](https://github.com/MokhtarAkle/grote-themas-sprint-19/assets/45001009/84980d01-26f5-45df-a7f9-c565e9bcbb54)

Vanwege de beschikbare tijd heb ik de functionaliteit van de filter niet verandert. Er is ook gevraagd om een reset knop voor de zoekbalk waarmee de input snel gewist kan worden. Hier heb ik het reset input element voor gebruikt i.c.m een eventlistener die gebaseerd op ingevulde waarde de resetknop weergeeft. 

_Code reset knop_   
![image](https://github.com/MokhtarAkle/grote-themas-sprint-19/assets/45001009/bdc53de8-a7bc-4551-b573-25e3856ce43b)

_Implementatie reset knop_  
![image](https://github.com/MokhtarAkle/grote-themas-sprint-19/assets/45001009/e624c08f-46ad-424e-bd57-45bd4ad021ce)

Verder heb ik veel kleine veranderingen en toevoegingen gemaakt zoals namen veranderen, de filterknop pijl reactive maken en verschillende bugfixes. Omdat er nog geen checkboxes werden gebruikt moest ik deze met dezelfde atomic design principes opzetten en toevoegen. 

## Toevoegingen aan upload functionaliteit 

### Sub tags

De opdrachtgever wilde ook graag de mogelijkheid zien om met het upload form tags te selecteren en bijlage kunnen toevoegen voor de werkvorm. Het verschil was dat ik hier ook in de input zelf data nodig had om de verschillende sub tags als opties te weergeven. Om dit de toen heb ik de data als prop meegegeven aan de molecule waarna deze het meegeeft aan de atom waar ik er gebruik van maak om de opties in te vullen. Verder geef ik de icon source, label text, input type, id en opties mee als props zodat het component flexibel ingezet kan worden.

_Code sub tag toevoeging_  
![image](https://github.com/MokhtarAkle/grote-themas-sprint-19/assets/45001009/a1bb6a1d-719d-48ba-b0ac-8d1f789f550e)
![image](https://github.com/MokhtarAkle/grote-themas-sprint-19/assets/45001009/4c4d73b4-e9f1-4332-ab24-abaa63055458)
![image](https://github.com/MokhtarAkle/grote-themas-sprint-19/assets/45001009/66897df9-cf75-4355-8cc7-56cacadfd72b)

_Implementatie sub tag toevoeging_  
![image](https://github.com/MokhtarAkle/grote-themas-sprint-19/assets/45001009/f82cd032-4ae9-4902-8a3a-881030a91403)

Vervolgens moest ik de data uit de form uploaden naar directus om de werkvorm te weergeven op de site. De implementatie hiervan was anders dan andere elementen aangezien dit meerdere waardes tegelijk moest kunnen terug sturen en dus een array aan data was. Gelukkig was dit simpel op te lossen door getAll te gebruiken op de formdata in plaats van get. Wel moest ik de id van de sub tags toevoegen als de waarde van de inputs om deze op te halen. Ten slotte moest ik een weergave toevoegen voor de sub tags in de werkvorm. Dit heb ik gedaan door met een `each` loop de `title` van de sub tags als de waarde van een `<p>` te gebruiken en de color van de sub tag mee te geven als een css variabele op de border van een div.

_Code sub tag toevoeging_  
![image](https://github.com/MokhtarAkle/grote-themas-sprint-19/assets/45001009/c24d8a4c-5927-4c65-874a-723a13e99243)
![image](https://github.com/MokhtarAkle/grote-themas-sprint-19/assets/45001009/474756e4-8f0e-4ac9-ba5d-e1af87084559)
![image](https://github.com/MokhtarAkle/grote-themas-sprint-19/assets/45001009/ebcec3f0-7460-4d22-a43d-56ed348dab12)

### Bestanden

Het kunnen toevoegen van één of meerdere bestanden als bijlage voor de werkvorm was een andere wens van de opdrachtgever. Het huidige upload formulier maakt al gebruik van een file upload om de thumbnail en video toe te voegen maar deze manier werkt niet voor meerdere bestanden tegelijk. Ik kon uiteraard wel hetzelfde component gebruiken met als enige verschil de geaccepteerde formaten van de input. Voor de server afhandeling check ik voor elk bestand dat ik ophaal met `getAll` of deze bestaat waarna ik deze toevoeg aan een array, `filesToUpload`. Dit array wordt samen met alle andere bestanden geupload naar de directus file library. Vervolgens moest ik de bestanden toevoegen aan de werkvorm waarvoor ik nogmaals over de `werkvormFiles` loop waarna ik de `filestoUpload` filter op bestanden die overeenkomen met de `werkvormFiles`. Ten slotte voeg ik de ids van deze bestanden toe aan een nieuw array waarna ik deze toevoeg aan de data die word gepusht naar de werkvorm.

_Code bestanden uploaden_  
![image](https://github.com/MokhtarAkle/grote-themas-sprint-19/assets/45001009/12c6e740-27f0-4e4e-a7fc-ad09d67aeb32)
![image](https://github.com/MokhtarAkle/grote-themas-sprint-19/assets/45001009/3c55e5aa-6d2d-44a0-9cc5-c3d6c1e4606e)
![image](https://github.com/MokhtarAkle/grote-themas-sprint-19/assets/45001009/386a3b48-6e35-44dc-81cc-41a88d692724)

Ik moest uiteraard nog wel een manier toevoegen om deze bestanden te weergeven. Ik ben dus gaan googlen waarna ik erachter kwam dat een `iframe` het ideale element voor mij was. Dit omdat een iframe natively pdf's en foto's kan weergeven, de twee meest voorkomende bijlage. Om de bestanden te weergeven heb ik een link naar het gehoste file opgezet door de id van de bestanden toe te voegen aan een link en dit als src te gebruiken. Ook heb ik een link toegevoegd naar dezelfde locatie met de download optie toegevoegd.

_Code bestanden weergeven_  
![image](https://github.com/MokhtarAkle/grote-themas-sprint-19/assets/45001009/b9abe3e2-7aa7-46d4-a9bb-d5bace536e63)

_Implementatie bestanden weergeven_  
![image](https://github.com/MokhtarAkle/grote-themas-sprint-19/assets/45001009/bd7cb946-faf2-4992-bebc-7849a6069dac)
![image](https://github.com/MokhtarAkle/grote-themas-sprint-19/assets/45001009/1d1748f0-d517-438d-bfcf-95c59f6049a4)

## Verbeteringen upload formulier PE

Na een interessante workshop van Joost gevolgd te hebben, heb ik ervoor gekozen om het formulier opnieuw langs te gaan om deze nieuwe kennis toe te passen. Ik heb hier de bestaande handleSubmit functie uitgebreid om een loading state toe te voegen terwijl de werkvorm wordt geupload. Dit heb ik gedaan door op submit een variabele naar true te veranderen om vervolgens een class variabel ook naar true te veranderen. Door de shorthand svelte class directive te gebruiken wordt de class toegevoegd aan het loading element zodra loading true wordt. Vervolgens wacht applyAction op de reactie van de geuploade data waarna loading op false wordt gezet en weer een andere class variabele naar true wordt verandert. Ook heb ik een check toegevoegd voor als de geuploade data een error teruggeeft. Een variabele wordt dan gevuld met de error messages en toegevoegd aan het scherm in plaats van de success message.

_Code loading state en error checking_  
![image](https://github.com/MokhtarAkle/grote-themas-sprint-19/assets/45001009/20635258-cf4a-4398-8b0d-c9dc240ad6b0)
![image](https://github.com/MokhtarAkle/grote-themas-sprint-19/assets/45001009/6d59602e-588d-44fa-b75b-becdeb9df7c8)

_Implementatie loading state en error checking_  
![](https://i.gyazo.com/dd2bc58700f245e6544bd57ffc7462ef.gif)
![](https://i.gyazo.com/28010135faa17b8f13250f65caf991ef.gif)

# Integreren

# Testen