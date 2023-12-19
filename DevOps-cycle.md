### Le cycle DevOps

Le cycle devops est une approche de programmation en continuité qui compte envirions 7 grandes phrases : 

- __La planification__ : La phrase de planification à pour objectif de définir les besoins et exigence du projet. on va y définir les futur objectifs et fonctionnalité que l'on veut. (on peut aussi y décider des délais, budgets,..)
- __Le code__ : Une fois les objectifs et fonctionnalités décider, nous alors pouvoir commencer à programmer le tout. Cette programmation va fonctionner sur forme de versions sur un repository, comme par exemple GitHub et GitLab.
- __Le build__ : Une fois le code écrit, on va le rendre exécutable/utilisable. Cette étape peut être facilement automatisé avec par exemple un fichier _.yml_ dans GitHub qui va automatiquement rendre un exécutable.
- __Les tests__ : Une fois le code correctement construit, on va le tester pour être sur qu'avant de le déployer tout fonctionne sans erreurs. Cette étape peut être facilement automatisé avec par exemple un fichier _.yml_ dans GitHub qui va automatiquement exécuter des tests créer au préalable. En plus de ces tests sur le code, il faudra tout de même pas oublier de tester le code en son ensemble. On va aussi vérifier la qualité du code dans cette partie
- __Le déploiement & intégration__ : Une fois le code écrit et tester, on va pouvoir l'intégrer aux reste de l'application. Nous pourrons ensuite déployer la nouvelle version de l'applications chez le(s) client(s). Une bonne habitude à prendre en de déployer la nouvelle version de l'application dans un premier temps dans un environnement de test pour ensuite le déployer chez le client. Et un déploiement progressif est recommander pour minimiser les risques.
- __Exploitation (Operate)__ : La phase d'opération va mètre en surveillance l'application déployer pour faire remonter les soucis.  Nous allons pouvoir avoir des outils automatiser pour surveiller le tout et nous reporter les erreurs, ralentissement de l'application,..
- __Monitor__ : Une fois la nouvelle version de l'application déployer, nous allons recueillir les retours des clients sur leur expérience pour pouvoir ensuite recommencer un cycle DevOps qui va permettre de rajouter de nouvelles fonctionnalisées et modifier le programme pour correspondre aux exigence des clients.

Comme vous avez pu le voir le cycle DevOps à pour objectif d'assurer une intégration fluide et continue des développements logiciels, de la planification initiale jusqu'à l'amélioration continue basée sur les retours des utilisateurs. Il favorise la collaboration entre les équipes de développement, d'exploitation et de qualité, tout en automatisant autant que possible les différentes phases du processus.


### Bibliographie

- DevOps : définition, pratiques et avantages | NetApp. (s. d.). Intelligent data infrastructure for any workload | NetApp. https://www.netapp.com/fr/devops-solutions/what-is-devops/
- Dortch, M. (s. d.). 6 étapes de DevOps - Cloudreach. Cloudreach. https://cloudreach.com/fr/blog/6-etapes-de-devops/
- Simplilearn. (2021, 16 février). DevOps In 5 Minutes | What Is DevOps?| DevOps Explained | DevOps Tutorial For Beginners |Simplilearn [Vidéo]. YouTube. https://www.youtube.com/watch?v=Xrgk023l4lI
- ChatGPT. (s. d.). ChatGPT. https://chat.openai.com/share/1aeea77f-f21d-4a48-ad0e-a4b8fc0b76aa (voila le lien vers la conversation que j'ai eu avec lui, j'estime que le sujet est assez connu et basic pour qu'il me donne ne réponse fiable)