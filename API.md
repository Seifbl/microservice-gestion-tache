# Référence API — MS-Projet

Tous les endpoints sont accessibles **via l'API Gateway sur le port 8888**.
Format des réponses : **JSON**.

```
Base URL : http://localhost:8888
```

---

## Conventions

- **Codes HTTP** : 200 OK, 201 Created, 204 No Content, 400 Bad Request, 404 Not Found, 500 Internal Error
- **Format des erreurs** :
  ```json
  {
    "timestamp": "2026-05-01T10:41:14.651",
    "status": 404,
    "message": "Projet not found: 5"
  }
  ```
- **Format de validation échouée** (400) :
  ```json
  {
    "timestamp": "...",
    "status": 400,
    "message": "Validation failed",
    "fields": {
      "nom": "must not be blank",
      "dateDebut": "must not be null"
    }
  }
  ```

---

## 1. Projets

### 1.1 Lister tous les projets

```http
GET /api/projets
GET /api/projets?statut=EN_COURS
GET /api/projets?statut=EN_COURS&priorite=HAUTE&chefId=1
```

**Réponse 200** :
```json
[
  {
    "id": 1,
    "nom": "Refonte plateforme",
    "description": "Migration vers microservices",
    "dateDebut": "2026-01-15",
    "dateFinPrevue": "2026-06-30",
    "dateFinReelle": null,
    "statut": "EN_COURS",
    "priorite": "HAUTE",
    "budget": 50000.0,
    "chefProjetId": 1
  }
]
```

### 1.2 Détail d'un projet

```http
GET /api/projets/{id}
```

**Réponse 200** : un seul projet.
**404** si l'ID n'existe pas.

### 1.3 Créer un projet

```http
POST /api/projets
Content-Type: application/json

{
  "nom": "Nouveau projet",
  "description": "Description optionnelle",
  "dateDebut": "2026-05-01",
  "dateFinPrevue": "2026-09-30",
  "statut": "PLANIFIE",
  "priorite": "HAUTE",
  "budget": 25000,
  "chefProjetId": 1
}
```

**Champs obligatoires** : `nom`, `dateDebut`, `dateFinPrevue`.
Si `statut` non fourni → défaut `PLANIFIE`.
Si `priorite` non fournie → défaut `MOYENNE`.

**Effet de bord** : publie un event `projet.created` sur RabbitMQ.

**Réponse 201** : le projet créé avec son `id`.

### 1.4 Modifier un projet

```http
PUT /api/projets/{id}
Content-Type: application/json

{ ... même format que POST ... }
```

**Réponse 200** : le projet mis à jour.
**404** si l'ID n'existe pas.

### 1.5 Supprimer un projet

```http
DELETE /api/projets/{id}
```

**Réponse 204** : succès, sans body.
**404** si l'ID n'existe pas.

> Cascade : les phases du projet sont supprimées en même temps.

---

## 2. Phases

### 2.1 Lister les phases d'un projet

```http
GET /api/projets/{projetId}/phases
```

**Réponse 200** :
```json
[
  {
    "id": 1,
    "nom": "Conception",
    "ordre": 1,
    "dateDebut": "2026-01-15",
    "dateFin": "2026-02-15",
    "pourcentageAvancement": 30.0,
    "projetId": 1
  }
]
```

### 2.2 Créer une phase

```http
POST /api/projets/{projetId}/phases
Content-Type: application/json

{
  "nom": "Tests integration",
  "ordre": 2,
  "dateDebut": "2026-05-15",
  "dateFin": "2026-06-15",
  "pourcentageAvancement": 0
}
```

**Champs obligatoires** : `nom`.

### 2.3 Modifier une phase

```http
PUT /api/phases/{phaseId}
```

### 2.4 Supprimer une phase

```http
DELETE /api/phases/{phaseId}
```

---

## 3. KPI

### 3.1 Calcul temps réel

```http
GET /api/kpi/projets/{projetId}
```

**Action interne** : appelle via OpenFeign le microservice `ms-tache` pour récupérer les tâches du projet, puis calcule.

**Réponse 200** :
```json
{
  "projetId": 1,
  "dateCalcul": "2026-05-01T10:26:15.193",
  "tauxAvancement": 65.0,
  "delaiMoyenTaches": 12.5,
  "nbTachesEnRetard": 2,
  "nbTachesTotal": 10,
  "nbTachesTerminees": 6
}
```

> Si `ms-tache` est indisponible : retourne des valeurs à 0 (résilience), pas d'erreur.

### 3.2 Historiser un snapshot

```http
POST /api/kpi/projets/{projetId}/snapshot
```

Calcule + persiste un `KpiSnapshot`.
**Réponse 200** : le snapshot sauvegardé avec son `id`.

### 3.3 Historique des snapshots

```http
GET /api/kpi/projets/{projetId}/historique
```

**Réponse 200** : liste des snapshots du plus récent au plus ancien.

---

## 4. Routes du Gateway

Le `api-gateway/application.yml` définit ces routes :

| Préfixe | Cible (Eureka) |
|---|---|
| `/api/projets/**` | `ms-projet` |
| `/api/phases/**` | `ms-projet` |
| `/api/kpi/**` | `ms-projet` |
| `/api/taches/**` | `ms-tache` *(à venir)* |
| `/api/users/**` | `ms-user` *(à venir)* |

---

## 5. Codes d'erreur récapitulatif

| Code | Quand |
|---|---|
| 200 | OK (GET, PUT) |
| 201 | Created (POST) |
| 204 | No Content (DELETE réussi) |
| 400 | Validation échouée (`@NotBlank`, `@NotNull`, etc.) |
| 404 | Ressource introuvable |
| 500 | Erreur serveur (DB, etc.) |

---

## 6. Exemples curl prêts à copier-coller

```bash
# Lister
curl http://localhost:8888/api/projets

# Créer
curl -X POST http://localhost:8888/api/projets \
  -H "Content-Type: application/json" \
  -d '{"nom":"Mon projet","dateDebut":"2026-05-01","dateFinPrevue":"2026-12-31"}'

# Calcul KPI
curl http://localhost:8888/api/kpi/projets/1

# Historique KPI
curl http://localhost:8888/api/kpi/projets/1/historique

# Modifier
curl -X PUT http://localhost:8888/api/projets/1 \
  -H "Content-Type: application/json" \
  -d '{"nom":"Renomme","dateDebut":"2026-01-15","dateFinPrevue":"2026-07-30","priorite":"CRITIQUE"}'

# Supprimer
curl -X DELETE http://localhost:8888/api/projets/1
```
