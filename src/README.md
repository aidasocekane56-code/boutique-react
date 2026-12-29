# Boutique React (`boutique-react`)

Application mini-boutique développée avec React et TypeScript permettant de consulter un catalogue, filtrer par recherche et catégorie, puis gérer un panier dynamique.

## Installation et lancement

```bash
npm install
npm run dev
# Comparaison Atelier 1 vs Atelier 2
Combien de fois écriviez-vous afficherPanier() ou afficherCatalogue() dans l'atelier 1 ? 
il fallait appeler explicitement ces fonctions de rendu à chaque événement (ajout, retrait, recherche, changement de catégorie)
# Etdans l'atelier 2 ?
on ne les appelle plus du tout : l'interface se met à jour automatiquement à partir des états (panier, recherche, categorie) et des valeurs calculées.
# Quels fichiers sont identiques dans les deux ateliers ?
types.ts, catalogue.ts, outils.ts et panier.ts
 Pourquoi ?
 car ils portent le modèle de données et la logique métier pure, indépendante du framework d'affichage
Citez un avantage de React que vous avez ressenti
Mon avantage : la synchronisation automatique entre l'état et l'affichage évite d'oublier un rafraîchissement de l'interface.
 une difficulté.J'ai constaté que le react est plus intérssants que les html css ...
 Mon difficulté : bien répartir les états (App), les données dérivées (total, compteur, produits affichés) et les callbacks (onRetirer, onRechercheChange, onCategorieChange) sans se tromper de niveau, les imports et exports ou mettre exactemen,ts les fonctions 
