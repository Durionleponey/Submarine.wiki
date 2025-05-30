# Résumé coaching 5.a
```diff
+ Les choix de conception de l'API sont expliqués sur le Wiki : Ressources exposées, choix de nommage, technologie utilisée… Les noms et conventions utilisés sont cohérents.
+ La documentation de l'API est accessible depuis le Wiki.  Elle est claire et bien organisée. 
"Pour chaque ressource, une section détaille au moins : 
* la description de la ressource
* les endpoints associés et les méthodes pour y accéder
* les éventuels paramètres disponibles
* un exemple de requête
* un exemple de réponse"
+ L'API respecte globalement les principes REST
+ Le groupe peut présenter un exemple fonctionnel de endpoint de l'API (par ex. avec curl).  Tous les étudiants peuvent en expliquer le fonctionnement.  
+ Le groupe utilise un outil adéquat dédié pour tester son API lors du développement

```
## 1. Choix de conception pour l'API
Nous avons utilisé GraphQL pour la majorité du projet en raison de sa flexibilité, idéale pour gérer des requêtes variées et fréquentes. Cependant, nous avons opté pour une API REST pour le login, car cette opération est simple, standardisée et ne nécessite pas la souplesse de GraphQL.

## 2. Documentation de l'API

### GraphQL

#### Abstract interface

```graphql

export interface Abstract {
    _id: string;
}


```

#### User interface

```graphql

export interface User extends Abstract{
    email: string;
}

```

#### CreateChatInput interface

```graphql

export type CreateChatInput = {
  isPrivate: Scalars['Boolean']['input'];
  name?: InputMaybe<Scalars['String']['input']>;
  userIds?: InputMaybe<Array<Scalars['String']['input']>>;
};


```

#### CreateMessage type

```graphql

export type CreateMessageInput = {
  chatId: Scalars['String']['input'];
  content: Scalars['String']['input'];
};

```

### Queries

```graphql

users: [User!]!

type User {
_id: ID!
email: String!
password: String!
}

user(
id: String!
): User!

type User {
_id: ID!
email: String!
password: String!
}

userMail(
email: String!
): User!

type User {
_id: ID!
email: String!
password: String!
}


me: User!

type User {
_id: ID!
email: String!
password: String!
}



chatss: [Chat!]!

type Chat {
_id: ID!
userId: String!
isPrivate: Boolean!
userIds: [String!]!
name: String
}

chat(
_id: String!
): Chat!

type Chat {
_id: ID!
userId: String!
isPrivate: Boolean!
userIds: [String!]!
name: String
}

```

### Mutation

```graphql


createUser(
createUserInput: CreateUserInput!
): User!


type User {
_id: ID!
email: String!
password: String!
}

export class CreateUserInput {


  @Field()
  @IsEmail()
  email: string;

  @Field()
  @IsStrongPassword()
  password: string;
}



updateUser(
updateUserInput: UpdateUserInput!
): User!

type User {
_id: ID!
email: String!
password: String!
}

UpdateUserInput extends CreateUserInput {
}

removeUser: User!

type User {
_id: ID!
email: String!
password: String!
}

createChat(
createChatInput: CreateChatInput!
): Chat!

type Chat {
_id: ID!
userId: String!
isPrivate: Boolean!
userIds: [String!]!
name: String
}

updateChat(
updateChatInput: UpdateChatInput!
): Chat!

type Chat {
_id: ID!
userId: String!
isPrivate: Boolean!
userIds: [String!]!
name: String
}


removeChat(
id: Int!
): Chat!

type Chat {
_id: ID!
userId: String!
isPrivate: Boolean!
userIds: [String!]!
name: String
}


create(
CreateMessageInput: CreateMessageInput!
): Message!

type Message {
_id: ID!
content: String!
createdAt: DateTime!
userId: String!
}


## 3. Outils utilisés pour développer et tester l'API 

Postman, mongodbcompass & graphQL playground.