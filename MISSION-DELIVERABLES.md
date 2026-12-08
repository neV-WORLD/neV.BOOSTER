# neV.BOOSTER — état des livrables et de l'application

Mise à jour : 8 décembre 2026.

## Positionnement
neV.BOOSTER est une application web/mobile de progression et de bien-être quotidien, construite autour d'une expérience ludique. Elle doit rester accessible et ne pas exclure les utilisateurs mineurs.

## Produit existant
La version **V30** est présente dans le dépôt et le déploiement Render correspondant a été confirmé comme `live` le 25 novembre 2026.

Le dossier du projet décrit notamment :
- une expérience quotidienne avec tirage de cartes ;
- une bibliothèque d'exercices et des programmes ;
- des séances guidées avec caméra activée par l'utilisateur ;
- des objectifs, une progression et des récompenses ;
- une application installable de type PWA ;
- des espaces de compte et d'administration.

## Architecture et données
Contrairement à une simple maquette locale, le projet comprend un serveur Node.js et une base SQLite destinée aux données multi-utilisateurs. Render dispose d'un disque persistant associé au service. Les données privées et les sauvegardes doivent rester protégées ; aucune donnée réelle ne doit être exposée dans la documentation publique.

## État de publication
- Application : publiée sur Render.
- Version de code déployée observée : V30.
- Fiche de cadrage UX et données : publiée dans ce dépôt.
- Cette fiche ne constitue pas une certification de sécurité ni une preuve que chaque fonctionnalité a été retestée aujourd'hui.

## Points à poursuivre
1. Réaliser une recette fonctionnelle complète des parcours principaux.
2. Vérifier les sauvegardes, restaurations et exports sur l'environnement hébergé.
3. Contrôler l'accessibilité, la confidentialité et les parcours destinés aux mineurs.
4. Documenter précisément les fonctions actives, les limites et les éventuelles régressions.

Les éléments de progression physique doivent rester raisonnables, adaptés aux capacités de chacun et ne jamais encourager la douleur, la restriction alimentaire ou des objectifs excessifs.