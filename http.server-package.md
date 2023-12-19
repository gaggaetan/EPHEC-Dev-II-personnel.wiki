Je vais vous expliquer ici comment j'ai utiliser le package http.server de python pour pouvoir mettre un WebServer en local sur mon port 8080. Pour commencer, j'ai décider de prendre un de mes anciens projet avec du html, css et js que je vais tenter de mettre sur un WebServer.

Le lien vers le code : [ici](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/tree/1c09ef5e9bcac288121d49f051248fbf821e03d2/web%20server)

Le lien vers la vidéo : [ici](https://ephec.sharepoint.com/:v:/r/sites/enregistrement796/Documents%20partages/General/Recordings/Nouvelle%20r%C3%A9union%20de%20canal-20231220_003833-Enregistrement%20de%20la%20r%C3%A9union.mp4?csf=1&web=1&e=O4biQV&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)

### Explication du code : 

Dans un premier temps, on va choisir le port sur le quel va notre serveur être à l'écoute et ici il sera 8080. Ensuite on va devoir créer une classe avec comme nom _Myserveur_ par exemple, qui hérite de la classe _BaseHTTPRequestHandler_ pour récupérer toutes le méthodes ce qu'il faut pour créer un web server.

De mon côté, on va vouloir uniquement répondre au client lors d'un GET avec le fichier BeStream.html contenant code html de la page. Pour cela on va modifier la méthode _do_GET()_ et y rajouter quelques lignes. Dans un premier temps, on va faire en sorte que si aucun fichier n'est spécifier dans URL, on va rediriger l'utilisateur vers le fichier principal : _BeStream.html_ tout en gérant les chemins de mes dossiers correctement. On va ensuite continuer par lire le fichier demandé (BeStream.html par défaut) et sauvegarder le tout dans une variable pour pouvoir l'envoyer plus facilement.

Nous allons ensuite avoir ces 4 lignes : 
```
self.send_response(200)
self.send_header("Content-type", mime_type)
self.end_headers()
self.wfile.write(content)
```

La première ligne permet d'avoir une réponse avec le code 200 qui spécifie que tout s'est bien passé, la seconde ligne permet de spécifier quel type de document on envoit avec le mime_type qui est une variable qui va correspondre au bon mime par rapport à l'extension du document garce à cette ligne de code ci : `mime_type, _ = mimetypes.guess_type(file_path)` (on utilise le package mimetypes pour faire cela). La troisième ligne permet de fermer le header et de donc finir avec le contenu de la page html qui est dans la variable _content_.

En cas d'erreur, dans les documents que le client veut charger, nous avons aussi prévu de renvoyer une page avec numéro 404 pour prévenir qu'il y eu une erreur au client. Par exemple si le client veut charger index.html alors que celui ci n'existe pas



### Bibliographie :

- Create a Python Web Server - Python Tutorial. (s. d.). Learn Python Programming - Python Tutorial. https://pythonbasics.org/webserver/
- howCode. (2018, 5 mars). Simple Python Web Server [Vidéo]. YouTube. https://www.youtube.com/watch?v=hFNZ6kdBgO0
- http.server HTTP servers. (s. d.). Python documentation. https://docs.python.org/3/library/http.server.html
- NeuralNine. (2021, 26 décembre). Simple HTTP Server in Python [Vidéo]. YouTube. https://www.youtube.com/watch?v=DeFST8tvtuI