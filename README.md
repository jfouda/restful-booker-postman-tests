# Tests API Restful-Booker avec Postman

Suite de tests automatisés couvrant le cycle de vie complet (CRUD) d'une réservation sur l'API d'entraînement [Restful-Booker](https://restful-booker.herokuapp.com).

Projet réalisé dans le cadre de mon apprentissage des tests API.

## Contenu du dépôt

| Fichier | Rôle |
|---|---|
| `restful-booker.postman_collection.json` | La collection Postman : requêtes, scripts et assertions |
| `restful-booker.postman_environment.json` | L'environnement : variables `baseUrl`, `token`, `bookingid` |

## Scénario testé

Les requêtes s'enchaînent dans cet ordre, chacune réutilisant les données de la précédente :

| # | Requête | Objectif | Statut attendu |
|---|---|---|---|
| 1 | `GET /ping` | Vérifier que l'API est disponible (health check) | 201 |
| 2 | `POST /auth` | Obtenir un token, stocké automatiquement dans `{{token}}` | 200 |
| 3 | `POST /booking` | Créer une réservation, ID stocké dans `{{bookingid}}` | 200 |
| 4 | `GET /booking/{{bookingid}}` | Vérifier que les données ont bien été enregistrées | 200 |
| 5 | `GET /booking?firstname=…&lastname=…` | Retrouver la réservation par recherche | 200 |
| 6 | `PUT /booking/{{bookingid}}` | Modifier entièrement la réservation (authentifié) | 200 |
| 7 | `PATCH /booking/{{bookingid}}` | Modifier un seul champ et vérifier que les autres sont conservés | 200 |
| 8 | `DELETE /booking/{{bookingid}}` | Supprimer la réservation (authentifié) | 201 |
| 9 | `GET /booking/{{bookingid}}` | Prouver que la réservation n'existe plus | 404 |

## Techniques utilisées

- **Variables d'environnement** pour l'URL de base, le token et l'ID de réservation
- **Scripts Post-response** pour récupérer le token et l'ID automatiquement d'une requête à l'autre
- **Assertions** (`pm.test`) sur les codes de statut et le contenu des réponses
- **Tests négatifs** : mauvais identifiants, modification sans token
- **Collection Runner** pour exécuter tout le parcours en un clic

## Lancer les tests

### Avec Postman

1. Importer les deux fichiers JSON dans Postman (**Import**)
2. Sélectionner l'environnement **Restful-Booker** en haut à droite
3. Sur la collection : **…** → **Run collection** → **Run**

### En ligne de commande avec Newman

```bash
npm install -g newman
newman run restful-booker.postman_collection.json -e restful-booker.postman_environment.json
```

## Anomalies relevées

Restful-Booker contient des défauts volontaires. Ceux identifiés pendant les tests :

| Requête | Attendu | Obtenu | Gravité |
|---|---|---|---|
| `POST /auth` avec mauvais mot de passe | 401 Unauthorized | 200 OK avec `{"reason": "Bad credentials"}` | Majeure : un client peut interpréter l'échec comme un succès |
| `POST /booking` | 201 Created | 200 OK | Mineure : non-respect des conventions REST |
| `DELETE /booking/{id}` | 200 OK ou 204 No Content | 201 Created | Mineure : code trompeur |
| `PUT /booking/{id}` sans token | 401 Unauthorized | 403 Forbidden | Mineure : confusion entre 401 et 403 |

Les assertions de la collection reflètent le comportement **actuel** de l'API, afin que la suite reste verte ; les écarts avec les conventions sont documentés ci-dessus.

## Remarques

- Les identifiants utilisés (`admin` / `password123`) sont les identifiants de démonstration publics fournis par Restful-Booker.
- L'API est publique et partagée : elle peut être temporairement indisponible (503) ou réinitialisée. Le token expire au bout d'un certain temps ; exécuter la collection dans l'ordre garantit un token valide.

## Pistes d'amélioration

- Tests pilotés par les données (fichier CSV)
- Validation du schéma JSON des réponses
- Assertions sur le temps de réponse
- Exécution automatique via GitHub Actions
