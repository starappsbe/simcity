# Mini SimCity 3D

Un petit jeu de construction de ville en 3D, à jouer dans le navigateur.

**[▶ Jouer en ligne](https://starappsbe.github.io/simcity/)**

## Comment jouer

Vous commencez avec 5 000 $ et une petite ville, sur une grille de 16 × 16 cases. Choisissez un outil en bas de l'écran, puis cliquez sur une case.

| Outil | Coût | Effet |
| --- | --- | --- |
| 🛣️ Route | 50 $ | Accueille des voitures et des piétons |
| 🏠 Maison | 200 $ | +10 habitants |
| 🏢 Immeuble | 500 $ | +50 habitants |
| 🌳 Parc | 100 $ | Décoratif |
| 🚜 Détruire | 20 $ | Libère la case, sans remboursement |

Toutes les 5 secondes, les impôts rapportent 0,50 $ par habitant.

### Contrôles

- **Clic gauche** : construire ou détruire
- **Clic droit + glisser** : tourner la caméra
- **Molette** : zoomer ou dézoomer

### Sauvegarde

La ville est sauvegardée automatiquement dans votre navigateur. Elle n'est pas partagée entre navigateurs ou appareils, et disparaît si vous effacez les données du site. Le bouton **🔄 Nouvelle ville** permet de recommencer.

### Partage

Le bouton **🔗 Partager** copie un lien vers votre ville telle qu'elle est à cet instant. Ceux qui l'ouvrent peuvent la regarder, mais pas la modifier, et leur propre ville est conservée. La ville est contenue dans le lien lui-même : si vous la changez ensuite, partagez un nouveau lien.

## Lancer le jeu en local

Téléchargez le dépôt et ouvrez `index.html` dans un navigateur récent. Il n'y a rien à installer, mais une connexion Internet est nécessaire pour charger Three.js.

## Technique

Tout le jeu (HTML, CSS et JavaScript) tient dans `index.html`. L'affichage 3D utilise [Three.js](https://threejs.org/) r128 et son module OrbitControls, chargés depuis jsDelivr.

## Licence

Ce projet est distribué sous [licence MIT](LICENSE).
