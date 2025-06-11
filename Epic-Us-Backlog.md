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


# 2. EPICs


**Liste des différents EPICs**

- EPIC 1 : Gestion des comptes et sécurité

Objectif : Permettre l’inscription, l’authentification anonyme et la gestion sécurisée des comptes.  
Sous cet EPIC tombe toute fonctionnalité relative à la gestion des comptes utilisateurs ainsi qu'à leur sécurisation.

- EPIC 2 : Messagerie instantanée

Objectif : Offrir un chat en temps réel avec envoi de textes, images, etc.  
Sous cet EPIC tombe toute fonctionnalité concernant le service de messagerie.

- EPIC 3 : Gestion des messages

Objectif : Assurer la confidentialité via des fonctionnalités de destruction automatique ou manuelle.

Cet EPIC regroupe toute fonctionnalité liée à la confidentialité des échanges

- EPIC 4 : UX et UI

Objectif : Proposer une interface claire et personnalisable, adaptée à un usage mobile.  
Cet EPIC concerne toute fonctionnalité concernant la navigation de l'interface, l'expérience utilisateur du client Submarine (client signifiant ici l'application/le terminal de l'utilisateur) ainsi que son design (palette de couleurs, icônes etc.).

# 3. User Stories personnelles

```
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
```

## BRICO Nathan
## US-P1 – En tant qu’utilisateur, je souhaite envoyer un message visible uniquement dans une zone géographique afin de favoriser les échanges locaux.

- **Code unique** : US-P1  
- **Auteur** : Bommer5  
- **Priorité** : Haute  
- **Valeur pour le client** : Cette fonctionnalité permet de rendre un message visible uniquement à proximité d’un lieu précis, ce qui renforce la pertinence locale des échanges (ex : événement, quartier, campus).

### Description

Lors de l’envoi d’un message, l’utilisateur peut :
- Choisir un lieu (ville ou position GPS)
- Définir un rayon (en km)

Les utilisateurs situés dans la zone voient le contenu du message. En dehors, ils voient soit un message d’information, soit rien (si l’option est activée). Le créateur peut toujours voir son message.

### Critères d’acceptation

- [ ] Sélection d’un lieu et rayon possible lors de la création
- [ ] Message visible uniquement dans la zone définie
- [ ] Message remplacé hors zone
- [ ] Le créateur voit toujours son message
- [ ] Comportement testé en cas d’erreur ou position inconnue

### Tâches techniques

- Modifier le modèle `Message` pour inclure les champs de géolocalisation (`latitude`, `longitude`, `radius`)
- Adapter les requêtes GraphQL pour filtrer les messages en fonction de la position de l’utilisateur
- Gérer l’affichage conditionnel dans le composant de message côté frontend

### Estimation

- **Durée estimée** : 1 journée  
- **Complexité** : Moyenne (nécessite la position utilisateur via ip et le traitement côté serveur)



## CLAREMBEAUX Robin

## US-P2 – En tant qu’utilisateur, je souhaite envoyer un message texte afin de communiquer avec les autres participants d’une conversation.

- **Code unique** : US-P2  
- **Auteur** : Robin  
- **Priorité** : Très haute  
- **Valeur pour le client** : Cette fonctionnalité est essentielle pour permettre aux utilisateurs de s’exprimer et d’interagir avec les autres dans le cadre d’une discussion en ligne.

### Description

L’utilisateur, depuis l’interface de chat, peut :
- Saisir un message dans un champ prévu à cet effet
- Valider l’envoi via un bouton ou la touche "Entrée"


Le champ de saisie doit être réinitialisé après envoi pour permettre la rédaction du message suivant.

### Critères d’acceptation

- [ ] Un champ de saisie est visible et accessible
- [ ] Un message peut être rédigé et validé
- [ ] Le message est envoyé instantanément dans la discussion avec l’auteur et l’heure
- [ ] Le champ est vidé automatiquement après l’envoi
- [ ] Les erreurs sont gérées (ex : tentative d’envoi vide )

### Tâches techniques

- Créer le champ de saisie avec bouton de validation
- Gérer l'état du champ après validation
- Gérer les cas d’erreur simples (champ vide, absence de session utilisateur)

### Estimation

- **Durée estimée** : 1 journée  
- **Complexité** : Moyenne

## HENRARD Quentin

✍

## WILLEMS Julien

✍