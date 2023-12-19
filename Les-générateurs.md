### Qu'est-ce qu'un générateur ?
Un générateur est une expression qui permet de traiter de grandes listes et de grands nombres sans encombrer la mémoire. Lorsqu'on appelle un générateur, les éléments sont générés un à un grâce à une suite logique. Un exemple couramment utilisé de générateur est l'expression range(). Elle permet de générer, à chaque itération, le prochain nombre en fonction de sa règle (début, pas et fin), permettant ainsi de créer une séquence de nombres très grande sans stocker la liste complète en mémoire. Par exemple : data1 = [i for i in range(6000000)].
### Le Yeild
Une manière plus avancée d'utiliser les générateurs est d'utiliser le mot-clé yield. Il permet de créer des fonctions génératrices, indiquant au programme qu'il doit renvoyer un élément à la fois. Par exemple, si l'on souhaite obtenir une liste des nombres premiers, plutôt que de la stocker entièrement en mémoire, on peut utiliser une fonction génératrice pour les générer un par un jusqu'à un nombre très élevé. Cela évite de surcharger la mémoire, car la fonction génératrice ne générera qu'un seul nombre premier à la fois en le récupérant dans une liste potentiellement longue.

Voici un exemple de code pour générer les nombres premiers avec un générateur :

```
def is_prime(num):
    if num < 2:
        return False
    for i in range(2, int(num**0.5) + 1):
        if num % i == 0:
            return False
    return True

def generate_primes(start, limit):
    for x in range(start, limit):
        if is_prime(x):
            yield x

for x in generate_primes(2, 20):
    print(x)
```

Résultat dans ce cas :

```
2
3
5
7
11
13
17
19
```

### Bibliographie

- A. M, K. (s. d.). Guide pratiqueÂ : programmation fonctionnelle. Python documentation. [https://docs.python.org/fr/3/howto/functional.html?highlight=générateur#generator-expressions-and-list-comprehensions](https://docs.python.org/fr/3/howto/functional.html?highlight=g%C3%A9n%C3%A9rateur#generator-expressions-and-list-comprehensions)
- Expression idiomatique : Génération à la demande. (s. d.). Bienvenue sur le site officiel UKO. https://www.ukonline.be/cours/python/opti/chapitre1-3
- getCodingKnowledge. (2019, 16 mai). [14/??] Découverte des générateurs | Python 3 avancé pour débutants [Vidéo]. YouTube. https://www.youtube.com/watch?v=0CqY-k34eY4
- Les itérateurs et les générateurs python. (s. d.). Python language de programmation apprendre cours tutoriaux django informatique dévelopement web internet script. https://python.doctor/page-iterateurs-iterator-generateur-generator-python
- Van Den Shriek, V. (s. d.). Python avancé : Ressources. EPHEC Moodle. https://moodle.ephec.be/mod/page/view.php?id=436411
- Van Den Shriek, v. (s. d.). Dev II - 2T :Notions avancées de Python. EPHEC Moodle. https://moodle.ephec.be/pluginfile.php/651547/mod_resource/content/0/python_avance.pdf
