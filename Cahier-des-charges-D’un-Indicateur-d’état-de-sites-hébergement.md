# Cahier des charges "D'un indicateur d'état de sites/hébergement".

## introduction
Géraldine Durand, une développeuse web full stack travaillant en freelance depuis plus de 10 ans me contacte pour développer un outil visant à centraliser la surveillance et la gestion des sites web de ses clients.

## contexte
Dans le cadre de son métier, Géraldine Durand travaille avec de nombreuses petites entreprises. Elles lui demandent de développer et d'héberger de nombreux petits sites, des serveurs dédiés, des VPN et d'autres types d'infrastructures. De plus, de temps en temps, elle est chargée de la maintenance de ces éléments. Malheureusement, la maintenance de ces nombreux sites lui demande beaucoup de temps. C'est pourquoi elle souhaiterait simplifier sa tâche en disposant d'un outil qui lui permette de garantir le bon fonctionnement de ceux-ci.

## Profil de l’utilisatrice
L'application demandée à développer sera utilisée par son demandeur, Géraldine Durand. Elle est une développeuse web full stack et travaille en freelance.

## objectif
Programmer un outil qui permet à la cliente d'observer de manière plus efficace l'état de fonctionnement des sites dont elle doit assurer l'hébergement. Le tout doit avoir un Dashboard avec tous les hébergement et leur états de fonctionnement. En plus de cela on doit pouvoir avoir plus d’information à propos de ceux-ci avec le terminal de commande.

## contraintes
Le client impose le développement en Python et doit contenir un Dashboard résument les informations et une autre partie en ligne de commande pour avoir plus d’informations. L'affichage doit trouver un équilibre entre la lisibilité et l'exhaustivité des informations, l'avis du client sera sollicité tout au long du projet pour répondre à ces critères.

## fonctionnalité
1.   Le Dashboard de surveillance.

Descriptions : Le client a besoin d'un tableau de bord (Dashboard) qui affiche l'ensemble des hébergements en un seul coup d'œil, pour cela en cas de bon fonctionnement les informations/statistiques du site seront en verte, en orange en càs de ralentissement et en rouge si la statistique montre que le site/serveur est inutilisable. 

Priorité : moyenne (mais objectif final)

2.   commande an ligne de commande

Descriptions : Le programme aura aussi des mini scripts python à coter que l'on pourra lancer séparément pour : 
-  Ajouter des nouveaux site/serveurs. (avec en paramètre l'IP pour accéder au site/serveur, le type qu'il faut surveiller (site/serveur) pour afficher les bonnes choses sur le collones,le script supplémentaire pour faire des analyse personnaliser)
-  supprimer des site/serveurs. (avec en paramètre l'IP du site/serveur qu'il faut supprimer du dashboard)
-  modifier l'analyse des site/serveurs. (avec en paramètre l'IP du serveur/site qu'il faut modifier, le nouveau script qu'il faut utiliser)

Priorité : moyenne

3.   Les indicateur de performance

Descriptions : Les indicateurs de performance sur le Dashboard sont multiples et comprennent au minimum : le résultat de la requête HTTP vers le site avec son éventuelles erreurs ainsi que la connectivité IP des différents serveurs. Il y aura des colonnes qui seront spécifiques au type de chose que l'on surveille : site et serveurs . Une dernière colonne sera réserver à l'affichage du retour du script privé que chaque site/serveur peut avoir pour surveiller une spécificité personnelle de celle-ci.

Priorité : élevé 

4.   Interface en ligne de commande 

Descriptions : Le client souhaite avoir la possibilité d'effectuer des investigations plus approfondies sur un site/hébergements  en particulier, en utilisant la ligne de commande et l'IP du site/hébergent pour obtenir des informations plus détaillées sur l'état de ses services. Les informations supplémentaires grâce à la ligne de commande devront inclure : les ports ouverts sur le serveur et le temps de chargement de la page d'accueil du site.

Priorité : élevé 

5.   Configuration personnalisé 

Descriptions : Chaque site développé par le client peut avoir des besoins différents, c'est pourquoi il doit être possible de configurer des tests personnalisés pour chacun d'entre eux. ceux ci se font par un script python externe qui peut se lancer et renvoyer le résultat que l'on affiche (dans le dashboard avec une colonne supplémentaire appelé "perso")

Priorité : moyenne 

6.   L’historique 

Descriptions : Le client demande que toutes les données de performances et de disponibilité soient sauvegardées sur un serveur. Cette sauvegarde sera sur un fichier texte par site/serveur que nous devons surveiller, leurs nom sera "log_NOM DU SITE".

Priorité : moyenne 

7.   Système de notifications

Descriptions : En cas de problèmes, un système de notification doit être mis en place pour assurer une réactivité rapide. À la demande du client, ce système peut être désactivé le week-end ou éventuellement la nuit. Cependant, les notifications doivent être en attente et être reçues dès la réactivation du système. Les types de notification pouvant être reçus sont soit par e-mail ou par SMS pour les situations d'urgence les plus graves.

Priorité : faible 

## gestion de projet
Le projet se déroulera sur 7 semaines, s'étendant jusqu'à la seconde moitié du mois de décembre. 
Il sera entièrement développé par Gaëtan Carbonnelle sous forme de sprints d'une semaines allant du lundi matin au vendredi soir, avec des points d'avancement réguliers avec le client tous les lundi après midi. (6/11, 13/11, 20/11, 27/11, 04/12, 11/12, 18/12) 
La facturation sera basée sur le nombre d'heures effectuées par Gaëtan Carbonnelle, payer 13,5€ par heure. Le payement sera effectuer en 2 étapes, une à la moitie du Project et un deuxième à sa fin.
Une estimation du montant total est de 3 969€ en travaillant 42h par semaine sur 7 semaines.

## Validation du Project
Pour la validation du projet jusqu'à son produit final, il est essentiel que toutes les fonctionnalités mentionnées précédemment soient intégrées. De plus, l'ajout de nouvelles fonctionnalités plus petites est envisageable, mais il doit être effectué de manière réfléchie pour éviter une surcharge du travail au programmeur ou des dépassements de budget au client.


## la MVP
La MVP (Minimum Viable Product) qui sera rendue le 13/11/2023 comprendra un script Python à exécuter en ligne de commande. Ce script aura pour but d'afficher les informations de surveillance pour un site défini au préalable dans le script.