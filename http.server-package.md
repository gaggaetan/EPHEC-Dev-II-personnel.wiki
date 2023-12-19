Je vais vous expliquer ici comment j'ai utiliser le package http.server pour pouvoir mettre un WebServer en local sur mon port 8080. Pour commencer, j'ai décider de prendre un de mes anciens projet avec du html, css et js que je vais tenter de mettre sur un WebServer.

Le lien vers le code :

### Explication du code : 

Dans un premier temps, on va choisir le port sur le quel va notre serveur être à l'écoute et il sera 8080. ensuite on va devoir créer une classe avec comme nom _Myserveur_ par exemple, qui hérite de la classe _BaseHTTPRequestHandler_ pour récupérer toutes le méthodes ce qu'il faut pour créer un web server. 

De mon côté, on va vouloir uniquement répondre au client lors d'un GET avec le fichier BeStream.html contenant code html de la page que l'utisateur doit charger. Pour cela on va modifier la méthode _do_GET()_ et y rajotuer quelques lignes


### Bibliographie :