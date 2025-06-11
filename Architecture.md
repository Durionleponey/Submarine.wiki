# Résumé coaching 3 
```diff
+ Le groupe montre en démo que backend et frontend choisis sont installés et fonctionnent (au moins les bases).
+ Idéalement le groupe peut également faire le lien pour accéder à la base de données choisie.

+ Le groupe explique dans le wiki quelle est l'architecture et comment le projet est mis en place.
+ Le groupe doit maintenir à jour cette partie au fur et à mesure de l'avancement du projet et des choix effectués, en prévenant le coach.
+ Le schéma DB, ainsi que les autres schémas utiles, seront placés ici (datés!) Et mis à jour au fur et à mesure des changements.
```

# 1. Backend

## 1.1 Organisation du code

[Présentation La structure/hiérarchie des fichiers et dossiers du code source du backend]

Voici tout d'abord la racine du code du projet :

```
Submarine
├── backend
└── frontend
```

Il est correctement scindé dans deux répertoires. L'un contient tous les fichiers du frontend tandis que l'autre pour le backend.

### backend

Voici ci-dessus le contenu du répertoire pour le backend. Tout le code source de celui-ci se situe dans le répertoire `src/`.

```
backend/
├── eslint.config.mjs
├── nest-cli.json
├── package.json
├── package-lock.json
├── pnpm-lock.yaml
├── README.md
├── src/
│   ├── app.controller.spec.ts
│   ├── app.controller.ts
│   ├── app.module.ts
│   ├── app.service.ts
│   ├── auth/
│   │   ├── auth.controller.spec.ts
│   │   ├── auth.controller.ts
│   │   ├── auth.module.ts
│   │   ├── auth.service.spec.ts
│   │   ├── auth.service.ts
│   │   ├── current-user.decorator.ts
│   │   ├── guards/
│   │   │   ├── gql-auth.guard.ts
│   │   │   ├── jwt-auth.guard.ts
│   │   │   └── local-auth.guard.ts
│   │   ├── strategies/
│   │   │   ├── jwt.strategy.ts
│   │   │   └── local.strategy.ts
│   │   └── token-payload.interface.ts
│   ├── chat/
│   │   ├── chat.module.ts
│   │   ├── chat.repository.ts
│   │   ├── chat.resolver.spec.ts
│   │   ├── chat.resolver.ts
│   │   ├── chat.service.spec.ts
│   │   ├── chat.service.ts
│   │   ├── dto/
│   │   │   ├── create-chat.input.ts
│   │   │   ├── message-created.args.ts
│   │   │   └── update-chat.input.ts
│   │   ├── entities/
│   │   │   └── chat.entity.ts
│   │   └── messages/
│   │       ├── dto/
│   │       │   ├── create-message.input.ts
│   │       │   ├── get-messages.ts
│   │       │   ├── ip-localisation.ts
│   │       │   └── update-message-status.input.ts
│   │       ├── entities/
│   │       │   └── message.entity.ts
│   │       ├── messages.module.ts
│   │       ├── messages.resolver.spec.ts
│   │       ├── messages.resolver.ts
│   │       ├── messages.service.spec.ts
│   │       ├── messages.service.ts
│   │       └── message-status.enum.ts
│   ├── common/
│   │   ├── database/
│   │   │   ├── abstact.entity.ts
│   │   │   ├── abstract.repository.ts
│   │   │   ├── database.module.ts
│   │   │   └── db-migration.service.ts
│   │   └── pubsub/
│   │       └── pubsub.module.ts
│   ├── main.ts
│   ├── migrations/
│   │   └── migration2.ts
│   └── users/
│       ├── dto/
│       │   ├── create-user.input.ts
│       │   └── update-user.input.ts
│       ├── entities/
│       │   └── user.entity.ts
│       ├── users.module.ts
│       ├── users.repository.ts
│       ├── users.resolver.spec.ts
│       ├── users.resolver.ts
│       ├── users.service.spec.ts
│       └── users.service.ts
├── test/
│   ├── app.e2e-spec.ts
│   └── jest-e2e.json
├── tsconfig.build.json
└── tsconfig.json
```

ℹ️ Pour gagner du temps, la description des fichiers suivante a été rédigée par un outil d'intelligence artificielle, puis vérifiée par un membre de l'équipe.

---

#### 🔧 **Fichiers de configuration et métadonnées (à la racine)**

* **`eslint.config.mjs`** : Configuration pour ESLint, un outil qui aide à maintenir une cohérence dans le style de code et à détecter les erreurs dans le code TypeScript/JavaScript.
* **`nest-cli.json`** : Fichier de configuration pour la CLI NestJS. Il précise comment les modules sont organisés et où générer les fichiers.
* **`package.json`** : Décrit les dépendances, les scripts de développement et les métadonnées du projet. Utilisé par `npm` ou `pnpm`.
* **`package-lock.json`** : Fichier généré automatiquement par `npm` pour verrouiller les versions exactes des dépendances installées.
* **`pnpm-lock.yaml`** : Même usage que le précédent, mais pour le gestionnaire de paquets `pnpm`.
* **`README.md`** : Fichier d’introduction en Markdown. Contient généralement les instructions d’installation, de démarrage et la présentation du projet.

---

#### 📁 **Dossier principal de l’application : `src/`**

##### ✅ Noyau de l’application

* **`main.ts`** : Point d’entrée de l’application. Lance le serveur NestJS.
* **`app.module.ts`** : Module racine de l’application, qui importe tous les autres modules.
* **`app.controller.ts` / `app.controller.spec.ts`** : Contrôleur de base fourni par défaut avec un projet NestJS, avec son fichier de test.
* **`app.service.ts`** : Service de base, également généré par défaut.

#### 🔐 **Module d’authentification : `auth/`**

* **Contrôleur et service**

  * `auth.controller.ts` / `.spec.ts` : Gère les routes liées à l’authentification (ex : login), avec son test.
  * `auth.service.ts` / `.spec.ts` : Contient la logique métier (connexion, vérification, etc.), avec test unitaire.

* **Modules et interface**

  * `auth.module.ts` : Module NestJS pour l’authentification.
  * `token-payload.interface.ts` : Interface TypeScript pour la charge utile (payload) d’un JWT.

* **Décorateur et gardes**

  * `current-user.decorator.ts` : Décorateur personnalisé pour récupérer l'utilisateur connecté.
  * `guards/` : Contient trois gardes pour sécuriser les routes :

    * `gql-auth.guard.ts` : Pour sécuriser les requêtes GraphQL.
    * `jwt-auth.guard.ts` : Pour les authentifications via JWT.
    * `local-auth.guard.ts` : Pour les connexions traditionnelles (ex : email + mot de passe).

* **Stratégies**

  * `jwt.strategy.ts` : Logique de validation du JWT.
  * `local.strategy.ts` : Logique pour la stratégie locale (authentification par identifiants classiques).

#### 💬 **Module de gestion des discussions : `chat/`**

* **Module, service et dépôt**

  * `chat.module.ts` : Module principal des fonctionnalités de chat.
  * `chat.service.ts` / `.spec.ts` : Logique métier du chat et son test unitaire.
  * `chat.repository.ts` : Abstraction de l'accès aux données de chat.

* **Résolveur GraphQL**

  * `chat.resolver.ts` / `.spec.ts` : Résout les requêtes GraphQL liées au chat.

* **DTOs (GraphQL)**

  * `create-chat.input.ts`, `update-chat.input.ts` : Objets d’entrée pour créer ou modifier un chat.
  * `message-created.args.ts` : Arguments utilisés dans les requêtes ou abonnements GraphQL.

* **Entités**

  * `chat.entity.ts` : Entité TypeORM représentant une discussion.

#### 📩 **Sous-module des messages : `chat/messages/`**

* **DTOs**

  * `create-message.input.ts`, `update-message-status.input.ts` : Objets d’entrée pour créer ou mettre à jour un message.
  * `get-messages.ts` : Objet d’entrée pour récupérer les messages.
  * `ip-localisation.ts` : Contient vraisemblablement des données sur la géolocalisation via IP.

* **Entités**

  * `message.entity.ts` : Entité TypeORM représentant un message.

* **Module, service et résolveur**

  * `messages.module.ts` : Module dédié à la gestion des messages.
  * `messages.service.ts` / `.spec.ts` : Logique métier des messages et ses tests.
  * `messages.resolver.ts` / `.spec.ts` : Résolveur GraphQL associé aux messages.

* **Enums**

  * `message-status.enum.ts` : Enumération représentant les statuts des messages (ex : envoyé, remis, lu…).

#### 👤 **Module utilisateurs : `users/`**

* **DTOs**

  * `create-user.input.ts`, `update-user.input.ts` : Objets d’entrée pour la création et la modification d’un utilisateur.

* **Entités**

  * `user.entity.ts` : Entité TypeORM représentant un utilisateur.

* **Module, service, résolveur et dépôt**

  * `users.module.ts` : Module utilisateur.
  * `users.service.ts` / `.spec.ts` : Logique de gestion des utilisateurs.
  * `users.resolver.ts` / `.spec.ts` : Résolveur GraphQL associé aux utilisateurs.
  * `users.repository.ts` : Accès aux données utilisateur.

#### 🏛 **Module commun : `common/`**

* **Base de données**

  * `abstract.entity.ts` : Classe de base pour les entités (colonnes communes comme `id`, `createdAt`, etc.).
  * `abstract.repository.ts` : Classe de base pour les dépôts (fonctions génériques).
  * `database.module.ts` : Module d’initialisation de la base de données.
  * `db-migration.service.ts` : Service permettant d’exécuter des migrations personnalisées.

* **PubSub**

  * `pubsub.module.ts` : Module permettant l’utilisation de la publication/souscription (souvent utile pour GraphQL Subscriptions).

#### 📜 **Migrations : `migrations/`**

* **`migration2.ts`** : Script de migration de la base de données. Peut contenir des changements de structure ou des opérations sur les données existantes.

#### 🧪 **Tests de bout en bout : `test/`**

* **`app.e2e-spec.ts`** : Fichier de test E2E (end-to-end), utilisant les outils de test fournis par NestJS.
* **`jest-e2e.json`** : Configuration de Jest spécifique aux tests de bout en bout.

#### 🧾 **Configuration TypeScript**

* **`tsconfig.json`** : Fichier principal de configuration TypeScript.
* **`tsconfig.build.json`** : Fichier spécifique à la compilation du projet pour la production.

### frontend

```
frontend
├── codegen.ts
├── LICENSE
├── package.json
├── package-lock.json
├── pnpm-lock.yaml
├── public/
│   ├── favicon.ico
│   ├── img/
│   │   ├── add-button.png
│   │   └── submarineLogo.png
│   ├── index.html
│   ├── logo192.png
│   ├── logo512.png
│   ├── manifest.json
│   └── robots.txt
├── README.md
├── src/
│   ├── App.tsx
│   ├── components
│   │   ├── auth/
│   │   │   ├── Auth.tsx
│   │   │   ├── Guard.tsx
│   │   │   ├── Login.tsx
│   │   │   └── Signup.tsx
│   │   ├── brand/
│   │   │   └── logoBig.tsx
│   │   ├── chat/
│   │   │   ├── Chat-bubble.tsx
│   │   │   ├── chat-header/
│   │   │   │   ├── ChatHeaderAddUser.tsx
│   │   │   │   ├── Chat-header.tsx
│   │   │   │   └── LoadingChat.tsx
│   │   │   ├── Chat.tsx
│   │   │   └── Chat-viewer.tsx
│   │   ├── chat-list/
│   │   │   ├── chat-list-add/
│   │   │   │   └── ChatListAdd.tsx
│   │   │   ├── chat-list-header/
│   │   │   │   ├── AlertDialog.tsx
│   │   │   │   ├── ChatListHeaderAddButton.tsx
│   │   │   │   └── ChatListHeader.tsx
│   │   │   ├── chat-list-item/
│   │   │   │   └── ChatList-Item.tsx
│   │   │   └── Chatlist.tsx
│   │   ├── header/
│   │   │   ├── Branding.tsx
│   │   │   ├── Header.tsx
│   │   │   ├── MobileBranding.tsx
│   │   │   ├── MobileNavigation.tsx
│   │   │   ├── Navigation.tsx
│   │   │   └── Option.tsx
│   │   ├── home/
│   │   │   └── Home.tsx
│   │   ├── Routes.tsx
│   │   └── snackbar/
│   │       └── Snackbar.tsx
│   ├── constants/
│   │   ├── apollo-client.ts
│   │   ├── authenticated.ts
│   │   ├── excluded-routes.ts
│   │   ├── snack.ts
│   │   └── urls.ts
│   ├── gql/
│   │   ├── fragment-masking.ts
│   │   ├── gql.ts
│   │   ├── graphql.ts
│   │   └── index.ts
│   ├── hooks/
│   │   ├── useAddUserToChat.ts
│   │   ├── useCeateMessage.ts
│   │   ├── useChatCreated.ts
│   │   ├── useCreateChat.ts
│   │   ├── useCreateUser.ts
│   │   ├── useGetChat.ts
│   │   ├── useGetMessages.ts
│   │   ├── useGetMessageViewers.ts
│   │   ├── useGetMe.ts
│   │   ├── useGetSingleChat.ts
│   │   ├── useGetUsers.ts
│   │   ├── useLeaveAllChat.ts
│   │   ├── useLogin.ts
│   │   ├── useLogout.ts
│   │   ├── useMessageCreated.ts
│   │   ├── usePatch.ts
│   │   └── useviewMessage.ts
│   ├── index.tsx
│   ├── model/
│   │   ├── Abstract.ts
│   │   └── User.ts
│   ├── react-app-env.d.ts
│   ├── reportWebVitals.ts
│   ├── setupTests.ts
│   └── style.css
├── tsconfig.json
└── yarn.lock
```

ℹ️ Pour gagner du temps, la description des fichiers suivante a été rédigée par un outil d'intelligence artificielle, puis vérifiée par un membre de l'équipe.

#### 🔧 **Fichiers de configuration et métadonnées (à la racine)**

* **`codegen.ts`** : Script de génération automatique de code (probablement via GraphQL Code Generator) pour créer des types TypeScript à partir du schéma GraphQL.
* **`LICENSE`** : Fichier de licence du projet (par exemple, MIT, Apache 2.0, etc.).
* **`package.json`** : Décrit les dépendances, les scripts de développement, et les métadonnées de l'application React.
* **`package-lock.json`** / **`pnpm-lock.yaml`** / **`yarn.lock`** : Fichiers générés automatiquement pour verrouiller les versions exactes des dépendances selon le gestionnaire utilisé (`npm`, `pnpm` ou `yarn`).

---

#### 🌐 **Dossier `public/`**

Contient les fichiers accessibles publiquement (copiés tels quels à la racine du site une fois compilé) :

* **`favicon.ico`**, `logo192.png`, `logo512.png` : Images utilisées pour l’icône du site et l’installation sur mobile.
* **`manifest.json`** : Fichier de configuration pour les Progressive Web Apps (nom, icône, thème...).
* **`robots.txt`** : Indique aux moteurs de recherche ce qu'ils peuvent ou non indexer.
* **`index.html`** : Point d’entrée HTML de l’application React.
* **`img/`** : Images diverses utilisées dans l’interface.

#### 📄 **`README.md`**

Documentation introductive du projet frontend, souvent avec instructions d’installation, démarrage et contribution.

---

#### 🧠 **Code source de l’application : `src/`**

##### 📌 **Fichiers principaux**

* **`index.tsx`** : Point d’entrée React. Monte l’application dans le `index.html`.
* **`App.tsx`** : Composant racine. Définit la structure globale (routes, providers…).
* **`style.css`** : Feuille de style globale de l’application.
* **`reportWebVitals.ts`**, `react-app-env.d.ts` : Fichiers techniques liés à la performance et à l’environnement TypeScript.
* **`setupTests.ts`** : Configuration de l’environnement de tests (souvent avec Jest + Testing Library).

##### 🧩 **Composants : `components/`**

* **`auth/`** : Gestion de l’authentification

  * `Auth.tsx` : Composant global de gestion de session ou de redirections.
  * `Guard.tsx` : Composant de garde de route, protège l’accès à certaines pages.
  * `Login.tsx`, `Signup.tsx` : Formulaires de connexion et d’inscription.

* **`brand/`** : Éléments liés à l’identité visuelle

  * `logoBig.tsx` : Logo principal utilisé dans des vues larges ou sur l’accueil.

* **`chat/`** : Composants relatifs à une discussion active

  * `Chat.tsx` : Vue principale d’un chat.
  * `Chat-bubble.tsx` : Affichage individuel d’un message.
  * `Chat-viewer.tsx` : Affiche les utilisateurs ayant vu un message.
  * `chat-header/` : Entête d’une discussion (titre, boutons…)

    * `ChatHeaderAddUser.tsx` : Ajout d’un utilisateur à un chat.
    * `Chat-header.tsx` : En-tête global de la discussion.
    * `LoadingChat.tsx` : État de chargement du chat.

* **`chat-list/`** : Liste des conversations

  * `Chatlist.tsx` : Composant principal de la liste de chats.
  * `chat-list-add/ChatListAdd.tsx` : Ajouter une nouvelle discussion.
  * `chat-list-header/` : En-tête de la liste (avec bouton d’ajout, titre, etc.).

    * `ChatListHeader.tsx`, `ChatListHeaderAddButton.tsx`, `AlertDialog.tsx`
  * `chat-list-item/ChatList-Item.tsx` : Élément individuel de la liste.

* **`header/`** : Barre de navigation et entête globale

  * `Header.tsx` : En-tête principal.
  * `Navigation.tsx`, `Option.tsx` : Menu de navigation.
  * `Branding.tsx`, `MobileBranding.tsx` : Identité visuelle.
  * `MobileNavigation.tsx` : Navigation mobile.

* **`home/Home.tsx`** : Page d’accueil ou tableau de bord.

* **`snackbar/Snackbar.tsx`** : Affichage de messages contextuels (succès, erreur, etc.).

* **`Routes.tsx`** : Configuration des routes de l’application.

##### 📚 **Constantes : `constants/`**

* `apollo-client.ts` : Configuration du client Apollo GraphQL.
* `authenticated.ts` : Constantes relatives à l’état de connexion.
* `excluded-routes.ts` : Routes exclues de certaines protections ou traitements.
* `snack.ts` : Configuration ou types liés aux messages contextuels.
* `urls.ts` : Définition des chemins internes ou URLs utilisées dans l’application.

##### 🔗 **Requêtes GraphQL : `gql/`**

* `gql.ts`, `graphql.ts` : Requêtes, mutations, fragments GraphQL.
* `fragment-masking.ts` : Sécurité et typage des fragments GraphQL.
* `index.ts` : Point d’entrée des imports GraphQL.

##### 🪝 **Hooks personnalisés : `hooks/`**

Permettent d'encapsuler des appels à Apollo Client ou d’autres effets personnalisés :

* Création : `useCreateChat.ts`, `useCreateUser.ts`, `useCeateMessage.ts`
* Connexion : `useLogin.ts`, `useLogout.ts`
* Récupération de données : `useGetChat.ts`, `useGetMe.ts`, `useGetMessages.ts`, etc.
* Suivi d’événements : `useChatCreated.ts`, `useMessageCreated.ts`, `useviewMessage.ts`
* Autres : `usePatch.ts` (modifications génériques), `useLeaveAllChat.ts`, etc.

##### 🧱 **Modèles : `model/`**

* `Abstract.ts` : Classe ou interface abstraite de base pour les objets métiers.
* `User.ts` : Modèle ou type TypeScript représentant un utilisateur.

---

#### 🛠 **Configuration TypeScript**

* **`tsconfig.json`** : Configuration de TypeScript pour l’ensemble du projet React.

Souhaitez-vous un export de cette structure au format PDF ou Markdown, ou un schéma illustré pour usage documentaire ou présentation technique ?

## 1.2 Diagramme de classes UML

[Diagramme de classes] 
[Explication textuelle du diagramme de classes]

Attributs :
nom (String) : Le nom de l’utilisateur.
idUtilisateur (int) : Un identifiant unique pour différencier les utilisateurs.
Méthodes :
seConnecter() : Permet à l’utilisateur de se connecter au système.
envoyerMessage(destinataire, message) : Envoie un message à un autre utilisateur.
recevoirMessage(expediteur, message) : Reçoit un message d’un autre utilisateur.
rejoindreChat(chat) : Permet de rejoindre un chat temporaire.
quitterChat(chat) : Quitte la discussion.

Attributs :
idChat (int) : Identifiant unique du chat.
participants (ListUtilisateur) : Liste des utilisateurs présents dans le chat.
historique (ListMessage) : Liste des messages échangés.
Méthodes :
ajouterParticipant(utilisateur) : Ajoute un utilisateur au chat.
retirerParticipant(utilisateur) : Retire un utilisateur du chat.
envoyerMessage(expediteur, message) : Envoie un message dans le chat.
supprimerChat() : Supprime le chat lorsque tous les participants sont partis.

Attributs :
contenu (String) : Le texte du message.
heureEnvoi (Date) : L’heure et la date de l’envoi.
expediteur (Utilisateur) : L’utilisateur qui a envoyé le message.

Attributs :
chatsActifs (ListChatTemporaire) : Liste des chats temporaires en cours.
Méthodes :
creerChat(utilisateur) : Crée un nouveau chat et ajoute l’utilisateur.
supprimerChat(chat) : Supprime un chat vide.
diffuserMessage(chat, message) : Envoie un message à tous les participants du chat.

Un Utilisateur peut participer à plusieurs chats temporaires.
Un ChatTemporaire contient plusieurs messages.
Le ServeurChat gère plusieurs chats temporaires.
Un Utilisateur utilise le ServeurChat pour rejoindre un chat.

# 2. Schémas, diagrammes et infos
![Submarine UML](https://raw.githubusercontent.com/Durionleponey/Submarine/dev/wiki/uml.png)


## 2.1 Diagrammes liés à la base de données

### Schéma EA / relationnel de la base de données

Même si on utilise MongoDB (qui est une base NoSQL), on a quand même modélisé notre base en suivant la méthode entité-association (EA), ce qui nous a aidés à bien réfléchir à la structure des données.

Voici les principales entités qu’on retrouve dans l’application :

- **Utilisateur** : contient un id, un nom/pseudo et un mot de passe. C’est l’entité centrale, car tout part d’un utilisateur.
- **ChatTemporaire** : représente une discussion. Il contient une liste de participants (références vers des utilisateurs) et une liste de messages.
- **Message** : contient le texte, la date d’envoi, et l’expéditeur. Il appartient toujours à un seul chat.

Même si ce n’est pas une base relationnelle, on a organisé les données comme ça dans MongoDB :
- Une collection `users` pour les utilisateurs
- Une collection `chats` qui contient les participants et un `chatId`
- Une collection `messages` qui contient les messages avec une référence vers le `chatId` et l’auteur

Ce modèle est simple, mais il est déjà assez flexible pour nos besoins actuels (et permettrait plus tard d’ajouter des pièces jointes, des statuts de lecture, etc.).

---

## 2.2 Résumé du fonctionnement général de l'application


L’application Submarine fonctionne comme une messagerie sécurisée accessible via une interface web. Elle repose sur une architecture classique **frontend / backend / base de données**, avec une communication via **GraphQL**.

L’objectif est d’offrir une expérience fluide et rapide à l’utilisateur, tout en respectant sa vie privée (pas de numéro).

### Parcours utilisateur type

1. L’utilisateur accède à la page d’accueil.
2. Il peut s’inscrire en choisissant juste un pseudonyme et un mot de passe.
3. Une fois connecté, il arrive sur la liste de ses discussions.
4. Il peut se faire ajouter dans une discussion existante ou en créer une nouvelle.
5. Il peut envoyer des messages, qui apparaissent en temps réel dans la discussion.


### Échange de données

L’envoi, la réception et la suppression de messages se font **via des mutations GraphQL**. Le frontend utilise **Apollo Client** pour envoyer ces requêtes au backend, qui est développé avec **NestJS**.  
Le backend vérifie la validité des requêtes (authentification JWT) et interagit avec **MongoDB** pour lire ou écrire les données.





## 2.3 Autres diagrammes de fonctionnement et d'architecture (ou autres informations utiles)
/

# 3. Frontend

## 3.1 Organisation du code

![image](https://github.com/user-attachments/assets/db26f720-6fef-4894-b6a2-d333c74c243f)


## 3.2 Apparence

![image](https://github.com/user-attachments/assets/7a6c6d4f-d2ff-47ac-9e08-bc44fa431bbc)
