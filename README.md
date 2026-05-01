# Plateforme de Gestion des Tâches — MS-Projet

Microservice **Gestion des Projets** d'une plateforme de gestion des tâches.
Architecture microservices avec **Eureka**, **API Gateway**, **OpenFeign** et **RabbitMQ**.

> Sujet métier : **Calcul de KPI temps réel** (taux d'avancement, délais moyens, tâches en retard).

## 📚 Documentation du projet

| Fichier | Contenu |
|---|---|
| **[README.md](README.md)** | Ce fichier — installation, démarrage, troubleshooting |
| **[ENTITIES.md](ENTITIES.md)** | Modèle de données : entités JPA, schéma relationnel, enums |
| **[API.md](API.md)** | Référence complète des endpoints (avec exemples curl) |
| **[ARCHITECTURE.md](ARCHITECTURE.md)** | Architecture technique, stack, patterns, communications inter-MS |
| **[DEMO.md](DEMO.md)** | Scénario de soutenance pas à pas (5 minutes) |
| **[TEST_RESULTS.md](TEST_RESULTS.md)** | Résultats des tests live |

---

## Sommaire

1. [Architecture](#1-architecture)
2. [Prérequis](#2-prérequis)
3. [Installation depuis Git](#3-installation-depuis-git-fresh-clone)
4. [Démarrage](#4-démarrage)
5. [Vérifications](#5-vérifications)
6. [Tests Postman](#6-tests-postman)
7. [Endpoints exposés](#7-endpoints-exposés)
8. [Communications inter-microservices](#8-communications-inter-microservices)
9. [Adapter aux microservices coéquipiers](#9-adapter-aux-microservices-coéquipiers)
10. [Arrêt & nettoyage](#10-arrêt--nettoyage)
11. [Troubleshooting](#11-troubleshooting)

---

## 1. Architecture

```
                        ┌──────────────────┐
                        │  Eureka Server   │
                        │    :8761         │
                        └────────▲─────────┘
                                 │ register
            ┌────────────────────┼────────────────────┐
            │                    │                    │
   ┌────────┴────────┐  ┌────────┴────────┐  ┌────────┴────────┐
   │  API Gateway    │  │   MS-Projet     │  │  MS-Tâche       │
   │  :8888          │──┤   :8081 (toi)   │  │  :8082 (autre)  │
   └────────▲────────┘  └────┬────────┬───┘  └─────────────────┘
            │                │        │             ▲
       Postman               │        │             │ OpenFeign
       :8888                 │        │             │ (synchrone)
                             │        └─────────────┘
                             │              ▲
                             │              │
                             ▼              │
                     ┌───────────────┐      │
                     │   RabbitMQ    │──────┘
                     │   :5672       │  (asynchrone, events)
                     └───────────────┘
```

**Modules :**

| Module | Port | Rôle |
|---|---|---|
| `eureka-server` | 8761 | Service registry |
| `api-gateway` | 8888 | Point d'entrée unique pour tous les tests Postman |
| `ms-projet` | 8081 | CRUD projets/phases + calcul KPI |
| `rabbitmq` (Docker) | 5672 / 15672 | Bus de messages asynchrones |

---

## 2. Prérequis

À installer sur la machine cible avant tout :

| Outil | Version min | Vérification |
|---|---|---|
| **JDK** | 17 (testé jusqu'à 25) | `java -version` |
| **Maven** | 3.9+ | `mvn -v` |
| **Docker Desktop** | récent | `docker --version` |
| **Git** | n'importe quelle version | `git --version` |
| **Postman** | desktop ou web | — |

> Pas besoin d'installer MySQL : **H2 in-memory** est intégré.
> Pas besoin d'installer RabbitMQ manuellement : **fourni via Docker Compose**.

---

## 3. Installation depuis Git (fresh clone)

```bash
# 1. Clone
git clone <URL_DU_REPO> taskplatform
cd taskplatform

# 2. Build complet (les 3 modules)
mvn clean install -DskipTests
```

Tu dois voir à la fin :
```
[INFO] taskplatform-parent ........ SUCCESS
[INFO] eureka-server .............. SUCCESS
[INFO] api-gateway ................ SUCCESS
[INFO] ms-projet .................. SUCCESS
[INFO] BUILD SUCCESS
```

---

## 4. Démarrage

**Ordre obligatoire** : RabbitMQ → Eureka → Gateway → MS-Projet.

### Étape 1 — RabbitMQ via Docker

```bash
docker compose up -d
```

Cela démarre RabbitMQ avec :
- Port AMQP : `5672`
- UI admin : `http://localhost:15672` (login `guest` / `guest`)

### Étape 2 — Lancer les 3 services Spring Boot

Ouvre **3 terminaux séparés**, dans le dossier racine du projet :

```bash
# Terminal 1
mvn -pl eureka-server spring-boot:run

# Terminal 2 (attendre que Eureka soit UP)
mvn -pl api-gateway spring-boot:run

# Terminal 3 (attendre que Gateway soit UP)
mvn -pl ms-projet spring-boot:run
```

> Astuce : sur Windows tu peux ouvrir 3 onglets PowerShell dans Windows Terminal.

---

## 5. Vérifications

| Cible | URL | Résultat attendu |
|---|---|---|
| Dashboard Eureka | http://localhost:8761 | `MS-PROJET` et `API-GATEWAY` listés sous "Instances currently registered with Eureka" |
| RabbitMQ Management | http://localhost:15672 | Connexion `guest/guest` → exchange `taskplatform.exchange` visible après création d'un projet |
| Console H2 | http://localhost:8081/h2-console | JDBC URL : `jdbc:h2:mem:projetdb` — User `sa`, mot de passe vide |
| Health gateway | http://localhost:8888/actuator/health | Pas requis, peut renvoyer 404 (actuator pas activé volontairement pour minimiser les routes) |
| Test direct via Gateway | http://localhost:8888/api/projets | Retourne le JSON des 3 projets seedés |

---

## 6. Tests Postman

### Importer la collection

1. Ouvrir Postman
2. **Import** → sélectionner `postman/ms-projet.postman_collection.json`
3. La variable `{{baseUrl}}` est déjà définie sur `http://localhost:8888`

### Suite recommandée

| # | Requête | Effet |
|---|---|---|
| 1 | `GET /api/projets` | Retourne les 3 projets seedés |
| 2 | `POST /api/projets` | Crée un projet → publie `projet.created` sur RabbitMQ |
| 3 | `GET /api/projets/{id}/phases` | Liste vide au début |
| 4 | `POST /api/projets/{id}/phases` | Crée une phase |
| 5 | `GET /api/kpi/projets/{id}` | Calcule KPI temps réel via OpenFeign vers ms-tache |
| 6 | `POST /api/kpi/projets/{id}/snapshot` | Historise le KPI dans `kpi_snapshot` |
| 7 | `GET /api/kpi/projets/{id}/historique` | Liste des snapshots |
| 8 | `DELETE /api/projets/{id}` | Supprime |

> **Toutes les requêtes Postman passent par le port `8888`** (Gateway), conformément à la consigne.

---

## 7. Endpoints exposés

Tous via Gateway `http://localhost:8888`.

### Projets
| Méthode | Path | Description |
|---|---|---|
| GET | `/api/projets` | Liste (filtres `?statut=&priorite=&chefId=`) |
| GET | `/api/projets/{id}` | Détail |
| POST | `/api/projets` | Création (publie event `projet.created`) |
| PUT | `/api/projets/{id}` | Update |
| DELETE | `/api/projets/{id}` | Suppression |

### Phases
| Méthode | Path | Description |
|---|---|---|
| GET | `/api/projets/{id}/phases` | Phases d'un projet |
| POST | `/api/projets/{id}/phases` | Créer une phase |
| PUT | `/api/phases/{id}` | Update phase |
| DELETE | `/api/phases/{id}` | Suppression phase |

### KPI (fonctionnalité métier centrale)
| Méthode | Path | Description |
|---|---|---|
| GET | `/api/kpi/projets/{id}` | KPI temps réel (Feign → ms-tache) |
| POST | `/api/kpi/projets/{id}/snapshot` | Snapshot historisé |
| GET | `/api/kpi/projets/{id}/historique` | Historique des snapshots |

---

## 8. Communications inter-microservices

### Scénario 1 — OpenFeign (synchrone)

`KpiService.computeKpi()` agrège les tâches du projet via Feign :

```
GET /api/kpi/projets/1
   ↓
KpiService.computeKpi(1)
   ↓
TacheClient.findByProjetId(1)   ← @FeignClient(name="${app.services.tache}")
   ↓
HTTP via Eureka load balancer
   ↓
ms-tache.GET /api/taches?projetId=1
```

Indispo de ms-tache → KPI vide retourné (résilience).

### Scénario 2 — RabbitMQ (asynchrone)

**Publish** depuis `ms-projet` :
- Création projet → routing key `projet.created` → exchange `taskplatform.exchange`
- Détection retard (scheduler 5min) → routing key `projet.late`

**Subscribe** dans `ms-projet` :
- Listener sur `tache.events.queue` (binding routing key `tache.completed`)
- Reçoit les events de `ms-tache` → recalcule un `KpiSnapshot`

---

## 9. Adapter aux microservices coéquipiers

Une fois que tu connais le `spring.application.name` des MS de tes coéquipiers :

Édite `ms-projet/src/main/resources/application.yml` :

```yaml
app:
  services:
    tache: ms-tache    # ← remplacer par le vrai nom (ex: 'task-service')
    user: ms-user
```

Le `@FeignClient(name = "${app.services.tache}")` résout dynamiquement via Eureka.

Pour RabbitMQ, accordez-vous sur :
- L'**exchange** commun (par défaut `taskplatform.exchange`)
- Les **routing keys** (par défaut `tache.completed`, `projet.created`, `projet.late`)

---

## 10. Arrêt & nettoyage

```bash
# Arrêter les 3 services Spring (Ctrl+C dans chaque terminal)

# Arrêter RabbitMQ
docker compose down

# Supprimer aussi les données RabbitMQ persistées
docker compose down -v
```

---

## 11. Troubleshooting

### "Connection refused localhost:8761"
Eureka n'est pas encore prêt. Attendre ~15s et relancer le service suivant.

### MS-Projet ne s'enregistre pas dans Eureka
Vérifier que dans `ms-projet/application.yml` :
```yaml
eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka/
```

### "Failed to create connection to RabbitMQ"
- Docker tourne ? `docker ps`
- Le container est UP ? `docker ps | grep rabbitmq`
- Sinon : `docker compose up -d`

L'app reste fonctionnelle même sans RabbitMQ (publication des events échoue silencieusement, log warning).

### "Cannot find symbol getX()" au build
Lombok pas traité. Vérifier que JDK est ≥ 17. Si tu utilises JDK 21+ ou 25, le `pom.xml` du parent pin Lombok 1.18.38 qui supporte ces versions.

### Postman renvoie 404 sur tous les paths
Tu appelles probablement un mauvais port. Tous les endpoints passent par **`8888`**, pas `8081`.

### Le port 8888 / 8761 / 8081 est déjà utilisé
- Windows : `netstat -ano | findstr :8888` puis `taskkill /PID <pid> /F`
- Ou modifier `server.port` dans le `application.yml` du module concerné

### `MS-Projet` apparaît dans Eureka comme `UNKNOWN`
Normal au démarrage. Attendre 30s, l'instance passe en `UP`.

---

## Structure du projet

```
taskplatform/
├── pom.xml                    ← parent multi-module
├── docker-compose.yml         ← RabbitMQ
├── README.md                  ← ce fichier
├── ARCHITECTURE.md            ← détails techniques
├── TEST_RESULTS.md            ← résultats de tests
├── .gitignore
├── eureka-server/
├── api-gateway/
├── ms-projet/
│   └── src/main/java/com/taskplatform/projet/
│       ├── domain/        Entités JPA
│       ├── repository/    Spring Data
│       ├── service/       Logique métier + scheduler
│       ├── client/        Feign clients
│       ├── messaging/     RabbitMQ config + publishers/listeners
│       ├── web/           Controllers REST
│       ├── dto/           DTOs
│       ├── mapper/        Entity ↔ DTO
│       └── exception/     Gestion erreurs globale
└── postman/
    └── ms-projet.postman_collection.json
```
