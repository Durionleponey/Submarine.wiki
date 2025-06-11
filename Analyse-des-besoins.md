# Résumé coaching 2a

```diff
+ Dans le wiki, le contexte du projet est présenté : présentation du client, son domaine d'activité, son métier,…
+ Dans le wiki, le besoin du client est bien décrit
+ L'objectif / la valeur ajoutée du projet pour le client est correctement identifiée dans le wiki. L'intérêt de ce projet est mis en avant.
+ Il est expliqué également comment il se débrouille actuellement.
+ Les alternatives existantes sont présentées  et comparées. 
+ Les contraintes sont listées dans le wiki

+ Des contacts réguliers ont été pris avec le client.
+ Les contacts avec le client et les décisions discutées sont décrits dans le wiki.
+ Le client a testé le site et donné son feedback, qui a été pris en compte.
```

# 1. Description du Client

 
## 1.1 Présentation du client 

Le client est un ami de Robin, Vincent Toskas, étudiant en première année à l'Université catholique de Louvain (UCL) en SINF. Bien qu'il ne soit pas encore actif sur le marché du travail, il s'intéresse aux nouvelles technologies et à la protection de la vie privée en ligne.

## 1.2 Contacts avec le client

Discord, Messenger, Téléphone, Resto U, bars dans louvain-la-neuve, son appartement.

### 1.2.1 Organisation des interactions avec le client

3 fois par semaines au resto u de l'UCL.


## 1.2.2 Compte-rendu de tous les contacts avec le client

| Date       | Éléments discutés | Feedback du client |
|------------|------------------|--------------------|
| **12/02/2025** | **Première discussion sur le projet** au resto U. Vincent exprime son intérêt pour une application de messagerie ultra-sécurisée. Il mentionne son besoin d’une interface simple et intuitive, avec un mode sombre natif. | Enthousiaste, il aime l'idée d'une app focalisée sur la vie privée. Il propose d'ajouter une option pour envoyer des fichiers éphémères. |
| **27/02/2025** | **Présentation d’une maquette rapide (Figma).** Discussion sur l’UX/UI : icônes épurées, inspiration Telegram/Signal. Vincent trouve que les couleurs proposées sont trop flashy. On parle aussi du stockage des messages et des possibilités d’auto-destruction. | Il aimerait un design plus minimaliste. |


# 2. Description du Projet

## 2.1 Contexte

Cette application est développée dans le cadre du cours de développement informatique du second quadrimestre du deuxième bloc des études de technologies de l'informatique à l'EPHEC. Son principal objectif est d'apprendre à ses développeurs la gestion de A à Z d'un projet, passant par son analyse, sa conception, son développement et enfin sa maintenance.

## 2.2. Description du besoin 

L'application de messagerie proposée vise principalement à répondre à un besoin constant de pouvoir joindre n'importe qui de façon sécurisée, confidentielle et surtout fiable. Pour ce faire, elle offre simplement la possibilité à ses utilisateurs d'envoyer des messages sécurisés, que ce soit à une ou plusieurs personnes. Ces derniers utiliseront les derniers protocoles de chiffrement pour assurer une sécurité et confidentialité des données.

## 2.3. Solution imaginée avec le client 

_[bien expliquer l'objectif du projet, mieux avec des maquettes dès que possible pour mieux visualiser l'objectif, que ce soit des photos de dessins, faites avec un outils, etc...]_

![Submarine Image 1](https://raw.githubusercontent.com/Durionleponey/Submarine/dev/wiki/submarine%20(1).png)

![Submarine Image 2](https://raw.githubusercontent.com/Durionleponey/Submarine/dev/wiki/submarine%20(2).png)


## 2.4. Objectif / valeur ajoutée du projet pour le client 

L'objectif principal de cette messagerie est la confidentialité de ses utilisateurs. Ils ne seront pas tenus de lier à leur compte un identifiant personnel comme un numéro de téléphone ou encore une adresse e-mail.

## 2.5. Contraintes 
-Technologies choisies (React, GraphQL, MongoDB…)

-Pas d’identification via email/téléphone

-Confidentialité maximale → pas de tracking

-Ressources limitées (temps, nombre d’étudiants, pas de support long terme)

-Utilisation uniquement en français

-Délais imposés par le cours


## 2.6. Alternatives existantes

Alternatives principales : Signal, Telegram et Whatsapp.

La principale différence entre Submarine et les alternatives citées est le fait qu'il ne faut pas de numéro de téléphone pour s'inscrire sur la plateforme. Il suffit d'un pseudonyme et d'un mot de passe. Cela garantit que les comptes sont facilement dispensables et ne sont liés à aucune donnée personnelle de leur utilisateur.

## 2.7. Objectifs long terme de ce projet 

Le projet n'a concrètement pas d'avenir sur le long terme. En effet, une fois qu'il aura été développé, nous n'imaginons pas le mettre à la disposition d'une véritable base d'utilisateurs car nous ne pouvons garantir qu'une fois ce bloc d'étude terminé, il y ait encore du personnel pour assurer sa maintenance.

## 2.8. Présentation des principes de conception UI et du Design

L'interface de l'application sera familière et facile d'utilisation. Elle consistera simplement, sur la partie gauche de l'écran, en une liste de toutes les conversations qui ont été entamées par l'utilisateur et à droite figurera la conversation sélectionnée dans la partie de gauche.

Un bouton "New" permettra d'ouvrir une nouvelle conversation. Il suffira d'entrer les pseudonymes de tous les destinataires auxquels l'utilisateur souhaite adresser son message et valider. Une fois cela fait, une messagerie sera ouverte et des messages pourront y être envoyés par tous les membres ajoutés.

