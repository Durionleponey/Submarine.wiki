# Résumé coaching 6.b
```diff
ORGANISATION DU GROUPE [A COMPLETER CI-DESSOUS]
+ Le groupe présente sur le wiki la manière dont le groupe s'organise : planification des échanges et rencontres, déroulement et timing des réunions et séances de travail, outils de communication utilisés, …
+ Le groupe applique au quotidien l'organisation décrite dans le wiki
+ L'ambiance est bonne dans le groupe et chacun a l'occasion de s'exprimer et de s'investir.

WIKI ET COACHING [A VERIFIER]
+ Le wiki est correctement complété au fur et à mesure
+ Les coachings sont bien préparés à l'avance, pour rapidement présenter les points prioritaires du jour et poser les bonnes questions
+ Le fichier de suivi est bien complété par tous les membres du groupe avant chaque coaching
+ La bibliographie est bien présentée, présente des liens intéressants et montre que les étudiants se sont bien documentés. 
+ Les ressources sont directement référencées dans le texte lorsque cela fait sens. 
+ Le groupe n'attend pas : s'il a des questions techniques, il les pose d'abord directement sur le chat.

GIT [A VERIFIER]
+ Le groupe applique concrètement le workflow git prévu

GESTIONNAIRE DE TACHES [A COMPLETER CI-DESSOUS ET VERIFIER]
+ Les colonnes du gestionnaire de tâches sont appropriées (Backlog, todo, doing, to review, Done...)
+ Les tâches dans le gestionnaire sont appropriées et dans le bon état
+ Chacun s'assigne lui-même ses tâches et les place dans les bonnes colonnes.
+ Tout travail réalisé par un étudiant se trouve bien en tant que tâche dans le gestionnaire.
+ On peut facilement faire la différence entre les US et les tâches techniques ou autres.

TEMPS [A VERIFIER]
+ Pour ce projet il est possible de savoir combien de temps a été passé sur quelles parties du projet (backend, DB, API, frontend, test, analyse, + + + réunion, formation, rédaction, ...)
+ Il est possible de savoir combien de temps chaque membre a travaillé sur le projet.

OUTILS communication, développement, partage et autres [A COMPLETER CI-DESSOUS]
+ Le groupe présente les outils qu'il utilise pour communiquer, partager des fichiers, assurer les réunions, etc…
+ Le groupe présente les outils qu'il utilise pour développer
+ Le groupe présente éventuellement d'autres outils utilisés et présente leur utilisation

QUALITE DU CODE [A COMPLETER CI-DESSOUS]
+ Un linter est connu, utilisé et maitrisé
+ Une convention de codage a été définie et documentée sur le wiki
+ Le code respecte la convention de codage, le style est uniforme
+ Le code respecte les bonnes pratiques de programmation (nommage des variables, limitation du niveau d'imbrication, etc.)
+ Le code est adéquatement documenté, éventuellement selon la programmation par contrat (pré/post conditions)
+ Le code est lisible et facilement compréhensible par un développeur non impliqué dans le projet
+ Le groupe a mis en place des reviews de code systématiques et peut le démontrer
```

# 1. Organisation du groupe
Notre groupe s’organise de manière souple mais efficace. Nous nous retrouvons en présentiel environ 1 fois par semaine (à l’EPHEC) pour des sessions de travail collaboratif. En plus de cela, nous avons des échanges fréquents via Discord pour les discussions rapides, les partages de code, ou les urgences.
Les tâches sont planifiées directement dans le gestionnaire de projet GitHub, où chacun s’assigne des tâches à réaliser selon ses compétences.


# 2. Ambiance dans le groupe

La répartition du travail n’a pas été équilibrée entre les membres du groupe, ce qui a pu impacter l’ambiance générale. Malgré cela, nous avons réussi à maintenir une bonne entente.



# 3. Outils utilisés


## 3.1 Gestionnaire de tâches

Nous avons utilisé le gestionnaire de projets intégré à GitHub. Les colonnes sont organisées en Backlog, To do, In progress, To review et Done. Chaque tâche est associée soit à une User Story, soit à une tâche technique. Les membres du groupe s'assignent eux-mêmes les tâches selon leurs compétences et leur disponibilité. En cours de projet, nous avons simplifié certaines colonnes pour plus de clarté.

## 3.2 Gestionnaire de temps

Nous n’avons pas utilisé d’outil de time-tracking dédié, mais chaque membre a indiqué dans le fichier de suivi hebdomadaire le temps estimé et le temps réellement passé par tâche. Cela permet de suivre l’évolution et d’avoir une idée des efforts fournis par chacun.

## 3.3 Outils de communication et de partage

La communication principale s’est faite via Discord, avec un salon par thème (backend, frontend, bugs, etc.).

## 3.4 Outils de développement

Nous avons principalement utilisé Visual Studio Code comme IDE, avec des extensions comme Prettier et ESLint pour le formatage et la vérification du code. GitHub a été utilisé pour le versioning, avec des branches dédiées par fonctionnalité.

## 3.5 Autres outils

Nous avons utilisé Figma pour concevoir les maquettes du frontend. Cet outil a permis de partager rapidement une vision commune de l’interface avant le développement.


# 4. Qualité du code

Nous avons défini une convention de nommage des fichiers, des variables et des fonctions, inspirée des standards JavaScript/TypeScript. Ces conventions ont été décrites dans le wiki pour assurer la cohérence entre les membres du groupe.
Un linter (ESLint) a été configuré dès le début du projet et utilisé en combinaison avec Prettier pour garder un code propre et lisible.
Le code est commenté aux endroits critiques, en suivant l’approche de documentation minimale mais utile. Globalement, l’objectif a été de rendre le code compréhensible par un développeur extérieur au projet.