# Introduction
La partie du travail du côté client a été réalisée à l'aide du langage Angular, celui-ci étant un framework de Javascript. Ce framework fonctionnant sur base de composants, tous ceux utilisés sont décrits ci-dessous.

# Les composants
## Cartography
Ce composant permet d'afficher la carte avec le tracé du drone, ainsi qu'un affichage dynamique des données de vol.
Pour ce faire, la partie HTML est particulièrement simple, tout se passant du côté TypeScript.
- HTML
Le HTML se divise en 2 partie principales (les deux <div> au rang le plus haut). La première étant le "map-container", soit la section affichant la carte en tant que tel. La seconde, "airData", permet d'afficher les 6 données de vols dynamiques, affichées sur le côté droit du composant.
- TypeScript
La partie TypeScript est la plus conséquente du composant, celle-ci permet de gérer tous les changement que le composant peut subir (principalement la mise à jour des données dynamiques).

