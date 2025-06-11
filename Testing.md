# Résumé coaching 8
```diff
PAR GROUPE
+ Le groupe présente bien, sur le wiki, la stratégie de testing mise en place : Quels tests (unitaire, intégration, API, end2end, …) et pourquoi?  
+ Tous les étudiants comprennent les différences entre les types de tests utilisés

+ Les étudiants ont mis en place au moins des tests unitaires
+ Les étudiants indiquent s'ils ont mis d'autres types de tests en place : tests d'intégration, d'API, End2End et montre des exempes
+ Sur le wiki, le groupe présente le choix de l'outil pour chaque type de tests
+ Le groupe indique ce qu'ils ont utilisé comme DB pour leurs tests (autre que production?)

```

```diff
INDIVIDUEL
+ Chaque étudiant a mis des tests unitaires en oeuvre pour son US personnelle (ou une autre au besoin, en concertation avec le coach).   
+ Chaque étudiant a écrit sur le wiki un bilan des tests qu'il a réalisés, sur base d'un rapport de testing et de son interprétation, avec le code coverage.
+ Chaque étudiant a réfléchi aux valeurs d'input à utiliser pour les tests, et présente cette analyse dans la page "Tests" du wiki, notamment en fournissant un tableau valeurs d'input/résultat attendu
+ Les tests sont intéressants, couvrent bien l'US et passent.  L'étudiant est capable de les expliquer. 
```

# 1. Présentation globale des tests

Dans le cadre de ce projet, nous n’avons pas mis en place de tests automatisés (tests unitaires, d’intégration, ou end-to-end) avec du code. En revanche, nous avons effectué des tests manuels réguliers tout au long du développement, notamment via l’utilisation d’outils comme GraphQL Playground et Postman pour valider le bon fonctionnement de l’API et les échanges frontend/backend.

Nous avons également utilisé les consoles navigateur (DevTools) pour tester certaines interactions côté frontend.


# 2. Tests effectués

## 2.1 Tests unitaires : Outils et Bilan

Les tests d'API ont été réalisés via **Postman** et **GraphQL Playground**.  
Nous avons simulé des scénarios utilisateurs pour vérifier les mutations, les requêtes, la gestion des erreurs et des droits d’accès.  
Nous n’avons pas utilisé de base de données dédiée pour les tests : toutes les vérifications ont été faites sur l’environnement de développement.

## 2.2 Tests d'intégration et Tests d'API : Outils et Bilan 

Les tests d'API ont été réalisés via **Postman** et **GraphQL Playground**.  
Nous avons simulé des scénarios utilisateurs pour vérifier les mutations, les requêtes, la gestion des erreurs et des droits d’accès.  
Nous n’avons pas utilisé de base de données dédiée pour les tests : toutes les vérifications ont été faites sur l’environnement de développement.



## 2.3 Tests end-to-end : Bilan 

Aucun test end-to-end automatisé n’a été réalisé. Les scénarios ont été testés manuellement via l’interface utilisateur, en naviguant dans l'application comme le ferait un utilisateur final.


# 3. Rapport de test et interprétation

Les tests manuels réalisés tout au long du projet nous ont permis de détecter plusieurs bugs ou comportements inattendus (erreurs de validation, comportements UI incohérents, etc.), qui ont été corrigés au fur et à mesure.  
Même si aucun code coverage n’a été mesuré, nous avons cherché à couvrir l’ensemble des fonctionnalités critiques par ces tests manuels.


# 4. Tests individuels (a priori pour US personnelles)

## 4.1 Etudiant 1

_[Bilan personnel de la réalisation des tests, ce que l'étudiant a testé.]_

_[Lien vers le code de test produit par l'étudiant]_

_[Nombre de tests réalisés, avec des Tableaux de valeurs input/output utilisés pour comprendre la philosophie des tests]_

## 4.2 Robin (Durionleponey)

Dans le cadre de la réalisation des tests, j’ai utilisé plusieurs outils afin d’assurer une couverture fonctionnelle et sécuritaire de l’API. Tout d’abord, j’ai utilisé GraphQL Playground pour tester les requêtes de manière interactive et affiner les schémas de réponse. J’ai ensuite eu recours à Postman pour simuler différents scénarios utilisateurs, tester les mutations et requêtes avec divers jeux de données, et observer les réponses du serveur.

Pour la dimension sécurité, j’ai employé Burp Suite, ce qui m’a permis de détecter d’éventuelles failles, comme les injections GraphQL ou les problèmes liés à la gestion des headers et des autorisations. Enfin, j’ai également utilisé GraphQL Studio plus tard dans le projet, notamment pour gérer les cookies.

## 4.3 Nathan (Bommer5)

Pour ma User Story, j’ai mis en place une fonctionnalité de messages géolocalisés.  
Les tests que j’ai réalisés manuellement sont les suivants :

- **Vérification de la visibilité du message** en fonction de la position géographique simulée via GraphQL Playground.
- **Test du fallback** : si l’utilisateur est hors zone, un message alternatif s’affiche correctement.
- **Test des permissions** : vérification que l’auteur du message peut toujours voir son propre message, même hors de la zone géographique.
- **Gestion des erreurs** : j’ai testé les cas où les coordonnées GPS sont invalides ou manquantes.
- **Validation de la logique côté serveur** : en manipulant manuellement les variables `latitude`, `longitude`et le `radius`.

Ces tests ont permis de s’assurer que le comportement attendu était bien respecté dans les différents cas d’usage.

## 4.4 Etudiant 4

