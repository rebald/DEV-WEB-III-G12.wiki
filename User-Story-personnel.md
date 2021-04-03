### **_-US04: Inscription User Story Maxime_** 

En tant que contributeur, je souhaite avoir accès à un formulaire afin de pouvoir créer mon compte et d’avoir accès aux différentes fonctionnalités du site web.

#### Description:

Cette fonctionnalité sera accessible via un bouton Inscription, ce bouton nous redirigera vers une page d’inscription sur laquelle un formulaire d’inscription sera présent. dans ce formulaire d'inscription, l'utilisateur devra rentrer des information personnelle comme son nom/prénom et devra fournir son adresse mail ainsi qu'un mot de passe (il se peut que plus d'information soit demandé, l'update sera fais prochainement ^^).
lorsque l'utilisateur rentre ses informations, le mail doit être vérifier pour voir s'il est écrit dans un format correcte, le mot de passe doit être écrit deux fois pour faire une double vérification, et l'adresse mail ne doit pas déjà se trouver dans la base de donnée 

cette fonctionnalité ira de pair avec l'api [inscription](https://github.com/rebald/DEV-WEB-III-G12/wiki/API#post-inscription) qui permettra de stocker les informations contenu dans le formulaire dans la base de donnée 

<details>
<summary> Détail </summary>

_Prérequis :_ <br>

- base de donnée
- API
- Serveur Backend opérationnelle
 
_Critère d'acceptation :_ <br>

 - Formulaire opérationnelle
 - L'utilisateur doit pouvoir remplir le formulaire et le soumettre
 - Le serveur doit recevoir le formulaire d'inscription soumis
 - Double vérification au niveau du mot de passe
 - Vérification que le mail existe déjà dans la base de donnée, si il existe déjà affichage d'un message d'erreur spécifiant que le mail est déjà 
   utilisé 
 - Si le formulaire n'est pas rempli l'utilisateur ne peut pas l'envoyer
 

maquettes:

![inscription](https://trello-attachments.s3.amazonaws.com/60350f91c7039512d60400de/800x600/3cb98b2853f9f7b79c1064058cf8992a/inscription_.png)

</details>


---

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

### **_-US03: Filtres User Story Séverin_** 

En tant qu’utilisateur , je souhaite avoir accès à une sélection de filtres afin de pouvoir accéder aux images qui m'interessent sur le site.

#### Description:

Cette fonctionnalité sera accessible via la barre de navigation en cliquant sur "Filtres". On sera rediriger vers une page contenant un une section ayant les différents filtres puis, en dessous, les images correspondantes au filtre indiquer. La section des filtres contiendra un bouton ayant 2 états (Plus récents/Plus vieux), une selection (depuis toujours/an dernier/mois dernier), trois listes défilantes contenant les tags et "aucun" permettant à l'utilisateur de chercher des images ayants soit tous les tags sélectionné soit des images contenants au moins un des tags mentionnés(-> bouton ET/OU), un input de texte pour le nom de la personne qui a pris la photo et enfin un bouton pour appliquer les filtres.
Les filtres qui sont appliqués de base sont Plus récents / depuis toujours / aucun tags / OU / aucun.

Cette fonctionnalité ira de pair avec l'api [image](https://github.com/rebald/DEV-WEB-III-G12/wiki/API#get-images) qui permettra d'accéder aux images de la base de donnée.

<details>
<summary> Détail </summary>

_Prérequis :_ <br>

- base de donnée
- API
- Serveur Backend opérationnelle
 
_Critère d'acceptation :_ <br>

 - Les filtres doivent être accessible par tous les utilisateurs à partir de la page image du site sous forme de formulaire.
 - Tous les filtres sont présents et fonctionnes.
 - Un bouton doit permettre d’appliquer les filtres voulu.
 - Une fois les filtres appliqués les images qui passent les filtres sont affiché sous la section du formulaire l’une à la suite de l’autre.
 - Si aucune image ne correspond aux filtres indiqués un message visible (rouge) prévient l’utilisateur. 
 

maquettes:


</details>

---

# US02 : Intégrer une image ( Parfondry Mickael)

## Description

En tant que contributeur, je souhaite pouvoir poster une image sur le site web afin de pouvoir partager mon image avec d’autres utilisateurs.

description: 

Cette page contiendra un formulaire permettant de télécharger une image sur le site grâce à un input file, lui mettre une description avec un input texte, une date avec un input date, une localisation avec deux inputs textes et des tags pour les animaux présents dans la photos.

Nous utiliserons post image pour pouvoir ajouter la photo de l'utilisateur. Celle-ci sera lié dans la db à son profil. 

## Prérequis

* Base de donnée opérationnelle.
* Page d’accueil (US01).
* API permettant de récupérer les images postés et de les ajoutés à la db. 

## Critères d'acceptation 

* Le contributeur doit pouvoir déposer sur le site une image.
* Le contributeur doit pouvoir mettre une description à l'image.
* Le contributeur doit pouvoir mettre une date à l'image.
* Le contributeur doit pouvoir mettre des tags à l'image.
* Le contributeur doit pouvoir mettre une localisation (latitude, longitude) à l'image.
* La base de donnée doit enregistrer les images postés par l'utilisateur.