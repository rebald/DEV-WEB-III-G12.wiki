# Angular
Nous avons choisi AngularCLI comme choix front-end de la partie web car il fournit des pages réactives, performantes et monopage. De plus, AngularCLI utilise comme module "nodeJS" qui est très performant, elle permet non seulement d'intégrer facilement du code via la ligne de commande, mais aussi d'implémenter des outils pour le testing comme les tests unitaires.

Par ailleurs, Angular utilise du typescript qui est un gros "plus" à javascript. En plus de possède toutes les fonctionnalités du javascript (on se retrouve déjà dans un environnement connu), il s'agit également d'un langage de programmation orienté objet, elle fonctionne aussi bien côté client que côté serveur.

Le support d'outils que nous offre TypeScript avec l'autocomplétions, la vérification de type et la documentation source est aussi très utile.

Nous avons choisis de travailler avec Angular mais nous aurions pu travailler avec d'autre technologie comme React ou Vue qui utilise aussi du JS mais nous avions envie de faire de l'Angular pour ce projet.

## Comparatif 

<table>
<thead>
<tr>
<td><b>Solution </b></td>
<td><b>Avantage</b></td>
<td><b>Inconvénient</b></td>
</tr>
</thead>

<tbody>
<tr>
<td>A. Angular</td>
<td> 
*  - Un framework complet avec une architecture élégante
*  - Une documentation très étoffée qui permet aux développeurs de trouver toutes les informations nécessaires rapidement
*  - Une grande communauté, qui permet toujours de pouvoir poser des questions en cas de blocage
*  - Des améliorations constantes et régulières (compilation inférieure à 3 secondes pour Angular 5)
*  - L’association bidirectionnelle de données, qui répercute les effets de chaque modification mineure des données, supprime le besoin de synchronisation 
*    supplémentaire des données de la vue et du modèle, et minimise les risques d’erreurs
*  - Modèle MVVM (Model – View- View Model), qui permet aux développeurs de travailler séparément sur la même section d’application en utilisant le même 
*    ensemble de données
*  - Un moteur de DI (injection de dépendances)
*  - Les avantages du TypeScript : vérification statique et opérationnelle de la saisie, fonctions de saisie très performantes

<td>
 - Lourdeur du langage, complexité de la syntaxe
 - Spécificités du TypeScript, qui a une courbe d’apprentissage difficile
 - L’impossibilité de changer de framework en cours de route : une application doit être développée en Angular du début à la fin
 - Problèmes de migration d’une version à une autre. Les montées en version sont particulièrement difficiles (bien que Angular 4, 5 et 6 soient désormais 
   rétro-compatibles)
</td>

</tr>
<tr>
<td>B. React</td>

<td>
 - Beaucoup plus facile à apprendre qu’Angular. React exige de bien revoir ses bases en HTML et ne réclame pas de syntaxe complexe comme l’apprentissage 
   du TypeScript
 - Malgré cela, React est centré sur JavaScript en encapsulant le HTML dans JS. Angular est plus centré sur HTML, qui est moins robuste
 - Flexibilité et responsiveness (intégration très rapide pour mobile via React Native)
 - Une véritable boîte à outils offrant un très large choix aux développeurs
   100% Open Source, beaucoup d’améliorations et de contributions régulières de la communauté des développeurs
 - Réduction du nombre d’opérations sur le DOM (Document Object Model), optimisation et accélération du processus de mises à jour (très utile pour les 
   grosses bases de données)
</td>

<td> 
 - Très peu de documentation officielle
 - Pas de moteur pour injection de dépendances
 - Malgré la légèreté de la syntaxe, React requiert une connaissance approfondie pour intégrer l’interface utilisateur au framework MVC.
</td>

</tr>
<tr>
<td>C. Vue</td>
<td>
 - HTML optimisé. Vue.js a de nombreuses caractéristiques similaires avec Angular et cela peut aider à optimiser la gestion des blocs HTML avec une 
  utilisation de différents composants.
 - Documentation détaillée
 - Adaptabilité. Il fournit une période de transition rapide d’un autre framework à Vue.js, en raison de la similitude avec Angular et React en termes de 
   conception et d’architecture.
 - Intégration impressionnante
 - Grande échelle. Vue.js peut aider à développer de très grands gabarits réutilisables qui peuvent être réalisés sans temps supplémentaire
 - Petite taille. Vue.js peut peser environ 30Ko en gardant sa vitesse et sa flexibilité qui permet d’atteindre de bien meilleures performances par 
   rapport aux autres frameworks.
 - Ne nécessite aucune connaissance supplémentaire : HTML et JavaScript feront le travail.
</td>
<td>
 - Manque de ressources
 - Il peut y avoir des problèmes d’intégration dans d’énormes projets
 - Antécédents chinois. Dans la mesure où Vue.js a un peu d’historiques chinois, beaucoup d’éléments et de descriptions sont encore en chinois, 
   néanmoins, de plus en plus de matériaux sont traduits en anglais.
 - Étant donné que Vue est relativement plus récent, il n’y a pas autant de développeurs qui ont beaucoup d’expérience avec ce framework. Les mises à 
   jour fréquentes obligent les développeurs à réapprendre.
 - Vue dispose de moins de plugins que React ou Angular. Vue n’a pas beaucoup de plugins communs sur lesquels s’appuient de nombreux développeurs.
</td>


</tbody>
</table>


# Bootstrap
Nous avons choisi Bootstrap pour le responsive du site car il propose une solution facile d'utilisation. De plus, il est accompagné de nombreux styles étant donné que le css n'est pas notre fort. Bootstrap est aussi un framework avec une très grande notoriété, il a donc beaucoup de documentation.

Il existe d'autre outil comme Bulma qui permet aussi de faciliter le faite de faire du design pour notre site mais nous avons décidé d'utiliser Bootstrap qui est le plus populaire et qui était aussi mis en avant durant nos cours.