## 🔬 Analyseren 

Ik ben begonnen met mijn github omgeving netjes te maken doormiddel van een github project board aan te maken met alle taken die gedaan moeten worden. De section van het bord bestaan uit to do, in progress en done. Op deze manier kan ik makkelijk bijhouden wat er gedaan moet worden en wat al klaar is. Om dingen toe te voegen aan het bord gebruik ik issues. Hier schrijf ik wat ik moet doen en zet ik er een label bij. Naarmate ik taken af heb zorg ik ervoor dat dit ook aangepast word in het board. 

Daarna heb ik de methode MoSCow toegepast op de issues die ik heb gemaakt.

Must have:

- Main page 
- Detail page
- Agenda page
- Crud


 Should have:

- Aanmeld formulier

Could have:

- Inlog systeem 

Wont have




## ✏️ Ontwerpen

Ik ben begonnen met het schetsen op papier. Hier heb ik een paar ontwerpen gemaakt. Ik heb alle paginas geschets die ik nodig heb voor dit project. Hierna heb ik voor mijzelf user stories geschreven om een idee te hebben wat ik wil bereiken met de paginas. Eenmaal klaar met de user stories ben ik een wireflow gaan maken met de verschillende processen die de gebruiker doorloopt wanneer hij/zij gebruik maakt van de website. 
Vervolgens ben ik de schetsen digitaal gaan uitwerken. Ik heb een paar variaties gemaakt zodat ik keuze heb op verschillende designs. Daarna ben ik de browser alvast gaan bouwen. Ik heb ervoor gekozen om ook in de browser te gaan designen door steeds kleine variaties uit te proberen en zo op een mooi design te komen.  

### User stories:

- Als gebruiker wil ik een pagina waar ik informatie kan vinden over we love web events.
- Als gebruiker wil ik een een detailpagina zien met meer informatie over een specifieke event.
- Als gebruiker wil ik een volledige overzicht hebben van alle events.
- Als beheerder wil ik events kunnen toevoegen op de pagina.


### Activity diagrams:






## ⚒️ Bouwen 

Ik ben begonnen met het installeren van al mijn dependecies. Ik heb gebruik gemaakt van Express, ejs, node-fetch, nodemon en bodyParser. Daarnaast heb ik voor de data gebruik gemaakt van de we love web api. Hierin heb ik content toegevoegd door gebruik te maken van thunderclient. 

De overzichtspagina die ik heb gebouwd bestaat uit:
- Header / nav
- Hero section
- Introduction 
- Instructions 
- Next events (Deze section klikt door naar de detailpage)
- Upcoming events (Deze section klikt door naar de detailpage)
- Footer 

Ik heb de overzichtspagina gemaakt in de huisstijl van FDND. Dit heb ik gedaan door de styleguide te volgen van FDND. Ik heb voornamelijk voor deze pagina de kleurcombinatie purple on blue gebruikt, een blauwe achtergrond met paarse text. Voor de kaartjes van de events heb ik de kleurcombinatie blue on purple gebruikt wat inhoud dat de kaarten een paarse achtergrond hebben met blauwe text.

Wanneer je op een kaartje klikt zul je naar de detailpagina gebracht worden van dat evenement. De detailpagina bestaat uit:

- Header/nav
- Hero section
- Info we love web event 
- Datum, tijd en locatie 
- Interresante events
- Footer 


Ik heb voor deze pagina dezelfde kleurcombinatie gebruikt als die van de overzichtspagina. Wel heb ik de layout anders ingedeeld door de informatie over het event en de datum en tijd info naast elkaar te zetten. Bovenin de nav zit een button voor een volledige overzicht van alle events. Deze button gaat naar de volledige agenda voor alle we love web events.

De agenda pagina bestaat uit:

- Header/ nav
- Titel 
- Overzicht van alle events 
- Footer

Voor deze pagina heb ik de kleurencombinatie green on blue en blue on green gebruikt. Ook heb ik gebruik gemaakt van wit voor de titel van deze pagina. Deze pagina heeft een blauwe achtergond met witte tekst voor de titel. Daarnaast hebben de kaartjes voor de events een groene achtergrond met blauwe text. 

Als laatste ben ik een crud formulier gaan bouwen waar je de events kan zien als beheerder en kan toevoegen, aanpassen en verwijderen. Ik ben begonnen met het ophalen van alle events en die heb ik in een overzicht bij elkaar gezet. Vervolgens heb ik een formulier gemaakt waarin je events kan toevoegen aan de api. Het is nu nog een work in progress omdat ik kleine problemen heb ondervonden waardoor de formulier wel de body meegeeft maar niet word toegevoegd aan de api.



 

## 🖥️ Integreren 

Integren heb ik gedaan met Heroku. Ik heb deze repo gekoppeld met heroku en deze deployed!



## ✅ Testen  
Ik Heb voornamelijk issues gehad met het testen van mijn crud formulier. Dit is nog steeds een work in progress die ik zal blijven testen totdat het werkt.
