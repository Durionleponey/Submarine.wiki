# Résumé coaching 2b 
```diff
+ Les utilisateurs de l'application sont identifiés et présentés dans le Wiki dans le backlog, éventuellement en utilisant des personas. 
+ Les EPIC(regroupement logique de fonctionnalités) sont définies et décrites pour le projet, un EPIC par étudiant. 
+ Les User stories des EPIC sont listées (pas encore le détail). 
+ Les EPICS s'accompagnent de maquettes pour comprendre l'application visée.
+ Le groupe a défini où il rédigera son Backlog, soit la liste des user stories. Si c'est dans un outil en dehors du wiki, il donne le lien.
```

# 1. Liste des utilisateurs

## Administrateur
- Gère la plateforme (création/suppression de comptes, résolution de problèmes, supervision de la sécurité)  
- Accède à une interface d’administration dédiée

## Utilisateur standard
- S’inscrit de manière anonyme et sécurisée  
- Échange des messages instantanés avec les autres utilisateurs  
- Peut activer la destruction automatique ou manuelle des messages

## Utilisateur VIP
- Accède aux mêmes fonctions que l’utilisateur standard, avec des avantages supplémentaires (options de personnalisation & outils avancés) 

## Visiteur (non inscrit)
- Découvre l’application (landing page, informations sur la sécurité, fonctionnalités de démo)  
- Ne peut pas accéder aux discussions avant la création d’un compte


# 2. EPICs & 3. User Stories


# EPIC 1 : Gestion des comptes et sécurité

- **Objectif** : Permettre l’inscription, l’authentification anonyme et la gestion sécurisée des comptes.

Sous cet EPIC tombe toute fonctionnalité relative à la gestion des comptes utilisateurs ainsi qu'à leur sécurisation.

### User Stories
1. **US1**  
   En tant que *futur utilisateur*, je souhaite **créer un compte chiffré** afin de m’inscrire de manière anonyme.
2. **US2**  
   En tant que *membre*, je souhaite **gérer mon pseudo et mon avatar** afin de personnaliser mon profil.
3. **US3**  
   En tant que *membre*, je souhaite **réinitialiser mon compte de façon sécurisée** afin de retrouver l’accès en cas d’oubli de mot de passe.

---

# EPIC 2 : Messagerie instantanée

- **Objectif** : Offrir un chat en temps réel avec envoi de textes, images, etc.

Cet EPIC englobe toute fonctionnalité relative au service de messagerie instantanée. Par cela il est sous-entendu toute fonctionnalité qui implique la livraison/la transmission/l'envoi d'un message, qu'importe con contenu, à tout destinataire faisant partie d'une messagerie.

Concernant les métadonnées d'un message, si elles ne sont pas modifiables et permanentes (comme un horodatage, par exemple), la fonctionnalité concernant ces métadonnées permanentes tombe sous cet EPIC.

Attention, ce qu'il advient d'un message après sa transmission initiale ne tombe pas sous cette catégorie.

### User Stories
1. **US4**  
   En tant que *membre*, je souhaite **envoyer des messages instantanés** afin de communiquer en temps réel.
2. **US5**  
   En tant que *membre*, je souhaite **recevoir des messages instantanés** afin de communiquer en temps réel.
3. **US6**   
   En tant que *membre*, je souhaite **joindre des images** afin de partager divers contenus. 
4. **US7**   
   En tant que *membre*, je souhaite **joindre des fichiers** afin de partager divers contenus.
5. **US8**  
   En tant que *membre*, je souhaite **envoyer des messages de type GIF** afin de personnaliser mes interactions avec mon interlocuteur
6. **US9**  
   En tant que *membre*, je souhaite **intégrer des émojis a mes messages** afin de personnaliser mes interactions avec mon interlocuteur
7. **US10**   
   En tant que *membre*, je souhaite **envoyer du code** afin de pouvoir partager mon travail de manière claire
8. **US11**   
   En tant que *membre*, je souhaite **recevoir des notifications** afin d’être averti des nouveaux messages.
9. **US12**   
   En tant que *membre*, je souhaite **voir le statut (lu / non lu) de mes messages** afin de savoir si mes correspondants ont reçu et lu mon message.
10. **US13**  
   En tant que *membre*, je souhaite **avoir la dates et l'heure des messages** afin de d'avoir un bon suivis temporel des conversations

---

# EPIC 3 : Gestion des messages

- **Objectif** : Assurer la confidentialité via des fonctionnalités de destruction automatique ou manuelle.

Cet EPIC regroupe toute fonctionnalité qui implique la gestion/l'organisation des messages une fois leur transmission/envoi initial(e) effectué(e). Par cela il est entendu : Un message est envoyé. Qu'en advient-il désormais ? Sera-t-il supprimé ? Conservé ? Partagé sur une autre messagerie ?

Les fonctionnalités de cet EPIC impactent tous les tiers intervenant par une messagerie. Exemple : Suppression, altération d'un message.

La façon dont on est présenté un message (couleur, mise en forme...) ne tombe pas sous cette catégorie puisqu'une fonctionnalité altérant cette présentation serait purement superficielle et n'impacterait qu'un seul tier d'une messagerie.

Quelques exemples de fonctionnalités tombant sous cette catégorie seraient : La police d'écriture du message, sa syntaxe, sa couleur, etc.

Concernant les métadonnées d'un message, toute métadonnée susceptible de modification (comme un statut de lecture, par exemple) tombe sous cette catégorie étant donnée que celle-ci servirait à la gestion des messages.

### User Stories
1. **US14**  
   En tant que *membre*, je souhaite **définir un délai d’expiration** pour chaque message afin de protéger ma vie privée.
2. **US15**  
   En tant que *membre*, je souhaite **détruire manuellement un message** afin de l’effacer immédiatement de la conversation.
3. **US16**  
   En tant que *membre*, je souhaite **confirmer la destruction d’un message** afin d’éviter une suppression involontaire.
4. **US17**  
   En tant que *membre*, je souhaite **limiter ou supprimer l’historique** afin que les messages n’apparaissent plus après leur destruction.

---

# EPIC 4 : Interface & expérience utilisateur

- **Objectif** : Proposer une interface claire et personnalisable, adaptée à un usage mobile.

Cet EPIC concerne toute fonctionnalité concernant l'interface et l'expérience utilisateur du client de l'utilisateur (client signifiant ici l'application/le terminal de l'utilisateur).

Attention, cette catégorie ne peut en aucun cas impacter la gestion des messages. Elle ne peut qu'altérer leur présentation.

Une fonctionnalité de cette catégorie ne concerne qu'UN SEUL tier concerné par une messagerie et serait dans la plupart des cas purement superficielle.

### User Stories
1. **US18**  
   En tant que *membre*, je souhaite **basculer entre un thème clair et un thème sombre** afin d’ajuster l’affichage à mes préférences.
2. **US19**  
   En tant que *membre*, je souhaite **des menus intuitifs** afin d’accéder rapidement aux principales fonctionnalités.
3. **US20**  
   En tant que *membre*, je souhaite **personnaliser le site (& l’application)** (sons, couleur, etc.) afin de l’adapter à mes besoins.
4. **US21**  
   En tant que *membre*, je souhaite **configurer l’accessibilité** (taille de police, contraste) afin de faciliter l’usage pour tous.
5. **US22**  
   En tant que *membre*, je souhaite **pouvoir rechercher des messages** afin de faciliter la prise en main de l'application.
6. **US23**  
   En tant que *membre*, je souhaite **pouvoir rechercher des conversations** afin de faciliter la prise en main de l'application.
7. **US24**  
   En tant que *membre*, je souhaite **pouvoir rechercher des utilisateurs** afin de faciliter la prise en main de l'application.
8. **US25**  
   En tant que *membre*, je souhaite **avoir une prévisualisation de mes dernières conversations** afin de naviguer efficacement entre plusieurs conversations.



_Mettre ici le lien vers le logiciel que vous utiliser pour définir votre backlog, ou décrire directement les US ici i c'est votre choix._
_Au fur et à mesure de l'avancement du projet, vous complèterez les User Stories. Il est attendu un soin tout particulier pour la description des US personnelles. Le nom de l'auteur de l'US est clairement indiqué dans le backlog._

Pour rappel, une US analysée comporte :
- un **nom correct** (Le titre est sous forme "en tant que …, je souhaite… afin de…")
- un **code unique**, il faut pouvoir les **TRIER PAR ORDRE DE PRIORITE** toutes les US du projet, chacune avec un code, numéro ou nom unique, permettant d'ordonner.
- la **valeur** pour le client
- une **description textuelle** claire et complète, accompagnée de maquettes, définissant précisément la US, notamment son début et sa fin.
- les US sont **bien découpées**. Une US devrait porter sur un ajout fonctionnel utile au client. Idéalement une US devrait pouvoir être implémentée en une journée.
- la **référence** aux autres US liées, à faire avant ou après, est indiquée pour bien comprendre le contexte
- les **critères d'acceptation** clairs et complets, sous forme de scénario (voire de checklist), permettant de définir précisément si une US est bien implémentée, complètement (attention aux cas d'erreurs également)

Fournir également avant d'implémenter : 
- une découpe en **tâches techniques** avec les infos nécessaires à l'implémentation, notamment les dépendances techniques de la US : prérequis, endpoints API, tables de la DB, librairies utilisées, 
- la **complexité/durée** estimée, pour aider à planifier le développement et pour comparer par la suite avec l'effort réellement apporté