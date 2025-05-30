# 6.a Déploiement

> - Le groupe a pu mettre en ligne l'application développée dans son état actuel.  
> - Le groupe peut expliquer ce qu'il a dû faire pour héberger et déployer, et justifier les choix.  
> - Le groupe présente sur le wiki le choix qui a été posé pour héberger l'application web : fournisseur, configuration matérielle, prix, garantie, plateforme logicielle, …  
> - Le groupe présente sur le wiki la configuration du serveur utilisée et la justifie.  
> - Les étudiants présentent sur le wiki la manière dont le code est déployé en production : moment, étapes, outils et protocoles utilisés, …   
> - Le groupe explique dans le wiki l'automatisation (CI/CD) qui aurait été mis en place.

## 1. Choix du serveur d'hébergement

Notre serveur est actuellement hébergé sur un VPS chez OVH. Ce choix est justifié par le fait qu'avec nos cours d'administration, de petits VPS ont été mis à notre disposition à des fins pédagogiques. Le choix de l'un de ceux-ci nous évite d'avoir soit recours à un fournisseur tiers que nous ne connaissions pas ou bien de devoir avoir notre propre machine physique que l'on exposerait à internet depuis un réseau domestique, ce qui peut venir avec son lot de problèmes en cas de faille de sécurité.

L'application peut être accédée depuis un navigateur via l'URL "ephec.online", ayant été achetée pour l'occasion.

Toute l'infrastructure de Submarine fait appel à des conteneurs Docker. Il y a un pour :
- Le frontend ;
- Le backend ;
- La base de données ;
- Le reverse proxy.

La méthode de déploiement est relativement simple. Il suffit d'aller puiser le code de la branche main sur le repository GitHub et le mettre sur le VPS, après quoi des images sont construites sur base du code et le tout est finalement lancé par un fichier docker-compose.yml à exécuter.

## 2. Technique de déploiement

[Schéma + explication de la méthodologie de déploiement du code sur le serveur.  Quand le code est-il déployé/mis à jour?  Quelles sont les étapes?  Les outils utilisés?  Avez-vous mis de l'automatisation en place? ]

Voici la structure de fichiers allant jusqu'à deux sous-niveaux telle que présente sur notre serveur :

```
submarine
├── back
│   ├── Dockerfile
│   ├── package.json
│   ├── pnpm-lock.yaml
│   ├── src
│   └── tsconfig.json
├── build_push.sh
├── docker-compose.yml
├── front
│   ├── build
│   ├── default.conf
│   └── Dockerfile
├── mongo
├── nginx.conf
└── reverse
    ├── default.backup
    ├── default.conf
    ├── default.conf.save
    └── Dockerfile
```

Le contenu des répertoires "front" et "back" provient majoritairement du repository GitHub. Les fichiers propres à Docker (Dockerfile...) ont quant à eux été édités manuellement, tout comme les fichiers des autres services comme le reverse proxy.

## 4. Automatisation (CI/CD)

Aucune automatisation pour la mise à jour du code de l'application n'a été implantée. Si cela devait se faire, un l'outil git propose les "actions" permettant de le faire.