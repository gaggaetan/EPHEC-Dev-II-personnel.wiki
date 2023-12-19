### Qu'est ce qu'un générateur ?
un générateur est une expression qui permet de traiter des grande liste et avec de grand nombres sans encombrer la mémoire. Pour cela, losqu'on appelé un générateur, on va générer les nombre l'un à la suite de l'autre grace à une suite logique. Un exemple de générateur que l'on utilise sans savoir est l'expression range(), il permet par exemple de générer à chaque fois le prochain nombre utiliser (avec les itérateurs) en fonction de sa règle (début, pas et fin) et de donc avoir une range très grande. ex : `data1 = [i for i in range(6000000)]`

Une façon plus évoluer d'utiliser le générateur, est avec le mots clef yield. Ce mot clef nous permet de créer des fonction géneratric, pour que le programme comprenne qu'il va devoir renvoyer un élément à la fois. par exemple si je veux une liste des nombres premier, au lieux de l'enregistre entièrement, je peux utiliser une fonction généeratrice pour les générer un par un j'jusqu'à un nombre très haut sans embêter la mémoire car elle devra uniquement générer 1 le nombre premier suivant et aller le chercher dans une liste très longue et lourde pour la mémoire.

Voici mon code pour générer les nombre premier avec un générateur :
`def is_prime(num):
    if num < 2:
        return False
    for i in range(2, int(num**0.5) + 1):
        if num % i == 0:
            return False
    return True

def generate_primes(start, limit):
    for x in range(2, limit):
        if is_prime(x):
            yield x


for x in generate_primes(2, 20):
    print(x)`
et le résultat dans ce cas ci : 
`2
3
5
7
11
13
17
19`