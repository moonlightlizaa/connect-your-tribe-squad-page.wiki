# Bouwen

Hier heb ik gedocumenteerd wat ik heb gedaan om mijn squad page te maken! 

## De Basics 

Ik heb als eerste stap de files van mijn Profile Card overgenomen om te beginnen met mijn Squad Page. 

<img width="1091" alt="Screenshot 2023-02-18 at 7 09 32 PM" src="https://user-images.githubusercontent.com/106411511/219881632-3b88a400-ef00-4de1-b210-3a3edc6c0bbd.png">

Deze stappen gingen wel makkelijk na de uitleg tijdens het college. 

### API Gebruiken

Ik heb tijdens de workshop geleerd hoe ik de informatie in de API kan laten zien op mijn pagina. Ik heb natuurlijk als eerste mijn index.js klaargemaakt (Ik heb het gekopieerd van mijn profile card). 

Daarna heb ik als eerste geprobeerd om de member avatar te laten zien door `<%= member.avatar%>` te gebruiken. Vervolgens heb ik ook member naam en achternaam kunnen toevoegen. Hierna ben ik verder gegaan met de CSS van mijn kaartje. 

Om dit te doen voor alle members heb ik dit toegevoegd:  `<% squad.members.forEach(member => { %>` De forEach loop zorgt ervoor dat ik alle members in de API op mijn pagina krijg. 

![wiki](https://user-images.githubusercontent.com/106411511/231463338-d4685919-a063-4f88-b4a5-4d19728136d4.jpg)
