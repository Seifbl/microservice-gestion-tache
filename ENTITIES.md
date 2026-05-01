# Modèle de données — MS-Projet

## Vue d'ensemble

Le microservice **MS-Projet** gère **3 entités JPA** persistées dans H2 :

| Entité | Table | But |
|---|---|---|
| `Projet` | `projet` | Entité racine : un projet métier |
| `Phase` | `phase` | Étape d'un projet (relation `@OneToMany`) |
| `KpiSnapshot` | `kpi_snapshot` | Historique des KPI calculés (visualisation graphique) |

Plus 2 `enum` Java : `ProjetStatut` et `Priorite`.

---

## Schéma relationnel

```
┌─────────────────────────────────┐
│            projet               │
│─────────────────────────────────│
│ id              BIGINT  PK      │
│ nom             VARCHAR NOT NULL│
│ description     VARCHAR(2000)   │
│ date_debut      DATE    NOT NULL│
│ date_fin_prevue DATE    NOT NULL│
│ date_fin_reelle DATE            │
│ statut          VARCHAR NOT NULL│   ← enum ProjetStatut
│ priorite        VARCHAR NOT NULL│   ← enum Priorite
│ budget          DOUBLE          │
│ chef_projet_id  BIGINT          │   ← référence User dans MS-User
└──────────────┬──────────────────┘
               │ 1
               │
               │ *
┌──────────────▼──────────────────┐
│            phase                │
│─────────────────────────────────│
│ id                     BIGINT PK│
│ nom                    VARCHAR  │
│ ordre                  INT      │
│ date_debut             DATE     │
│ date_fin               DATE     │
│ pourcentage_avancement DOUBLE   │
│ projet_id              BIGINT FK│ ──► projet.id
└─────────────────────────────────┘

┌─────────────────────────────────┐
│         kpi_snapshot            │
│─────────────────────────────────│
│ id                  BIGINT  PK  │
│ projet_id           BIGINT  NOT NULL│  ← lien logique vers projet (pas de FK JPA)
│ date_calcul         TIMESTAMP NOT NULL│
│ taux_avancement     DOUBLE      │
│ delai_moyen_taches  DOUBLE      │
│ nb_taches_en_retard INT         │
│ nb_taches_total     INT         │
│ nb_taches_terminees INT         │
└─────────────────────────────────┘
```

---

## 1. Entité `Projet`

Fichier : `domain/Projet.java`

L'entité principale. Représente un projet de l'organisation.

### Champs

| Champ | Type | Contraintes | Description |
|---|---|---|---|
| `id` | `Long` | PK auto-increment | Identifiant unique |
| `nom` | `String` | `@NotBlank`, NOT NULL | Nom du projet |
| `description` | `String` | length 2000 | Description longue |
| `dateDebut` | `LocalDate` | `@NotNull` | Date de démarrage prévue |
| `dateFinPrevue` | `LocalDate` | `@NotNull` | Date de fin planifiée |
| `dateFinReelle` | `LocalDate` | nullable | Renseignée à la clôture du projet |
| `statut` | `ProjetStatut` | enum, NOT NULL | Voir enums ci-dessous |
| `priorite` | `Priorite` | enum, NOT NULL | Voir enums ci-dessous |
| `budget` | `Double` | nullable | Budget alloué (€) |
| `chefProjetId` | `Long` | nullable | ID du chef de projet (référence MS-User) |
| `phases` | `List<Phase>` | `@OneToMany` cascade ALL | Phases du projet |

### Endpoints exposés

| Méthode | Path (via Gateway) | Description |
|---|---|---|
| GET | `/api/projets` | Liste tous (filtres `?statut=&priorite=&chefId=`) |
| GET | `/api/projets/{id}` | Détail |
| POST | `/api/projets` | Création (publie event `projet.created` sur RabbitMQ) |
| PUT | `/api/projets/{id}` | Modification |
| DELETE | `/api/projets/{id}` | Suppression (cascade sur les phases) |

### Exemple JSON

```json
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
```

---

## 2. Entité `Phase`

Fichier : `domain/Phase.java`

Sous-entité d'un projet. Un projet est découpé en plusieurs phases ordonnées.

### Champs

| Champ | Type | Contraintes | Description |
|---|---|---|---|
| `id` | `Long` | PK | Identifiant unique |
| `nom` | `String` | `@NotBlank` | Nom de la phase (ex: "Conception") |
| `ordre` | `Integer` | nullable | Position dans le projet (1, 2, 3…) |
| `dateDebut` | `LocalDate` | nullable | Début prévu |
| `dateFin` | `LocalDate` | nullable | Fin prévue |
| `pourcentageAvancement` | `Double` | nullable | 0 à 100 |
| `projet` | `Projet` | `@ManyToOne` JoinColumn FK | Projet parent (FK obligatoire) |

### Endpoints exposés

| Méthode | Path (via Gateway) | Description |
|---|---|---|
| GET | `/api/projets/{projetId}/phases` | Liste les phases d'un projet |
| POST | `/api/projets/{projetId}/phases` | Crée une phase liée au projet |
| PUT | `/api/phases/{id}` | Modification |
| DELETE | `/api/phases/{id}` | Suppression |

### Exemple JSON

```json
{
  "id": 1,
  "nom": "Conception",
  "ordre": 1,
  "dateDebut": "2026-01-15",
  "dateFin": "2026-02-15",
  "pourcentageAvancement": 30.0,
  "projetId": 1
}
```

---

## 3. Entité `KpiSnapshot`

Fichier : `domain/KpiSnapshot.java`

Snapshot des KPI calculés à un moment T pour un projet donné.
Permet de tracer l'évolution dans le temps (pour visualisation graphique côté Angular).

### Champs

| Champ | Type | Description |
|---|---|---|
| `id` | `Long` | PK |
| `projetId` | `Long` | ID du projet (référence logique, pas de FK JPA) |
| `dateCalcul` | `LocalDateTime` | Timestamp du snapshot |
| `tauxAvancement` | `Double` | Moyenne des `pourcentageAvancement` des tâches (%) |
| `delaiMoyenTaches` | `Double` | Durée moyenne des tâches terminées (jours) |
| `nbTachesEnRetard` | `Integer` | Tâches dont la date est dépassée et non terminées |
| `nbTachesTotal` | `Integer` | Nombre total de tâches |
| `nbTachesTerminees` | `Integer` | Tâches au statut `TERMINEE` |

### Endpoints exposés

| Méthode | Path (via Gateway) | Description |
|---|---|---|
| GET | `/api/kpi/projets/{id}` | Calcul **temps réel** (sans persister) — appelle Feign vers ms-tache |
| POST | `/api/kpi/projets/{id}/snapshot` | Calcul + persistance d'un nouveau `KpiSnapshot` |
| GET | `/api/kpi/projets/{id}/historique` | Liste des snapshots, du plus récent au plus ancien |

### Comment le snapshot est créé

3 chemins possibles :

1. **Manuel** : `POST /api/kpi/projets/{id}/snapshot`
2. **Sur événement** : quand un `tache.completed` arrive sur RabbitMQ → le listener appelle `kpiService.snapshotKpi()`
3. *(Pourrait être étendu)* : un scheduler horaire pour photographier régulièrement

### Exemple JSON

```json
{
  "id": 1,
  "projetId": 1,
  "dateCalcul": "2026-05-01T10:26:15.271",
  "tauxAvancement": 65.0,
  "delaiMoyenTaches": 12.5,
  "nbTachesEnRetard": 2,
  "nbTachesTotal": 10,
  "nbTachesTerminees": 6
}
```

---

## Enums

### `ProjetStatut`

| Valeur | Quand l'utiliser |
|---|---|
| `PLANIFIE` | Projet créé mais pas encore démarré |
| `EN_COURS` | Travail actif |
| `TERMINE` | Projet livré |
| `EN_RETARD` | `dateFinPrevue` dépassée et non terminé (auto-détecté par le scheduler) |
| `ANNULE` | Projet abandonné |

### `Priorite`

| Valeur |
|---|
| `BASSE` |
| `MOYENNE` |
| `HAUTE` |
| `CRITIQUE` |

---

## Relations JPA en code

### Projet → Phase

```java
@OneToMany(mappedBy = "projet", cascade = CascadeType.ALL, orphanRemoval = true)
private List<Phase> phases;
```

Conséquences :
- Supprimer un projet supprime ses phases (cascade)
- Sortir une phase de la liste la supprime (orphanRemoval)
- Le côté propriétaire de la relation est `Phase` (a la FK)

### Phase → Projet

```java
@ManyToOne(fetch = FetchType.LAZY)
@JoinColumn(name = "projet_id", nullable = false)
@JsonBackReference
private Projet projet;
```

`@JsonBackReference` empêche la boucle infinie en sérialisation JSON.

### KpiSnapshot ↔ Projet

**Pas de relation JPA**. On stocke juste `Long projetId`.
Raisons :
- Un snapshot doit survivre à la suppression du projet (historique)
- Évite les jointures coûteuses pour des lectures purement chronologiques

---

## Données initiales (seed)

Fichier : `ms-projet/src/main/resources/data.sql`

```sql
INSERT INTO projet (nom, description, date_debut, date_fin_prevue, statut, priorite, budget, chef_projet_id)
VALUES
('Refonte plateforme', 'Migration vers microservices', '2026-01-15', '2026-06-30', 'EN_COURS', 'HAUTE', 50000, 1),
('Mobile App v2',      'Nouvelle UI mobile',           '2026-02-01', '2026-04-30', 'EN_COURS', 'CRITIQUE', 30000, 2),
('Audit securite',     'Audit annuel',                  '2026-03-01', '2026-04-15', 'PLANIFIE', 'MOYENNE', 15000, 1);
```

Au démarrage, 3 projets sont disponibles. Le scheduler basculera 2 et 3 en `EN_RETARD` car leurs dates sont dépassées.

---

## Inspection en direct via H2 Console

URL : http://localhost:8081/h2-console
- JDBC URL : `jdbc:h2:mem:projetdb`
- User : `sa`
- Mot de passe : *(vide)*

Requêtes utiles :

```sql
-- Tous les projets
SELECT * FROM PROJET;

-- Phases avec le nom du projet
SELECT p.nom AS projet, ph.nom AS phase, ph.pourcentage_avancement
FROM PHASE ph
JOIN PROJET p ON ph.projet_id = p.id;

-- Historique KPI
SELECT * FROM KPI_SNAPSHOT ORDER BY date_calcul DESC;

-- Projets en retard
SELECT id, nom, date_fin_prevue, statut FROM PROJET WHERE statut = 'EN_RETARD';
```
