# Revue de préparation — neV.BOOSTER

Date : 25 décembre 2026  
Branche de référence examinée : `main`  
Portée : revue documentaire et statique du dépôt. Aucune base de production ni aucun compte réel n'ont été consultés.

## 1. État vérifié du dépôt

- Dépôt public : `neV-WORLD/neV.BOOSTER`.
- Branche par défaut : `main`.
- Dernier commit observé sur `main` : `c8f702e`, daté du 8 décembre 2026 à 18:10 UTC, message : `docs: align BOOSTER baseline with deployed V30 application`.
- Une PR documentaire est déjà ouverte : [#1 — Document current safeguards for minor accounts](https://github.com/neV-WORLD/neV.BOOSTER/pull/1). Elle n'est pas fusionnée.
- Le README décrit une application web de fitness à domicile avec comptes, suivi de progression, caméra, communauté et espace d'administration.
- Le serveur requiert Node.js 22.13 ou supérieur et utilise SQLite intégré à Node.

## 2. Écarts documentaires constatés

Le tableau descriptif du début du README mentionne encore 112 cartes d'exercices et 131 tests automatiques. Le journal de versions du même README décrit ensuite :
- V27 : 1 000 fiches au total, variantes comprises ;
- V26 : 302 tests réussis ;
- V27 : 319 tests réussis ;
- V28 : 322 tests réussis ;
- V29 : 336 tests réussis ;
- V30 : 342 tests réussis.

Ces chiffres décrivent des instantanés de versions différentes. Le tableau initial paraît donc ancien et devrait être actualisé ou explicitement étiqueté comme historique. Aucun chiffre de test n'a été réexécuté pendant cette revue.

## 3. Portes de validation encore ouvertes

La checklist existante `CHECKLIST-MISE-EN-LIGNE.md` indique notamment les points suivants comme non terminés :

### Configuration de production
- Vérifier la présence des variables SMTP et de l'URL publique.
- Vérifier que le mot de passe administrateur est configuré.
- Confirmer le comportement du disque persistant après redéploiement.
- Effectuer et conserver une sauvegarde hors du serveur.

### Validation fonctionnelle
- Réaliser la campagne multi-appareils et multi-navigateurs déjà prévue.
- Vérifier les fonctions caméra, notifications, rendu 3D et mode allégé sur les appareils visés.
- Consigner chaque anomalie avec appareil, navigateur, page et preuve.

### Ressources et droits
- Compléter `ASSETS.md` : plusieurs ressources restent marquées « À VÉRIFIER ».
- Ne pas considérer le registre comme régularisé tant que les justificatifs n'ont pas été examinés par le propriétaire.

### Ouverture progressive
- Mesurer les retours d'utilisation sur une période définie.
- Définir les critères de passage entre les groupes de test, avant tout élargissement.

## 4. Protection des comptes mineurs — état documentaire

La PR #1 relève dans le code des restrictions côté serveur pour les comptes qui déclarent être mineurs : profil privé, classement public désactivé et messagerie limitée aux contacts. Elle précise également que la déclaration d'âge et la confirmation parentale ne constituent pas une vérification indépendante.

Cette revue ne confirme pas le comportement en production. Le document de la PR #1 doit rester associé à ses limites explicites : aucun compte réel, aucune donnée de production et aucune configuration Render n'ont été inspectés.

## 5. Vérifications effectuées pendant cette mission

- Métadonnées GitHub du dépôt et branche par défaut consultées.
- Derniers commits de `main` consultés.
- PR #1 et sa liste de fichiers consultées.
- `README.md`, `CHECKLIST-MISE-EN-LIGNE.md`, `ASSETS.md`, `package.json` et le début de `server/test.js` consultés.
- Le script de test n'a pas été exécuté : aucun environnement local n'a été monté pour ce dépôt dans cette mission.
- L'URL publique `https://nevbooster.onrender.com` n'a pas pu être ouverte par le navigateur de recherche.
- L'espace Render visible est « My Workspace », mais aucun service n'a été inspecté faute de confirmation explicite du workspace à utiliser.

## 6. Ordre de travail recommandé

1. Examiner et fusionner séparément la PR #1 après validation de son contenu.
2. Actualiser le tableau d'introduction du README à partir de la version réellement publiée, sans recopier automatiquement les chiffres historiques.
3. Exécuter `node server/test.js` dans un environnement isolé compatible Node 22.13+, puis conserver le résultat exact.
4. Terminer les vérifications de configuration, sauvegarde et persistance dans Render.
5. Régulariser les ressources de `ASSETS.md` avant une ouverture publique plus large.
6. Réaliser la campagne de tests multi-appareils et consigner les résultats.

## 7. Limites de cette revue

Ce document ne constitue ni une certification de sécurité, ni une validation juridique, ni une confirmation de disponibilité de l'application en production. Aucun code applicatif, aucune donnée, aucun secret et aucune configuration d'hébergement n'ont été modifiés.
