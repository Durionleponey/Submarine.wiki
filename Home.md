# Dev Web - Groupe 05 - Projet Submarine

## Membres du groupe

Nom | Pseudo Github | US personnelle décrite | US personelle implémentée 
--- | ------------- | ---------- | -------------- 
Brico | Bommer5 | [Lien US](https://github.com/Durionleponey/Submarine/wiki/Epic-Us-Backlog) | [Lien US](https://github.com/Durionleponey/Submarine/commit/37cd7620418793ca818e25e2e86f592fe8cdbc55)
Clarembaux | Durionleponey | [Lien US](https://github.com/Durionleponey/Submarine/wiki/Epic-Us-Backlog) | [Lien US](https://github.com/Durionleponey/Submarine) 
Henrard | Salfahin | [Lien US] | [Lien US] 
Willems | jwillems202415 | [Lien US] | [Lien US] 


## Description du projet

[Résumé du projet : Création d'une application de messagerie instantanée axée sur la protection de la vie privée. Inspirée de WhatsApp, elle offrira des fonctionnalités avancées telles que des messages éphémères, possibilité de définir un temps après lequel un message disparaît automatiquement, message lisibles uniquement dans une zone géographique spécifique, un bouton de suppression d'urgence la possibilité d’envoyer des messages qui disparaissent immédiatement après la lecture. Destinée aux utilisateurs recherchant une communication sécurisée et confidentielle.

(Des maquettes principales sont présentées [ici](https://github.com/Durionleponey/Submarine/wiki/Analyse-des-besoins#description-du-client) pour illustrer l’interface prévue.)

## Technologies choisies


## Frontend

### React + TypeScript
- **Composants réutilisables** → structure claire et flexible.
- **Typage statique** → améliore la cohérence avec le backend et réduit les bugs.
- **Grande popularité** → large communauté, nombreux tutoriels et support technique.

### Apollo Client
- **Gestion des requêtes GraphQL** → meilleure optimisation des appels API.


## Backend

### Nest.js (Node.js)
- **Basé sur TypeScript** → facilite la maintenance et la scalabilité.
- **Structure modulaire et opinionée** → code plus organisé et maintenable.

### TypeScript
- **Typage statique** → réduit les erreurs.
- **Alignement avec le frontend** → améliore la cohérence du projet.

### GraphQL
- **Sélection fine des données** → évite de récupérer des informations inutiles.
- **Typage strict** → validation automatique des données transmises.
- **Plus performant que REST dans certains cas** → réduction du nombre de requêtes multiples.

### Apollo Server
- **Décodage et gestion des requêtes GraphQL.**
- **Middleware performant et flexible.**

### Bcrypt
- **Hachage des mots de passe** → renforce la sécurité des comptes utilisateurs.

### Joi
- **Validation des entrées utilisateur** → empêche les données invalides d'être traitées.
- **Vérification des types et des structures d'objets** **avant** leur insertion en base de données.

---

## Base de données

### MongoDB
- **Base orientée documents (NoSQL)** → structure flexible, facile à faire évoluer.
- **Pas de jointures complexes** → meilleures performances sur des gros volumes de données.
- **Très populaire** → support étendu et nombreux outils disponibles.
- **Petit défi perso** → envie d'apprendre une autre techno que SQL.

---
## Site du projet

[Accès au site du projet](https://ephec.online/)


## Liens vers les outils

* [Gestionnaire de tâches](https://github.com/users/Durionleponey/projects/2/views/1)
* Pas de Gestionnaire de temps utilisé (Utilisation de chrono)
* [Fichier de suivi](https://github.com/users/Durionleponey/projects/2/views/2)
* [Documentation de l'API](https://github.com/Durionleponey/Submarine/wiki/API)
* [Vidéo de présentation du projet final](https://ephec.sharepoint.com/:v:/r/sites/DevIII-Etudiants2025-L05-Messagerie/Documents%20partages/L05-Messagerie/2025-06-10%2019-17-54.mkv?csf=1&web=1&e=VS5Us6)


