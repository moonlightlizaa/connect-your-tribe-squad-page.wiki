# Bouwen

Hier heb ik gedocumenteerd wat ik heb gedaan om mijn squad page te maken! 

### Inhoud:

[De Basics🫧🌷](https://github.com/moonlightlizaa/connect-your-tribe-squad-page/wiki/Bouwen/#de-basics)
<br>
[Filteren🌷🫧](https://github.com/moonlightlizaa/connect-your-tribe-squad-page/wiki/Bouwen/#filteren-route-maken-in-index)

## De Basics 

Ik heb als eerste stap de files van mijn Profile Card overgenomen om te beginnen met mijn Squad Page. 

<img width="1091" alt="Screenshot 2023-02-18 at 7 09 32 PM" src="https://user-images.githubusercontent.com/106411511/219881632-3b88a400-ef00-4de1-b210-3a3edc6c0bbd.png">

Deze stappen gingen wel makkelijk na de uitleg tijdens het college. 

![wiki](https://user-images.githubusercontent.com/106411511/231463338-d4685919-a063-4f88-b4a5-4d19728136d4.jpg)

### API Gebruiken

Ik heb tijdens de workshop geleerd hoe ik de informatie in de API kan laten zien op mijn pagina. Ik heb natuurlijk als eerste mijn index.js klaargemaakt (Ik heb het gekopieerd van mijn profile card). 

Daarna heb ik als eerste geprobeerd om de member avatar te laten zien door `<%= member.avatar%>` te gebruiken. Vervolgens heb ik ook member naam en achternaam kunnen toevoegen. Hierna ben ik verder gegaan met de CSS van mijn kaartje. 

Om dit te doen voor alle members heb ik dit toegevoegd:  `<% squad.members.forEach(member => { %>` De forEach loop zorgt ervoor dat ik alle members in de API op mijn pagina krijg. 

### Placeholder Image

Ik heb ook een placeholder image toegevoegd met een if/else statement. Dit zorgt ervoor dat als een member nog geen avatar heeft toegevoegd aan de API er wel een ander plaatje word geladen, in plaats van niets. 


## Filteren: Route maken in index

Ik wou graag dat je kan filteren op naam en achternaam. Tijdens een workshop van Justus hebben wij geleerd hoe wij dit kunnen doen. Ik heb het begin hiervan ook gekopieerd van het voorbeeld tijdens de workshop. 

Nadat ik dit had gedaan wilde ik ook nog op een desc direction kunnen filteren. Hiervoor heb ik een if/else statement toegevoegd. 

### Uitleg if/else statement:
Als `orderDirection` gelijk is aan `"desc"` dan word `"&direction=DESC"` toegevoegd aan `"squadUrl"`, zo niet dan word `"&direction=ASC"`
toegevoegd. Dit zorgt ervoor dat ik mijn pagina kan sorteren op ASC en DESC direction.

<br>

![222](https://user-images.githubusercontent.com/106411511/231467054-cd624e4b-8023-452c-87ef-035978c816c8.jpg)

