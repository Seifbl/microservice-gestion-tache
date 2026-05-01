# Résultats de tests — MS-Projet

Tests exécutés en local le **2026-05-01** sur Windows 11, JDK 25, Maven 3.9.14, Docker 29.2.

## 1. Build

```
[INFO] taskplatform-parent ........ SUCCESS [  0.264 s]
[INFO] eureka-server .............. SUCCESS [  4.352 s]
[INFO] api-gateway ................ SUCCESS [  1.361 s]
[INFO] ms-projet .................. SUCCESS [  4.062 s]
[INFO] BUILD SUCCESS
[INFO] Total time:  10.465 s
```

## 2. Démarrage

| Service | Port | Status |
|---|---|---|
| RabbitMQ (Docker) | 5672 / 15672 | ✅ UP |
| Eureka Server | 8761 | ✅ UP |
| API Gateway | 8888 | ✅ UP, registered in Eureka as `API-GATEWAY` |
| MS-Projet | 8081 | ✅ UP, registered in Eureka as `MS-PROJET` |

Eureka vérification :
```
<name>API-GATEWAY</name>
<name>MS-PROJET</name>
```

## 3. Tests fonctionnels (via Gateway port 8888)

### 3.1 GET projets (lecture)

| Requête | HTTP | OK |
|---|---|---|
| `GET /api/projets` | 200 | ✅ retourne 3 projets seedés |
| `GET /api/projets/1` | 200 | ✅ |
| `GET /api/projets?statut=EN_COURS&priorite=HAUTE` | 200 | ✅ filtre fonctionnel |
| `GET /api/projets/9999` | 404 | ✅ `{"message":"Projet not found: 9999",...}` |

### 3.2 POST/PUT/DELETE projets

| Requête | HTTP | Effet |
|---|---|---|
| `POST /api/projets` | 201 | ✅ projet 4 créé |
| `PUT /api/projets/1` | 200 | ✅ "Refonte plateforme" → "Refonte plateforme v2" |
| `DELETE /api/projets/4` | 204 | ✅ |
| `GET /api/projets/4` (après delete) | 404 | ✅ |

### 3.3 Phases

| Requête | HTTP | OK |
|---|---|---|
| `POST /api/projets/1/phases` | 201 | ✅ phase id=1 créée |
| `GET /api/projets/1/phases` | 200 | ✅ retourne la phase |

### 3.4 KPI (fonctionnalité métier centrale)

| Requête | HTTP | OK |
|---|---|---|
| `GET /api/kpi/projets/1` | 200 | ✅ retourne KPI calculé (vide car ms-tache non démarré) |
| `POST /api/kpi/projets/1/snapshot` | 200 | ✅ snapshot id=1 historisé |
| `GET /api/kpi/projets/1/historique` | 200 | ✅ retourne 1 snapshot |

Réponse `GET /api/kpi/projets/1` :
```json
{
  "projetId": 1,
  "dateCalcul": "2026-05-01T10:26:15.193",
  "tauxAvancement": 0.0,
  "delaiMoyenTaches": 0.0,
  "nbTachesEnRetard": 0,
  "nbTachesTotal": 0,
  "nbTachesTerminees": 0
}
```

> Note : valeurs à 0 car ms-tache n'est pas démarré (légitime, MS coéquipier inconnu). Le service est tolérant et ne crashe pas.

## 4. Communications inter-MS

### 4.1 OpenFeign (synchrone)

✅ `KpiService.computeKpi()` appelle `TacheClient.findByProjetId()` via Feign + Eureka.
✅ Indispo de ms-tache → log warning + KPI vide retourné (résilience).

### 4.2 RabbitMQ (asynchrone)

**Exchanges déclarés :**
```
amq.fanout  fanout
amq.topic   topic
taskplatform.exchange   topic   ← le nôtre
```

**Queues déclarées :**
```
projet.events.queue   3 messages
tache.events.queue    0 messages
```

**Events publiés (extraits log ms-projet) :**
```
INFO  ProjetEventPublisher : Publishing projet.late event: projetId=2
INFO  ProjetEventPublisher : Publishing projet.late event: projetId=3
INFO  ProjetEventPublisher : Publishing projet.created event: projetId=4
```

✅ **Scheduler retards** a automatiquement détecté les projets 2 et 3 (dates dépassées) et publié `projet.late`.
✅ **POST /api/projets** a déclenché `projet.created`.
✅ Les 3 messages sont bien arrivés dans `projet.events.queue`.

## 5. Conclusion

| Exigence du sujet | Statut |
|---|---|
| Microservice individuel Spring Boot | ✅ ms-projet |
| Base de données H2/MySQL | ✅ H2 in-memory |
| CRUD complet | ✅ Projets + Phases |
| Logique métier avancée | ✅ KPI temps réel + scheduler retards + historisation + recherche multi-critères |
| Eureka Server | ✅ port 8761 |
| API Gateway | ✅ port 8888, toutes les requêtes Postman y passent |
| OpenFeign vers MS coéquipier | ✅ TacheClient |
| RabbitMQ vers MS coéquipier | ✅ publisher (`projet.created`, `projet.late`) + listener (`tache.completed`) |
| Collection Postman | ✅ `postman/ms-projet.postman_collection.json` |
| Tests via port Gateway | ✅ tous via :8888 |
