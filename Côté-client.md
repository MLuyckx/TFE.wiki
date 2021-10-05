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
