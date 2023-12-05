
# 1)	Pré / post
Les pré et les post font partie de la programmation par contrat qui est une programmation qui explique ce que fait la fonction avec ce qu’elle doit avoir pour fonctionner avec le pré et quel est le/les résultat(s) avec le post.
Dans le pré nous allons retrouver plusieurs choses :
- L’état attendu de l’objet lui-même (avec le self)
- Pour les autres paramètres nous y mettrons leur type et si c’est un Object on doit spécifier l’état dans lequel il est attendu.

Pour le post nous devons spécifier tout ce que la fonction peut potentiellement faire. Voilà les quatre càs habituels auxquels il faut penser. :
-	Dire s’il y a une modification dans l’état de l’Object (avec le self), ou bien s’il y a une modification dans un autres Object
-	Dire quel est le retour de la fonction s’il y en a.
-	Dire si la fonction va modifier un fichier (écrit dedans,…)
-	Dire les raise possible et pourquoi ils peuvent arriver
# 2)	Le self
Le self est utilisé en paramètre d’une méthode dans une classe avec l’objectif de récupérer l’état de l’Object et de pouvoir le manipuler affin de faire des opération spécifique avec.
#3)	Les exceptions
Une exception est un signal lancer par un programme affin de prévenir qu’une erreur/soucis est arriver. Pour faire cela on utilise le « raise ValueError("Message d'erreur")» pour en lancer une. Lorsqu’une exception est lancée, le programme devrait normalement s’arrêter et préciser à l’utilisateur le soucis. 

Mais pour éviter d’arrêter le programme subitement, on peut récupérer le signal avec un « try :» et  « except ValueError:». Plus concrètement le code dans le « try :» va s’exécuter si un signal est lancer avec le « raise ValueError("Message d'erreur")», on va regarder si un « except » correspond au signal « ValueError » dans ce cas-ci. S’ils sont identiques, le code dans le except va se jouer. À la suite de cela le programme va reprendre à la suite du except pour continuer à faire tourner le programme comme si de rien ne s’était passé.
# 4)	L’encapsulation
L’encapsulation est le principe de restreindre l’accès aux données et de contrôler la manière dont elles sont modifiées.

Pour faire cela, dans une Class, nous avons les variables public qui sont juste nommé de la manière suivante : « self.test = ». Celle-ci sont accessible en dehors de la Class. Nous avons les variables privé qui ne sont pas accessible en dehors de la classe, celle-ci s’écrive de cette manière : « self.__test = ». Et dernièrement nous avons aussi les variables « semi-privé » qui ne sont pas destiner à être utiliser en dehors de la Class mais on peut tout de même le faire, c’est juste une conventions.

Pour pouvoir tout de même récupérer les variables privée en dehors de la Class, on peut créer un getter en tant que méthode à ma Class.
# 5)	héritage
L’héritage permet de récupérer les propriétés, méthodes d’une autres Class.

Par défaut, lorsque l’on créer une classe, on hérite par défaut d’une classe mère qui ajoute de nombreuse méthodes comme __str__(), __init__(). Dans cette classe, lorsque nous allons créer une méthode __init__(), nous allons réécrire cette méthode et donc en quelque sorte oublie ce qui y était par défaut. Ceci est appeler la surcharge des méthodes.

En plus de cela, certaines méthodes comme __add__ peuvent se simplifier se l’appel, par exemple au lieux de faire obj1.__add__(obj2) pour utiliser la méthode __add__, on peut plus simplement faire obj1 + obj2. Ceci est aussi les cas pour le __sub__ qui peut être un -, le __mul__ qui devient un *,.. 

Pour reparler d’héritage, on peut bien sur faire en sorte qu’un classe hérite d’une autre Class, pour récupérer ses méthodes et caractéristiques mais je n’en parle pas plus dans cette synthèse.
