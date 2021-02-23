# MySql
Tout d’abord, MySQL est un système de gestion de base de données relationnelles. Nous avions besoin du relationnel pour la structure de notre base de données. En effet, Nous avons besoin de faire des liens entre nos tables pour lier les utilisateurs et les images qu'ils postent ainsi que les réactions(like,...).

De plus, Node.js possède des packages qui permettent d'utiliser facilement MySQL dans l'API. Il était facile d'utiliser MySQL lors de la conception de l'API, mais également dans nos tests unitaires sur le backend.

Nous aurions pu utiliser d'autre base de données comme LiteSQL qui est plus légère a utiliser et que se soit en terme de ressource ou de management et qui est directement intégré à l'application et non à un serveur (pas de relation client-serveur) mais nous estimons que cela ne serait pas suffisant car nous devons stocker des images qui sont plus volumineuse que des données "normale" et cela pourraient ralentir notre application.