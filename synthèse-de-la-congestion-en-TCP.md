## Qu'est ce que la congestion d'un réseau ?

La congestion d'un réseau se dissigne une détérioration d'un réseau sur sa rapidité à faire passer des paquets et à les amener à sa destination. La détérioration du réseau peut se signaler sur la perte de paquet réseau ou encore de ralentissement dans le transmission du à un encombrement/surcharge du trafic. Ces soucis peuvent arriver du à une bande passante trop petite pour le nombre d'utilisateur, des routeurs trop lent par rapport à la quantité de paquet qu'il doit router,..

Pour résoudre ce soucis, de nombreux protocoles on mis des choses en place pour évité ces soucis et toujours communiquer en toute fluidité sur le réseau. Pour montrer cela nous allons analyser le protocole TCP et ses différentes façons d'éviter la congestion.

## TCP et la congestion d'un réseau

Comme dit plus haut, le protocole TCP à mis en place de nombreux façon d'éviter la congestion sur en réseau. Nous allons ici passer en revue le _X__ logique qui sont mis en place par TCP : 

slow
   start, congestion avoidance, fast retransmit, and fast recovery
 