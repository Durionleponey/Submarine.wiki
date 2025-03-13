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

[Schémas EA / Relationnel de la DB]
[Texte expliquant les diagrammes et justifiant les choix de conception]

## 2.2 Résumé du fonctionnement général de l'application (idéalement avec un schéma)

## 2.3 Autres diagrammes de fonctionnement et d'architecture (ou autres informations utiles)

# 3. Frontend

## 3.1 Organisation du code

[Présentation de la structure/hiérarchie des fichiers et dossiers du code source du frontend]

## 3.2 Apparence

[Quelques screenshots pour montrer le résultat + discussion sur l'évolution depuis les premières maquettes]

