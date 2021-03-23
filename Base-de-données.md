# MySql
Tout d’abord, MySQL est un système de gestion de base de données relationnelles. Nous avions besoin du relationnel pour la structure de notre base de données. En effet, Nous avons besoin de faire des liens entre nos tables pour lier les utilisateurs et les images qu'ils postent ainsi que les réactions(like,...).

De plus, Node.js possède des packages qui permettent d'utiliser facilement MySQL avec une API. 

Nous aurions pu utiliser d'autre base de données comme LiteSQL qui est plus légère a utiliser que  ce soit en terme de ressource ou de management et qui est directement intégré à l'application et non à un serveur (pas de relation client-serveur) mais nous estimons que cela ne serait pas suffisant car nous devons stocker des images qui sont plus volumineuse que des données "normale" et nous estimons aussi que cela pourraient ralentir notre application.

Comme indiqué plus haut, il existe aussi des bases de données non relationnel souvent appelé NoSQL comme MongoDB. Les données y sont enregistré sous forme d'une paire clé-document, les documents correspondant aux données enregistrées sous certains langage comme le JSON. La base de donnée n'ayant pas une structure aussi strict que celle d'une base de donnée relationnel cela la rend plus flexible au changement.

Nous avons aussi pensé à PostgreSQL qui est reconnu pour être meilleur que sql dans bien des aspects 


