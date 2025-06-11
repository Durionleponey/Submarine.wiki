# Résumé coaching 9
```diff
ANALYSE DE SECURITE
+ Le groupe a effectué et documenté sur le wiki une analyse de sécurité correcte, en identifiant les biens à protéger et en estimant les menaces et les risques associés.
+ Le groupe a identifié des contre-mesures adéquates pour l'ensemble des menaces identifiées.  
+ Le groupe connait et documente les limites de son travail de sécurisation (risques résiduels, …)
+ Le groupe a réfléchi au suivi des aspects sécurité du projet tout au long du cycle de vie du projet
+ Un diagramme de flux de données est attendu
	
SECURISATION	
+ Le groupe a mis en place les éléments de sécurité demandés dans le cadre du cours. Le groupe justifie et implémente correctement les mesures de sécurité au niveau du serveur (Utilisation https, version à jour / patchée, réflexion sur le hardening du serveur -par ex : pas d’autre port ouvert-, gestion des connexions et sessions, disponibilité, …), au niveau logiciel ( Librairies / Framework utilisés à jour, XSS, SQLi,gestion/stockage des mots de passe, ... ) et de la DB ( Inaccessible de l’extérieur, permissions / rôles définis adéquatement, backup, …)
	
VALIDATION DE LA SECURITE
+ Les étudiants ont utilisé des outils extérieurs pour valider la sécurisation de leur site, et présentent les résultats sur le wiki
+ Les étudiants ont compris, interprété et pris en compte les retours donnés par les outils extérieurs et corrigé les failles de sécurité éventuellement identifiées
	
ASPECTS LEGAUX	
+ Le wiki présente les contraintes légales auquel est soumis le site web (notamment RGPD)
+ Le wiki présente ce qui a été mis en place, ou aurait dû être mis en place, pour respecter le prescrit légal (traitement des données, backup, …)

```
## 1. Analyse de la sécurité

### 1.1 Biens à protéger

- **Le code** : il contient la logique métier, les clés API et les informations sensibles liées à l’authentification. → Confidentialité & intégrité.
- **La base de données** : elle contient des données utilisateurs. Il faut la protéger contre les pertes, les fuites et les modifications malveillantes. → Confidentialité, intégrité & disponibilité.
- **Le serveur (VPS)** : il héberge les services essentiels. Une compromission mettrait en péril l’ensemble de l’infrastructure. → Disponibilité, intégrité, confidentialité.

### 1.2 Risques

| Élément        | Menace                                | Probabilité | Impact | Risque         |
|----------------|----------------------------------------|--------------|--------|----------------|
| Code           | Faille XSS ou injection GraphQL        | Moyenne      | Élevé  | Élevé          |
| Base de données| Accès non autorisé ou perte de données | Moyenne      | Élevé  | Élevé          |
| Serveur        | Ports ouverts ou mises à jour absentes | Faible       | Élevé  | Moyen          |

### 1.3 Contre-mesures

- **XSS / Injection**  
  → Validation côté frontend + backend des entrées utilisateur.  
  → Utilisation de types forts via GraphQL (implémentée).

- **Base de données**  
  → Accès uniquement depuis le backend (réseau isolé `db_net`)  
  → Mots de passe stockés en hash (implémenté avec bcrypt).  
  → Backup local automatisé (non encore en place).

- **Serveur (VPS)**  
  → Accès SSH restreint par fail2ban.  
  → Services exposés uniquement sur les ports nécessaires (80/443).  
  → Certificats SSL via Let’s Encrypt (renouvellement automatique activé).

### 1.4 Suivi de la sécurisation

- **Surveillance** : Consultation régulière des logs Nginx, Fail2Ban, GraphQL, etc.  
- **Maintenance** : Les mises à jour de sécurité sont faites manuellement toutes les semaines.  
- **Responsable** : L’un des membres du groupe suit les alertes sur les vulnérabilités connues des paquets utilisés.  
- **Interprétation** : Aucune alerte critique détectée à ce jour.

### 1.5 Diagramme de flux de données

_(À insérer ici ou en image sur le wiki — représentant les échanges : client ⇄ Nginx ⇄ API ⇄ DB)_

---

## 2. Sécurisation

- HTTPS en place via Let’s Encrypt.  
- Ports restreints au strict minimum.  
- Configuration Fail2ban pour SSH.  
- Base de données isolée dans un réseau Docker privé (`db_net`).  
- Pas de données de production exposées sur l’extérieur.  
- Pas de mot de passe en clair : usage de `bcrypt`.  


---

## 3. Validation de la sécurité

- Tests manuels via Burp Suite pour détecter des injections et comportements suspects.  
- Postman utilisé pour tester des cas limites et vérifier les erreurs HTTP.  
- Aucune faille critique identifiée durant nos tests internes.  
- Certains headers de sécurité sont encore absents (ex. `Content-Security-Policy`), à améliorer.

---

## 4. Cadre légal

### 4.1 Contraintes légales

- Respect du **RGPD** : traitement des données personnelles (localisation, identifiants, etc.).
- Obligation d’informer les utilisateurs sur la finalité des données collectées.

### 4.2 Mise en œuvre de ces contraintes


- L’application utilise des **cookies** pour la gestion de session (authentification, token, etc.) uniquement vable sur notre site en https.
![image](https://github.com/user-attachments/assets/67aef6a1-ad9f-47e8-b7fe-09ac2a10b89d)

- Aucun cookie tiers n’est utilisé (pas de tracking ou publicité). 
- Données stockées localement sans transfert externe.  
- Utilisation uniquement des données strictement nécessaires (pas d’email, pas de téléphone).  
- Consentement implicite à l’utilisation du service (à améliorer via un bandeau d'information RGPD).

---

## 5. Bilan et limites

- **Points positifs** :
  - Bonne séparation des services via Docker.
  - Ports sécurisés, services à jour.
  - Pas de mot de passe stocké en clair.

- **Limites** :
  - Absence de tests de sécurité automatisés.
  - Pas de backup automatisé à distance.
  - Headers de sécurité partiellement configurés.

- **Améliorations à envisager** :
  - Ajouter un système de monitoring automatisé.
  - Mettre en place des backups distants et chiffrés.
  - Ajouter une politique de sécurité HTTP plus stricte.








