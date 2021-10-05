# Introduction
La partie du travail du côté client a été réalisée à l'aide du langage Angular, celui-ci étant un framework de Javascript. Ce framework fonctionnant sur base de composants, tous ceux utilisés sont décrits ci-dessous.

# Les composants

## Cartography
Ce composant permet d'afficher la carte avec le tracé du drone, ainsi qu'un affichage dynamique des données de vol.
Pour ce faire, la partie HTML est particulièrement simple, tout se passant du côté TypeScript.
### HTML
Le HTML se divise en 2 partie principales (les deux <div> au rang le plus haut). La première étant le "map-container", soit la section affichant la carte en tant que tel. La seconde, "airData", permet d'afficher les 6 données de vols dynamiques, affichées sur le côté droit du composant.
### TypeScript
La partie TypeScript est la plus conséquente du composant, celle-ci permet de gérer tous les changement que le composant peut subir (principalement la mise à jour des données dynamiques).
- onPointerMoveAndClick()  
Cette fonction permet, lorsque le pointeur de la souris bouge sur la carte (ou si l'on clique sur la carte, le clic étant utilisé surtout sur mobile), de mettre à jours les valeurs dynamiques selon la position du drone sélectionnée la plus proche ("getClosestFeatureToCoordinate" permettant de sélectionner le segment le plus proche du pointeur).  
Chaque segment dessiné sur la carte ayant comme attribut les valeurs du drone au moment T, ces valeurs sont assignées à l'élément retourné par "getClosestFeatureToCoordinate". La majorité des valeurs se mettent simplement à jour, mais les axes de rotation du drone et de la caméra effectuent, eux, une rotation en fonction de la valeur d'amplitude retourné.
- changeHourFormat()  
Cette fonction prenant en paramètre l'heure exacte à un moment T en format "hh:mm:ss AM/PM", permet de transformer ce format vers un format 'européen'  de type XXhXXmXXs en 24h.
- changeFlightTimeFormat()  
Cette fonction prend en paramètres le temps de vol du drone en secondes, et retourne le temps de vol du drone en format "XXmXXs".
- changeHeightFormat()  
Cette fonction permet de passer du pied au mètre (ft -> m, 1ft = 0,3048m)
- drawClosestPoint()  
Cette fonction permet de dessiner sur la carte un point rouge indiquant à quel point du traçé les données de vol affichées correspondent.
- drawAircraftGps()  
Cette fonction permet de dessiner sur la carte le tracé du drone sur base des informations contenues dans "dataJson" (mis à jour avec "ngOnChanges()").
Pour ce faire, après avoir récupéré les coordonnées du point au temps T et au temps T+1, le programme n'a plus qu'à tracer une droite entre ces 2 points, jusqu'à ce qu'il n'y ait plus de points dans "dataJson". Le segment ainsi dessiné s'affiche sur la carte en format "featureLine", auquel on donne comme propriété les différentes données de vol.
- ngOnChange()  
Cette fonction se met à jour dès que le composant se met à jour, ou quand il est initialisé pour la première fois. C'est donc là que sont récupérées les données de vol en base de données, celle-ci étant stockées dans la variable "dataJson".

## Footer
Ce composant se retrouve sur chacune des pages du site, et permet d'avoir des informations/ des actions disponibles à n'importe quel moment de la navigation.
### HTML
Le HTML du footer possède un lien vers son site internet, un bouton de déconnexion ainsi que le bouton d'administration (dans le cas où l'utilisateur connecté a accès à cette feature).  
Ce bouton d'administration permet d'afficher un modal reprenant l'ensemble des utilisateurs avec leurs différents autorisations. Un champ permet de les modifier afin de donner/retirer certains droits à certains utilisateurs.
### TypeScript
- @HostListener onDocumentClick()  
Cette fonction permet de faire disparaître le modal si celui-ci est affiché, en cliquant n'importe où hors du cadre de celui-ci.
- logout()  
Cette fonction permet de se déconnecter de Google OAuth (les infos de connection étant stockées dans les cookies, il n'y a qu'à supprimer les cookies concernés).
- updateDroits()  
Cette fonction permet de mettre à jour les droits d'un utilisateur.  
Dans un premier temps, la fonction vérifie d'abord si l'adresse mail est écrit dans un format correct, et regarde ensuite si l'utilisateur existe déjà. Si c'est le cas, il modifie ses droits avec les nouveaux au sein de la base de données. Autrement, il crée un nouvel utilisateur qui possède les droits sélectionnées.
- changeUser()  
Cette fonction permet de préremplir les nouveaux choix des droits en fonction des droits actuels de la personne sur qui l'utilisateur vient de cliquer.
- getDroits()  
Cette fonction permet donner accès aux features disponibles en fonction des droits de la personne.
- loadDroitsPersons()  
Cette fonction permet d'afficher correctement les droits des utilisateurs. Sur les 3 types de droits possibles (isDispatch, isAdmin, isSuperAdmin), La case correspondant sera cochée (annotée d'un X) si le droit est déjà conféré à l'utilisateur.

## Header
Ce composant se retrouve sur chacune des pages du site, et permet d'avoir des informations/ des actions disponibles à n'importe quel moment de la navigation.
### HTML
Le HTML de cette page est très simple. Il est composé de deux images (les "stripes" des pompiers), pour lesquelles, si l'utilisateur clique dessus, celui-ci est amené à la page d'accueil, ainsi que du titre du site web (ZSBW - Drone).
### TypeScript
Ce composant ne possède aucune fonction dans ce TypeScript.

## Home
Ce composant permet d'afficher la page d'accueil. Celle ci est séparée en deux redirection, la première étant vers la page "En direct" (au sein du composant LiveStream), et la seconde vers la page "Replays" (au sein du composant Replays).
### HTML
Le HTML de cette page se compose de deux section, pour lesquelles, si l'utilisateur clique dessus, celui-ci sera redirigé vers une autre page
### TypeScript
- moveToLive()  
Cette fonction permet à l'utilisateur d'être redirigé vers la page de retransmission en direct s'il posède les droits.
- moveToInters()  
Cette fonction permet à l'utilisateur d'être redirigé vers la page de synthétisation des interventions s'il posède les droits.
- getDroits()  
Même fonction que dans le composant "Footer".

## LiveStream
Ce composant permet d'afficher la retransmission en direct
### HTML
Les 5 premières lignes de ce fichiers sont simplement des imports pour le lecteur vidéo.  
Ensuite, une première section est présente, celle-ci ne s'affichant que lorsqu'une retransmission en direct est présente. Le lecteur chargeant indéfiniment si aucun flux n'est disponible, cette barre de notification permet rapidement de savoir si cela vaut la peine d'attendre que le lecteur charge.  
Suite à cela, c'est le lecteur vidéo qui est présent au sein de la balise "contenu". Ce lecteur vidéo utilise VideoJS pour fonctionner.  
Après, nous avons le bouton permettant de changer la qualité de la vidéo (Haute qualité ou basse qualité).  
Enfin, c'est le bouton permettant d'ouvrir le composant "secureLink" qui est présent.  
### TypeScript
- setToLive()  
Cette fonction permet de charger le lecteur vidéo avec le flux du live provenant du serveur.
- changeQuality()  
Cette fonction permet de modifier la qualité de la vidéo en direct, en passant de haute qualité à basse qualité ou inversement.
- updateFlux()  
Cette fonction, appelée toutes les 10 secondes, permet de vérifier si un flux est disponible en direct ou pas. Si c'est le cas, une section d'affiche en haut de la page pour prévenir l'utilisateur qu'une vidéo est disponible en direct.
- getDroits()  
Même fonction que dans le composant "Footer".

