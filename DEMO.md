# Scénario de démo — soutenance

Ce document décrit pas à pas une **démo de 5 minutes** qui couvre **toutes les exigences** du sujet.

## Pré-requis avant de commencer

Tous les services tournent (vérifier dans 4 fenêtres) :
- Eureka : http://localhost:8761 → 2 services enregistrés (`API-GATEWAY`, `MS-PROJET`)
- RabbitMQ : http://localhost:15672 (login `guest`/`guest`)
- Postman ouvert avec la collection importée
- Console H2 ouverte à http://localhost:8081/h2-console

---

## Acte 1 — L'architecture (1 min)

**Montrer** :
1. Le **dashboard Eureka** → "Voici mon service registry, les microservices s'y enregistrent automatiquement"
2. Schéma sur slide ou whiteboard :
   ```
   Postman → API Gateway (8888) → ms-projet (8081)
                  ↑
              Eureka (8761)
                  ↓
              RabbitMQ (5672)
   ```

**Phrase clé** : *"Toutes les requêtes de test passent obligatoirement par le port 8888 du Gateway, conformément au sujet."*

---

## Acte 2 — CRUD Projet (1 min)

Dans Postman, exécuter dans l'ordre :

1. `GET /api/projets` → "Voici 3 projets seedés au démarrage"
2. `POST /api/projets` → "Je crée un nouveau projet"
3. `PUT /api/projets/{id}` → "Je le modifie"
4. `GET /api/projets/{id}` → "Vérification"
5. `DELETE /api/projets/{id}` → "Suppression"

**Phrase clé** : *"CRUD complet sur l'entité principale Projet, validation Jakarta sur les champs, gestion d'erreurs centralisée."*

Bonus : montrer une erreur volontaire pour exposer le handler global :
```bash
curl http://localhost:8888/api/projets/9999
# → 404 JSON propre
```

---

## Acte 3 — Logique métier avancée : KPI (1 min)

**Phrase d'accroche** : *"Mon sujet métier est le calcul de KPI temps réel."*

1. `GET /api/kpi/projets/1` → montrer les KPI calculés
   - Souligner que ce calcul **interroge un autre microservice** (transition vers Acte 4)
2. `POST /api/kpi/projets/1/snapshot` → "Je l'historise"
3. `GET /api/kpi/projets/1/historique` → "Pour visualisation graphique côté Angular"

**Phrase clé** : *"Le scheduler bascule automatiquement les projets en retard toutes les 5 min — vous voyez que le projet 2 est passé en EN_RETARD sans intervention manuelle."*

---

## Acte 4 — Communication 1 : OpenFeign (1 min)

**Phrase d'accroche** : *"Premier scénario de communication : synchrone via OpenFeign."*

Montrer le code de `TacheClient.java` :

```java
@FeignClient(name = "${app.services.tache}", path = "/api/taches")
public interface TacheClient {
    @GetMapping
    List<TacheDto> findByProjetId(@RequestParam Long projetId);
}
```

**Insister sur** :
- Le **nom logique** `ms-tache` est externalisé en config
- **Eureka résout en URL réelle** au runtime (load balancing automatique)
- Si `ms-tache` est down → fallback à 0, pas de crash → **résilience**

Montrer dans `KpiService.java` :
```java
List<TacheDto> taches = tacheClient.findByProjetId(projetId);
// puis calcul taux d'avancement, délai moyen, retards
```

---

## Acte 5 — Communication 2 : RabbitMQ (1 min) ⭐

**Phrase d'accroche** : *"Deuxième scénario : asynchrone via RabbitMQ pour les événements."*

### Démo visuelle

1. Ouvrir l'UI RabbitMQ : http://localhost:15672 → onglet **Queues**
2. Pointer le compteur de `projet.events.queue` (ex: 3 messages)
3. Dans Postman, faire `POST /api/projets` (créer un projet)
4. **Recharger la page RabbitMQ** → le compteur passe à 4 ✨
5. Cliquer sur la queue → bouton **Get messages** → afficher le payload JSON :
   ```json
   {
     "projetId": 5,
     "nom": "Test demo",
     "type": "CREATED",
     "timestamp": "..."
   }
   ```

### Topology RabbitMQ

Montrer dans l'UI → onglet **Exchanges** → `taskplatform.exchange` (type `topic`)

**Routing keys** :
- `projet.created` → publié à la création
- `projet.late` → publié quand le scheduler détecte un retard
- `tache.completed` → écouté pour recalculer un snapshot KPI

---

## Acte 6 — Inspection technique (30 sec)

Si le jury veut voir "sous le capot" :

1. **Console H2** : http://localhost:8081/h2-console
   ```sql
   SELECT * FROM PROJET;
   SELECT * FROM PHASE;
   SELECT * FROM KPI_SNAPSHOT ORDER BY date_calcul DESC;
   ```

2. **Eureka** : http://localhost:8761 → liste des instances

3. **Logs** : `tail -f /tmp/msprojet.log` → voir SQL Hibernate, events RabbitMQ, scheduler

---

## Questions probables du jury

| Q | Réponse |
|---|---|
| **Pourquoi H2 et pas MySQL ?** | Pour la démo c'est zéro install. Switch en 3 lignes vers MySQL via `application.yml`. |
| **Si ms-tache n'est pas démarré ?** | KPI retourne 0, log warning, pas de crash. Pattern résilience. |
| **Comment marche le routage Gateway ?** | Spring Cloud Gateway lit `lb://ms-projet` qui devient `http://<host>:8081` via Eureka load balancer. |
| **Pourquoi un exchange topic et pas direct ?** | Permet d'évoluer : ajouter de nouvelles routing keys (`projet.archived`, etc.) sans recoder. |
| **Pourquoi Feign ET RabbitMQ ?** | Feign = besoin d'une réponse immédiate (calcul KPI). RabbitMQ = fire-and-forget (notifications). Couplage temporel ≠ pour chaque cas d'usage. |
| **Que se passe-t-il à la création d'un projet ?** | 1. Validation `@Valid` 2. Mapping DTO→Entity 3. Save JPA 4. Mapping Entity→DTO 5. Publish event RabbitMQ 6. Retour 201. |
| **Comment vous assurez que le scheduler ne tourne pas n fois si plusieurs instances ?** | Limitation connue documentée dans `ARCHITECTURE.md`. À encadrer avec ShedLock en prod. |

---

## Checklist final avant la soutenance

- [ ] RabbitMQ tourne (`docker ps`)
- [ ] 3 services Spring Boot démarrés et UP dans Eureka
- [ ] Postman ouvert, collection importée
- [ ] Onglet RabbitMQ Management ouvert
- [ ] Onglet H2 Console ouvert
- [ ] IDE ouvert sur `TacheClient.java`, `RabbitMQConfig.java`, `KpiService.java`
- [ ] Démo répétée au moins 1 fois en condition réelle
