# Documentation technique — MS-Projet

## 1. Vue d'ensemble

Plateforme de gestion des tâches en architecture microservices.
Ce module documente le **MS-Projet** (Gestion des Projets) avec son écosystème Spring Cloud.

```
┌────────────────────────────────────────────────────────────────┐
│                    Plateforme microservices                     │
│                                                                 │
│  Postman ──► API Gateway (8888) ──► Eureka discovery ──┐       │
│                                                         │       │
│                  ┌──────────────────────────────────────┘       │
│                  ▼                                              │
│            ┌─────────────┐    OpenFeign     ┌──────────────┐    │
│            │  MS-Projet  │ ───────────────► │   MS-Tache   │    │
│            │   (8081)    │ ◄─────────────── │   (autre)    │    │
│            └──────┬──────┘    RabbitMQ      └──────────────┘    │
│                   │                                             │
│                   ▼                                             │
│              ┌─────────┐                                        │
│              │   H2    │                                        │
│              └─────────┘                                        │
└────────────────────────────────────────────────────────────────┘
```

## 2. Stack technique

| Couche | Technologie |
|---|---|
| Runtime | JDK 17 (compat 21/25) |
| Framework | Spring Boot 3.3.4 |
| Cloud | Spring Cloud 2023.0.3 (Eureka, Gateway, OpenFeign) |
| Persistance | Spring Data JPA + H2 in-memory |
| Messaging | Spring AMQP + RabbitMQ 3 (Docker) |
| Validation | Jakarta Validation |
| Build | Maven 3.9 (multi-module) |
| Boilerplate | Lombok 1.18.38 |

## 3. Modèle de données

### Diagramme

```
┌──────────────────────┐         ┌──────────────────┐
│       Projet         │ 1     * │      Phase       │
│──────────────────────│◄────────│──────────────────│
│ id (PK)              │         │ id (PK)          │
│ nom                  │         │ nom              │
│ description          │         │ ordre            │
│ dateDebut            │         │ dateDebut        │
│ dateFinPrevue        │         │ dateFin          │
│ dateFinReelle        │         │ pourcentage      │
│ statut (enum)        │         │ projet_id (FK)   │
│ priorite (enum)      │         └──────────────────┘
│ budget               │
│ chefProjetId         │
└──────────────────────┘
            ▲ référencé par projetId
            │
┌──────────────────────┐
│     KpiSnapshot      │
│──────────────────────│
│ id (PK)              │
│ projetId             │
│ dateCalcul           │
│ tauxAvancement       │
│ delaiMoyenTaches     │
│ nbTachesEnRetard     │
│ nbTachesTotal        │
│ nbTachesTerminees    │
└──────────────────────┘
```

### Enums

**ProjetStatut** : `PLANIFIE`, `EN_COURS`, `TERMINE`, `EN_RETARD`, `ANNULE`

**Priorite** : `BASSE`, `MOYENNE`, `HAUTE`, `CRITIQUE`

## 4. Découpage en couches

```
web (Controllers)
   │  REST endpoints, validation @Valid
   ▼
service (Business)
   │  ProjetService, PhaseService, KpiService, RetardScheduler
   ▼
repository (Data Access)
   │  Spring Data JPA
   ▼
domain (Entities)
```

Couches transverses :
- **dto** : objets de transport (séparation entité/API)
- **mapper** : ProjetMapper (entity ↔ dto)
- **client** : Feign clients (TacheClient)
- **messaging** : RabbitMQ (config, publisher, listener)
- **exception** : ResourceNotFoundException + GlobalExceptionHandler

## 5. Fonctionnalités métier avancées

### 5.1 Calcul de KPI temps réel
**Endpoint** : `GET /api/kpi/projets/{id}`

Le `KpiService.computeKpi()` :
1. Charge le projet depuis H2
2. Appelle `ms-tache` via Feign pour récupérer les tâches du projet
3. Calcule en mémoire :
   - **Taux d'avancement** = moyenne des `pourcentageAvancement` des tâches
   - **Délai moyen** = moyenne des durées (dateDebut → dateFinReelle) des tâches terminées
   - **Tâches en retard** = count(tâches avec dateFinPrevue < today ET statut != TERMINEE)
4. Retourne un `KpiDto`

**Tolérance aux pannes** : si ms-tache est down, retourne KPI à 0 sans crasher.

### 5.2 Historisation des KPI
**Endpoint** : `POST /api/kpi/projets/{id}/snapshot`

Persiste le KPI calculé dans `kpi_snapshot`. Permet plus tard à Angular de tracer un graphique d'évolution.

### 5.3 Détection automatique des retards
**Composant** : `RetardScheduler`

```java
@Scheduled(fixedDelay = 300_000L, initialDelay = 30_000L)
public void detecterRetards() { ... }
```

- Toutes les 5 minutes
- Cherche les projets avec `dateFinPrevue < today` ET `statut NOT IN (TERMINE, ANNULE)`
- Bascule leur statut en `EN_RETARD`
- Publie un event `projet.late` sur RabbitMQ

### 5.4 Recherche multi-critères
`GET /api/projets?statut=EN_COURS&priorite=HAUTE&chefId=1`

Tous les paramètres sont optionnels et combinables.

## 6. Communications inter-services

### 6.1 OpenFeign (synchrone)

```java
@FeignClient(name = "${app.services.tache}", path = "/api/taches")
public interface TacheClient {
    @GetMapping
    List<TacheDto> findByProjetId(@RequestParam Long projetId);
}
```

- Le **nom logique** du service est externalisé via `app.services.tache`
- Eureka résout en URL réelle au runtime (load balancing automatique)
- Spring Cloud LoadBalancer choisit l'instance disponible

### 6.2 RabbitMQ (asynchrone)

**Topology** (déclarée par `RabbitMQConfig`) :

```
Exchange: taskplatform.exchange (topic)
   │
   ├── routing key "projet.created" ──► projet.events.queue
   ├── routing key "projet.late"    ──► projet.events.queue
   └── routing key "tache.completed"──► tache.events.queue
```

**Publishers** (`ProjetEventPublisher`) :
- `publishProjetCreated()` — appelé depuis `ProjetService.create()`
- `publishProjetLate()` — appelé depuis `ProjetService.marquerEnRetard()`

**Listeners** (`TacheEventListener`) :
- `@RabbitListener(queues = "${app.rabbitmq.queues.tache-events}")`
- Reçoit les `TacheCompletedEvent` venant de `ms-tache`
- Recalcule un `KpiSnapshot` à chaque tâche terminée

### 6.3 Format JSON des events

`projet.created` :
```json
{
  "projetId": 4,
  "nom": "Nouveau projet",
  "type": "CREATED",
  "timestamp": "2026-05-01T10:25:57.686"
}
```

`projet.late` : idem avec `"type": "LATE"`

`tache.completed` (attendu de `ms-tache`) :
```json
{
  "tacheId": 1,
  "projetId": 4,
  "titre": "...",
  "dateCompletion": "2026-05-01T11:00:00"
}
```

## 7. API Gateway

`api-gateway/application.yml` route via Eureka (`lb://`) :

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: ms-projet
          uri: lb://ms-projet
          predicates:
            - Path=/api/projets/**, /api/phases/**, /api/kpi/**
        - id: ms-tache
          uri: lb://ms-tache
          predicates:
            - Path=/api/taches/**
```

Avec `discovery.locator.enabled: true`, n'importe quel MS enregistré dans Eureka est aussi accessible via `http://localhost:8888/<service-name>/...` (utile pour le debug).

## 8. Sécurité (hors scope évaluation)

Pour la démo, **aucune authentification** n'est mise en place. En prod, on ajouterait :
- Spring Security + JWT au Gateway
- Propagation du token via Feign (interceptor)

## 9. Points d'extension

| Besoin | Où ajouter |
|---|---|
| Nouveau champ projet | `Projet.java` + migration H2 + `ProjetDto` + `ProjetMapper` |
| Nouvelle metric KPI | `KpiService.buildKpi()` + `KpiDto` + `KpiSnapshot` |
| Nouveau type d'event RabbitMQ | `RabbitMQConfig` (queue+binding) + nouvel event class + listener |
| Appel à un autre MS | Nouveau `@FeignClient` dans `client/` |
| Nouveau filtre | `ProjetController.findAll()` + `ProjetService.search()` |

## 10. Limitations connues

- **H2 in-memory** : les données sont perdues à chaque redémarrage. Acceptable pour la démo. Switch vers MySQL = changer datasource dans `application.yml`.
- **Pas de Dead Letter Queue** RabbitMQ : un event mal formé sera rejeté en boucle. À ajouter en prod.
- **Pas de circuit breaker** sur Feign : indispo de ms-tache → log warning + KPI vide. Ajouter Resilience4j pour des retries plus sophistiqués.
- **Scheduler 5 min** non distribué : si plusieurs instances de ms-projet tournent, la détection de retards s'exécute n fois. À encadrer avec ShedLock ou un cron externe.
