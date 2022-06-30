 # Performance check

## Pre optimization:

<img width="671" alt="Schermafbeelding 2022-06-30 om 21 45 55" src="https://user-images.githubusercontent.com/90189750/176764197-1444b1a0-7122-4ab1-a167-2d5ad4a729cd.png">
)

Zoals te zien is heeft de website een score van 98%. Dit al vrij hoog voor de performance. Ik maak voor deze website weinig gebruik van zware bestanden zoals images, vandaar dat ik denk dat de performance zo hoog scoort. 

### Verbeterpunten:

- Cumulative Layout Shift
  
CLS meet de beweging van zichtbare elementen in de viewport. Een voorbeeld wat hiermee bedoelt word is dat de layout soms beweegt waardoor je bijvoorbeeld iets klikt wat helemaal niet je bedoeling was, of dat wanneer je iets aan het lezen bent de layout verschuift waardoor je kwijt bent waar je was. Dit zijn kleine dingen maar zeker belangrijk voor de perfomance van een website. 
 
### CLS verbeteren

#### Image elements do not have explicit width and height

Dit betekent dat de afbeelding die ik heb geen width of height heeft. Het is belangrijk om afbeeldingen altijd een width en een height mee te geven. Dit zorgt ervoor dat de browser de juiste correcte hoeveelheid ruimte kan bepalen in het document terwijl de afbeeldingen aan het laden is.

Als dit aangepast word kan het 0.36s besparen.

## Overige verbeterpunten:

### Serve images in next-gen formats

images nemen een grote hoeveelheid aan data in. Tegenwoordig bestaan er next gen formats zoals afiv en webp die ervoor zorgen dat de afbeeldingen zo weinig mogelijk opslag in nemen maar de kwaliteit toch nog optimaal blijft hiervoor kan je dus gebruik maken van image formats zoals .afiv .webp en .jpg. Afiv is een vrij nieuwe image compression die ervoor zorgt dat de kwaliteiten de details van de foto niet minder worden tijdens het compressie proces. Afiv word momenteel alleen maar op een paar browsers ondersteund. Daarom moet je ook gebruik maken van .webp en .jpg als fallback voor de afbeeldingen.

Als dit word toegepast kan dit 0.2s besparen

## Deze pagina scoort goed op
- FCP (First Contentful Paint)
   FCP meet hoe lang het duurt voor de browser om het eerste deel van de DOM content te renderen nadat een een gebruiker navigeert naar jou pagina. Images, non-white <canvas> elements, and SVGs worden gezien als DOM content. Met een tijd van 1.9 sec kan dit vele malen sneller. De volgende dingen kunnen gedaan worden om dit te verbeten:

- SI ( Speed index)
SI oftewel speed index meet hoe snel de content visueel zichtbaar is tijdens de page loading.

- LCP (Largest Contentful Paint)
Largest Contentful Paint marks the time at which the largest text or image is painted. Larges Contentful Paint meet de tijd wanneer de grootste text of image zichtbaar is. 

- TTI (Time to Interactive)
Time to Interactive geeft de tijd aan wanneer de paginas die je bezoekt interacief is. 

- TBT (Total Blocking Time)
Total Blocking Time rekent de tijd tussen de FCP en TTI. Het meet de tijd hoelang het duurt voordat er gereageerd word op de input van de gebruiker. Denk hieraan aan muisklicks, screen taps en keyboard taps. Met een score van 0 ms heeft deze pagina een snelle TBT.


