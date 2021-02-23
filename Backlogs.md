# Utilisateur : 

### Admin :
Ces personnes sont les concepteurs du site web, ainsi que l'équipe de monitoring.<br>  
### Client : 
Cette personne est notre client, un fan de photos d'animaux.<br>
### Contributeur :
Ces personnes sont des utilisateurs qui sont inscrits sur notre site web et qui peuvent interagir avec celui-ci.<br>
### Visiteur :
Ces personnes sont des utilisateurs qui ne sont pas inscrits sur notre site web, mais qui peuvent accéder au site en lecture.<br> 

# USER STORIES :

### **_-US01: Accueil_**
En tant qu’utilisateur, je souhaite avoir accès à une page d’accueil afin de pouvoir comprendre le but du site et avoir un aperçu des fonctionnalités du site.

<details>
<summary> Détail </summary>

Cette page contiendra une page d’accueil et permettra aux contributeurs, ainsi qu’aux visiteurs d’accéder aux différents modules du site.

_Prérequis :_ <br>

- Aucun prérequis, début du projet.
 
_Critère d'acceptation :_ <br>

 - La page doit être clair et compréhensible facilement.
 - L'utilisateur doit pouvoir voire le nom et le logo du site.
 - L'utilisateur doit pouvoir cliquer sur un bouton le menant à la page de connexion/inscription
 - L'utilisateur doit pouvoir cliquer sur un bouton le menant à la page à propos
 - L'utilisateur doit pouvoir cliquer sur un bouton le menant à la page de contact
 - L'utilisateur doit pouvoir cliquer sur un bouton le menant à la page de son profil
 - (les différentes page viendront plus tard)
 - La carte sera introduit plus tard (dans une autre user stories)

![accueil](https://raw.githubusercontent.com/rebald/DEV-WEB-III-G12/main/accueil%20web3.png)
</details>

---

### **_-US02: Intégrer une image_**

En tant que contributeur, je souhaite pouvoir poster une image sur le site web afin de pouvoir partager mon image avec d’autres utilisateurs.

<details>
<summary> Détail </summary>

Cette page contiendra un formulaire permettant de télécharger une image sur le site grâce à un input file, lui mettre une description avec un input texte, une date avec un input date, une localisation avec deux inputs textes et des tags pour les animaux présents dans la photos.

_Prérequis :_ <br>

- base de donnée
- page d’accueil
- API
 
_Critère d'acceptation :_ <br>

 - Le contributeur doit pouvoir déposer sur le site une image
 - Le contributeur doit pouvoir mettre une description à l'image
 - Le contributeur doit pouvoir mettre une date à l'image
 - Le contributeur doit pouvoir mettre des tags à l'image
 - Le contributeur doit pouvoir mettre une localisation (latitude, longitude)à l'image




</details>

---

### **_-US03: Filtre_**

En tant qu’utilisateur, je souhaite pouvoir sélectionner des images en fonction de critères spécifiques. 

<details>
<summary> Détail </summary>
Cette fonctionnalité permettra aux utilisateurs de filtrer les images en fonction de différents critères.  

_Prérequis :_ <br>

- base de donnée
- API
- serveur backend opérationnel
 
_Critère d'acceptation :_ <br>

 - L'utilisateur doit pouvoir choisir des mots-clés 
 - L'utilisateur doit pouvoir sélectionner un date particulière
 - L'utilisateur doit avoir un auto-complétions

</details>

---

### **_-US04: Inscription_**

En tant que contributeur, je souhaite avoir accès à un formulaire afin de pouvoir créer mon compte et d’avoir accès aux différentes fonctionnalités du site web.

<details>
<summary> Détail </summary>

Cette fonctionnalité sera accessible via un bouton Inscription, ce bouton nous redirigera vers une page d’inscription sur laquelle un formulaire d’inscription sera présent. 
 

_Prérequis :_ <br>

- base de donnée
- API
- Serveur Backend opérationnelle
 
_Critère d'acceptation :_ <br>

 - Formulaire opérationnelle
 - L'utilisateur doit pouvoir remplir le formulaire et le soumettre
 - Le serveur doit recevoir le formulaire d'inscription soumis

</details>

---

### **_-US05.1: Connexion_**

En tant que contributeur je souhaite pouvoir me connecter à mon compte sur le site, afin d'avoir accès à toutes les fonctionnalités de celle-ci.

<details>
<summary> Détail </summary>

_Prérequis :_ <br>

- base de donnée 
- API
- Inscription de l'utilisateur dans la DB
- Serveur backend opérationnelle
 
_Critère d'acceptation :_ <br>

 - Le contributeur  peut accéder a son compte quand il appuie sur le bouton
 - Le contributeur arrive bien sur son profil 

</details>

---

### **_-US05.2: Déconnexion**

En tant que contributeur je souhaite pouvoir me déconnecter afin d’arrêter la connexion avec le site.

<details>
<summary> Détail </summary>

cette fonctionnalité sera représenté par un bouton de déconnexion qui effectuera la déconnexion. 

_Prérequis :_ <br>

- base de donnée
- API
- Serveur backend opérationnelle
- Utilisateur inscrit dans la DB
 
_Critère d'acceptation :_ <br>

 - L'utilisateur coupe l'accès à sa compte en appuyant sur le bouton
 - L'utilisateur est renvoyé sur la page d'accueil

</details>

---

### **_-US06 : Carte interactive (Géolocalisation)_**

En tant qu’utilisateur je souhaite pouvoir chercher des photos en fonction de leurs localisations et accéder aux photos ayant été prises proche de chez moi afin d’être au courant des espèces présentes dans les environs.

<details>
<summary> Détail </summary>

_Prérequis :_ <br>

- base de donnée
- API
- Serveur backend opérationnelle
 
_Critère d'acceptation :_ <br>
 
 - La carte apparait bien sur la page d'accueil
 - L'utilisateur peut interagir avec la carte

</details>

---

### **_-US07 : Like _**

En tant que contributeur je souhaite pouvoir aimer les photos que j’apprécie, afin de récompenser son auteur.

<details>
<summary> Détail </summary>

_Prérequis :_ <br>

- base de donnée
- API
- 
 
_Critère d'acceptation :_ <br>

</details>

---

### **_-US08 : commentaire_**

En tant que contributeur, je souhaite pouvoir réagir à une image postés par une autre membre afin de lui montrer mon ressenti vis à vis de son travail.  

<details>
<summary> Détail </summary>

_Prérequis :_ <br>

- base de donnée
- API
- 
 
_Critère d'acceptation :_ <br>

</details>

---

US00??? : téléchargement image (aspect securité)
 empêcher un client de télécharger des images ne lui appartenant pas. 

US00??? : retirer une image (signalement de l’image, pour non-respect des règles morales et éthique).

US00??? : Mon profil

En tant qu'utilisateur je souhaite pouvoir voir/modifier mon profil afin de pouvoir éditer des informations à mon propos. 

US00??? Mon profil (photo)
En tant que contributeur je souhaite pouvoir voir une galerie des images que j’ai déjà postées afin de me remémorer les images que j’ai déjà partagé sur le site.


US00??? : Nous contacter

En tant qu’utilisateur je souhaite pouvoir communiquer avec le service d’admin afin de leur communiquer un problème que je rencontre.

En tant qu’admin je souhaite pouvoir recevoir un retour des utilisateurs afin de pouvoir améliorer leur expérience. 
