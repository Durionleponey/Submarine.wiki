# Résumé coaching 5.a
```diff
+ Qu'avez vous comme données dans Firebase ? Quel est le format ?
+ Comment enregistrez-vous les données ? A la main ? Avec l'application ? Avec le projet d'électronique ?
+ Comment récupérez-vous les données 
```

## 1. Données dans Firebase

Dans Firebase, nous stockons les données capturées par notre module de **hotspot de phishing** (dans le cadre d’un **exercice à but pédagogique et préventif**).  
Les données sont enregistrées dans **Cloud Firestore**, sous forme de **documents JSON**.

Exemple de structure :

```json
{
  "username": "testuser",
  "password": "123456",
  "timestamp": "2025-06-10T12:45:00Z",
}
```
## 2. Enregistrement de données
Les données sont automatiquement envoyées à Firebase depuis le projet d’électronique.

Scénario :

L’utilisateur se connecte à un hotspot Wi-Fi généré par notre microcontrôleur Pi Pico W.

Il est redirigé vers une fausse page de connexion.

Lorsqu’il saisit des identifiants, ces données sont :

validées en frontend (JavaScript simple),

puis envoyées à Firebase via une requête HTTP.

Il n'y a aucune manipulation manuelle : tout est fait automatiquement lors de la soumission du formulaire.

## 3. Récupération de données
via ce [lien](https://electronique-4d008-default-rtdb.europe-west1.firebasedatabase.app/](https://console.firebase.google.com/u/0/project/electronique-4d008/database/electronique-4d008-default-rtdb/data/~2F)
## 4. Infos utiles pour comprendre le travail effectué et l'utilisation de Firebase au sein de votre projet