# Exercices Excel - Fonctions de recherche

Ce dépôt rassemble cinq classeurs d'exercices réalisés dans le cadre de la maîtrise d'Excel pour l'analyse de données. Les classeurs utilisent des données d'exemple pour pratiquer les recherches et relier des tables.

## Parcours des exercices

1. **Recherches dans les tables.xlsx** - Pratiquer RECHERCHEV avec une correspondance exacte pour retrouver des informations d'employés, puis avec une correspondance approximative pour classer les salaires par niveau.
2. **Recherches dans les tables2.xlsx** - Rechercher des données sur une autre feuille et comprendre l'erreur `#N/A` lorsqu'un identifiant est absent.
3. **Recherches dans les tables3.xlsx** - Utiliser RECHERCHEH pour trouver un produit dans la première ligne d'un tableau horizontal et renvoyer une valeur depuis une ligne donnée.
4. **Recherches dans les tables4.xlsx** - Effectuer des recherches flexibles lorsque la colonne de recherche n'est pas la première, avec RECHERCHEX ou INDEX/EQUIV.
5. **Recherches dans les tables5.xlsx** - Combiner des données de ventes, de produits et de clients à l'aide d'identifiants communs.

## Fonctions abordées

- **RECHERCHEV** : cherche dans la première colonne d'une plage et renvoie une valeur de la même ligne.
- **RECHERCHEH** : cherche dans la première ligne d'une plage et renvoie une valeur de la même colonne.
- **RECHERCHEX** : sépare la plage de recherche de la plage de résultat; elle peut donc chercher à gauche ou à droite. Disponible dans Excel 2021 et Microsoft 365.
- **INDEX/EQUIV** : méthode flexible utile dans les versions d'Excel qui ne prennent pas en charge RECHERCHEX.
- **Correspondance exacte (`FAUX`)** : à privilégier pour retrouver un identifiant précis.
- **Correspondance approximative (`VRAI`)** : adaptée aux seuils; la première colonne doit alors être triée par ordre croissant.

## Utilisation

Téléchargez un classeur et ouvrez-le dans Excel pour consulter les données et les formules. Les classeurs suivent l'ordre du parcours ci-dessus.

Ces fichiers sont des exercices pédagogiques et utilisent des données d'exemple.
