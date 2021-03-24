### **_-US06 : Carte interactive (Géolocalisation) User Story Renaud_**


En tant qu’utilisateur je souhaite pouvoir chercher des photos en fonction de leurs localisations ou chercher où on était prise certaine photos et accéder aux photos ayant été prises proche de chez moi afin d’être au courant des espèces présentes dans les environs.

#### Description:

Cette fonctionnalité sert à afficher une carte sur la page d'accueil en dessous de la barre de recherche(filtre). Sur cette carte les utilisateurs pourrons voire les photos prises prés de chez eux ou utiliser le filtre pour ne voire où on été prise certaine photos particulière. Des points apparaîtrons sur la carte là où une image a été enregistré par un utilisateur en cliquant sur le point l'image s'ouvrira avec sa potentiel description.
La carte doit aussi à terme se trouver sur la page pour uploader des photos pour faciliter la géolocalisation des photos. Avant d'uploader sa photos l'utilisateur pourra cliquer sur la carte là ou il a prit la photo pour que les coordonnée soit enregistré. La coordonnées sélectionnée doit s'afficher sous la carte pour confirmer à l'utilisateur la coordonnée sélectionnée.

Pour la carte nous comptons utiliser la google map API qui permet d'intégrer une carte de google dans une application. Pour pouvoir interagir avec cette carte nous utiliserons la librairie Leaflet qui permet d'interagir avec la carte comme y mettre des repères par exemple.

Nous utiliserons le Get longitude by id_image et Get latitude by id_image pour afficher les repéres sur la carte lorsqu'un utilisateur appuie sur un repère un Get image by id_image est utilisé pour récupérer et afficher l'image.

L'enregistrement des coordonnées de l'image se feront pendant le post image.


<details>
<summary> Détail </summary>

_Prérequis :_ <br>

- base de donnée
- API
- Serveur backend opérationnelle
- le filtre est mise en place
- l'utilisateur doit pouvoir uploader une image
- inscription et connexion
 
_Critère d'acceptation :_ <br>
 
 - La carte apparait bien sur la page d'accueil
 - L'utilisateur peut interagir avec la carte
 - des points d'intérêts apparaissent bien sur la carte en fonction du filtre choisie où de la proximité.
 - en cliquant sur les points d'intérêts la photo est visible pour l'utilisateur
 - Les coordonnées d'affiche correctement après que l'utilisateur aient cliqué sur la carte lors de l'upload d'une photo
 - L'utilisateur peut retrouver la photo qu'il vient d'upload sur la carte de la page d'accueil
</details>

---
### US03 : Les filtres
## Critères d’acceptations
1.	Les filtres doivent être accessible par tous les utilisateurs à partir de la page image du site sous forme de formulaire. 
2.	Les filtres doivent comprendre une sélection de la date, de mots-clés/tags et une auto-complétions. 
3.	Un bouton doit permettre d’appliquer les filtres voulu.
4.	Une fois les filtres appliqués les images qui passent les filtres sont affiché sous la section du formulaire l’une à la suite de l’autre.
5.	Si aucune image ne correspond aux filtres indiqués un message visible (rouge) prévient l’utilisateur.
## Explication
Cette User Story permettra aux utilisateurs de pouvoir trouver plus facilement les images qui les intéressent. 
## Prérequis
1.	US01 : Accueil
2.	API
3.	Base de données
4.	Serveur Backend
## Maquettes

## API utilisés
-	API categories pour l’auto-complétions des tags.
-	API images pour aller chercher les images et les afficher.
-	API likes, coms et user pour afficher les infos avec les images.
## Erreurs 
-	Si le tag indiqué n’existe pas un message d’erreur prévient l’utilisateur
