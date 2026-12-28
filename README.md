Mini-boutique React

Description

Mini-boutique est une application web développée avec React et TypeScript. Elle permet d’afficher un catalogue de produits, de rechercher des produits, de filtrer par catégorie et de gérer un panier.

Installation et lancement

npm install
npm run dev

Comparaison entre l’atelier 1 et l’atelier 2

1.Combien de fois écriviez-vous afficherPanier() ou afficherCatalogue() dans l’atelier 1 ? Et dans l’atelier 2 ?

Dans l’atelier 1, il fallait rappeler ces fonctions après les changements pour actualiser l’affichage. Dans l’atelier 2, React actualise automatiquement les composants grâce aux changements d’état. On n’a donc plus besoin d’appeler ces fonctions.

2.Quels fichiers sont identiques dans les deux ateliers ? Pourquoi ?

Les fichiers types.ts, catalogue.ts, outils.ts et panier.ts sont repris de l’atelier 1. Ils contiennent les types, les produits et les fonctions de calcul et de gestion du panier. Leur logique reste la même.

3.Citez un avantage de React que vous avez ressenti, et une difficulté.

Un avantage de React est la possibilité de séparer l’application en plusieurs composants réutilisables et de mettre à jour automatiquement l’affichage.

Une difficulté rencontrée a été de comprendre les composants, les props et la gestion des états.