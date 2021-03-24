L'api n'est pas encore disponible, ce qui est écrit ici sont des spéculation sur ce qui devrait être utile pour la conception de notre site web.  

##  API GET

### Get user by mail

L'api Get user by mail est conçue pour renvoyer toutes les informations d'un utilisateur en fonction de son mail, cela nous permettre par exemple de faire la fonction connexion car nous aurons besoin de vérifier le mot de passe en fonction de son mail.

L'url ressemblerait à 127.0.0.1:3000/user?mail=[mail]

### Get images 

l'api Get images permet de récupérer toutes les informations de toutes les images présentes sur la db, cela nous permettra de faire des test ainsi que d'autres api get en partant de celles ci comme point de départ


l'url ressemblerait à 127.0.0.1:3000/images

### GET images by id_image

Cette api nous permettra de récupérer toutes les informations sur une images en fonction de son id 

L'url ressemblerait à 127.0.0.1:3000/images?id=[id]

### GET images by categorie

Cette api nous permettra de faire le tri des images en fonction de leur catégorie d'appartenance (les tags seront ici des espèces d'animaux, ou le type d'animal)

L'url ressemblerait à 127.0.0.1:3000/images?tag=[categorie]

### GET latitude, longitude by id_images

La latitude et longitude seront stockées dans le même tableau que l'image, cependant, le get ici sera peut-être différent d'un get images by latitude, longitude en fonction de la manière dont on aura besoin de celles-ci pour l'affichage des points de coordonnées sur la carte.

leurs url respective seront: 127.0.0.1:3000/latitude?idImg=[id] et 127.0.0.1:3000/longitude?idImg=[id]

### GET likes, coms by id_image

Ici nous rassemblons les deux Get en un ensemble car ils ont la même fonction. Ils permettent l'affichage des likes ou des commentaires sur une image en fonction de son id.
 
Nous avons séparer ces deux fonction de la catégorie get images car nous pensons qu'il vaut mieux stocker les commentaires et les likes sur des tables différentes au tableau photo pour éviter de devoir faire une update sur le tableau à chaque commentaire ou chaque like.
chaque like et commentaire auront leur id ce qui nous permettra de pouvoir les supprimer ou de pouvoir les modifier facilement. 

Leurs url respective seront: 127.0.0.1:3000/like?idImg=[id] et 127.0.0.1:3000/com?idImg=[id]
 
### GET categorie 

Cette api nous permettra de récupérer toutes les noms de catégories disponible dans la base de donnée, cela nous permettra de pouvoir construire le filtre pour trier les images en fonction de leur catégorie. 

L'url ressemblerait à 127.0.0.1:3000/categorie

-------------------------------------

## API POST

### POST inscription

Cette api récupérera les informations du formulaire d'inscription c'est à dire nom, prénom, mail, mot de passe (et pour plus d'information on verra plus tard) et les stockera dans la base de donné.

L'url ressemblerait à 127.0.0.1:3000/inscription et devra recevoir en paramètre:
- nomUtilsateur
- prenomUtilsateur 
- mailUtilisateur 
- mdpUtilsateur
- et plus si nécéssaire

### POST image

Cette api nous permettra de stocker l'image dans la base de donnée ainsi que des informations complémentaire comme sa catégorie (espèce vivante ou type d'animal), ainsi que la longitude et la latitude de l'endroit ou à été pris la photo ou enfin l'id de l'utilisateur qui veut poster cette image

L'url ressemblerait à 127.0.0.1:3000/image et aura besoin de recevoir en paramètre:
- idUtilisateur
- [image] , la photo littérallement
- idCategorie, pour savoir dans quelle catégorie on doit la placer 
- Longitude 
- latitude

### POST categorie 

Cette api permettra aux utilisateurs de pouvoir envoyer des nouvelles catégories qui pourraient manquer dans notre application.
cette api devra être surveillé afin que le utilisateurs ne rentre pas n'importe quoi.  

L'url ressemblerait à 127.0.0.1:3000/image et aura besoin de recevoir en paramètre:
- tag ou nomCategorie, en fonction de son appellation dans la base de donnée 

-------------------------------------

## API DELETE

### DELETE image (à voir)

Un utilisateur pourrait vouloir supprimer une image 