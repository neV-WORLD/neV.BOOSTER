# Vérification ciblée — protections des comptes mineurs

Date de vérification : 21 décembre 2026  
Dépôt examiné : `neV-WORLD/neV.BOOSTER`, branche `main`  
Périmètre : code source GitHub actuellement consulté, sans accès aux comptes réels ni aux données de production.

## 1. Résultat synthétique

Le code actuellement présent dans `main` comporte bien un mécanisme de protection activé lorsqu'un compte déclare être mineur. Plusieurs protections sont appliquées côté serveur. Il serait donc inexact de reprendre sans nuance le constat de l'audit du 17 novembre 2026 selon lequel aucune tranche d'âge n'est enregistrée et que tous les nouveaux profils sont publics avec messagerie ouverte.

La limite essentielle demeure : le statut « mineur » repose sur une déclaration à l'inscription, et non sur une vérification indépendante de l'âge ou de l'autorité parentale.

## 2. Éléments vérifiés dans le dépôt

### Inscription et statut mineur

- `server/server.js` lit le booléen `minor` fourni à l'inscription.
- Si `minor` est vrai, le serveur exige également la confirmation `parent`.
- Le compte est créé avec ce statut et le conserve côté serveur.
- `server/store.js` ajoute une colonne `minor` et initialise les comptes mineurs avec `public_board = 0`.
- Lors de la création du profil, le serveur force `vis = 'private'` et `dm = 'friends'` pour un compte mineur.

### Protections sociales côté serveur

Dans `server/social.js` :

- Un profil mineur ne peut pas être rendu public via le réglage de profil.
- Un compte mineur ne peut pas ouvrir sa messagerie à « tout le monde ».
- Un compte mineur ne reçoit des messages privés que de ses contacts mutuels.
- La présence en ligne d'un mineur n'est visible qu'à ses contacts mutuels.
- Le code applique également un filtrage renforcé aux messages privés lorsque l'expéditeur ou le destinataire est mineur.

### Politique de confidentialité

Dans `confidentialite.html`, la section « Mineurs : protections renforcées » indique que les réglages protecteurs s'appliquent lorsqu'un utilisateur déclare avoir moins de 18 ans. Elle précise aussi que la confirmation parentale est déclarative et n'est pas vérifiée automatiquement.

La même page indique plus loin que le classement public est activé par défaut. Cette phrase devrait préciser explicitement l'exception des comptes déclarés mineurs, puisque le code initialise leur visibilité publique à désactivée.

## 3. Écart documentaire à corriger

Le README indique que « l'âge [a été] supprimé », tandis que le code conserve un indicateur booléen de minorité et un parcours de confirmation parentale. Ces formulations ne décrivent pas exactement la même chose.

Formulation recommandée pour la documentation technique :

> Le service ne collecte pas une date de naissance ni un âge détaillé. À l'inscription, l'utilisateur peut déclarer être mineur. Cette déclaration active des restrictions sociales côté serveur et demande une confirmation parentale déclarative, qui n'est pas vérifiée automatiquement.

Cette formulation décrit le fonctionnement constaté sans prétendre qu'il existe une vérification d'identité ou d'âge.

## 4. Limites et risques encore ouverts

1. **Déclaration non vérifiée :** le statut mineur dépend de la valeur envoyée lors de l'inscription. Le dépôt ne démontre pas une vérification fiable de l'âge.
2. **Accord parental déclaratif :** la case parentale n'est pas une preuve de consentement vérifié.
3. **Comptes existants :** les comptes antérieurs dont le statut mineur est absent ou faux ne peuvent pas être considérés comme correctement classés sur la seule base de cette revue.
4. **Politique de confidentialité :** clarifier la phrase sur le classement public afin de mentionner l'exception des comptes mineurs.
5. **Validation juridique :** faire examiner le parcours d'inscription, le traitement des données et les obligations applicables au Bénin par un professionnel compétent avant toute ouverture publique plus large.

## 5. Ce qui n'a pas été vérifié

- Aucune base de données de production n'a été consultée.
- Aucun compte réel n'a été créé ou modifié.
- Aucun test fonctionnel automatisé n'a été exécuté pendant cette revue.
- La configuration Render, les variables d'environnement et la version actuellement servie aux utilisateurs n'ont pas été vérifiées.
- Aucun changement de comportement applicatif n'a été apporté.

## 6. Décision de suivi

Ne pas supprimer les protections déjà présentes. La prochaine intervention technique devrait ajouter des tests de régression dédiés au parcours mineur (création du compte, visibilité du profil, classement, demandes et messages privés, restrictions de réglages), puis faire relire la formulation de la politique de confidentialité.

Ce document est une revue ciblée du code source, pas une certification de conformité ni un audit juridique.
