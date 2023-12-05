Voila le lien vers le programme et l'excel: [ici](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/tree/571f1c724001ea60b3e5b735f6c37fd441dff5f7/TP9)



Les modification dans le code suite à vos commentaires:
- Les modification que j'ai apporter au TP7.
- j'ai changer les test pour is_adjacent_to qui à été changer au TP7.
- j'ai rajouter le test dans __eq__ qui dit que 1/2 est égal 2/4.
- j'ai fait en sorte que j'ai un coverage de 100% sur la class Fraction. (même si cela ne veut pas dire que toutes les possibilités des tests on été trouvé)


Explication du test coverage: 

Le test coverage permet d'analyser quelle quantité de code a été tester par nos tests. Ce pourcentage peut être vu par fichier, mais attention un test coverage de 100% ne veut pas dire que le code est correctement testé et qu'il est juste. En effet cela veut juste dire que le code est exécuté au moins une fois. Par exemple pour le cas d'une boucle "for" ou d'une méthode, on ne pourrait peut-être pas avoir tester toutes les possibilité et donc notre code pourrait ne pas être juste dans ces càs là.

Dans mon càs j'ai un test coverage de 73% du fichier "programation_par_contrat_et_défensive" qui contient la classe Fraction. Les 27% restant sont la partie du programme qui est dans le "if _main_" qui s'exécute seulement si on lance spécifiquement le fichier lui-même. je peux savoir cela grâce à la ligne verte et rouge à droite de mon code. (vert = exécuter au moins une fois, rouge = jamais exécuter)




Gaetan Carbonnelle