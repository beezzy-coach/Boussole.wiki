# Architecture technique — Boussole

## 1. Vue d'ensemble

```
Angular (4200) ──/api──▶ Spring Boot (8080) ──JPA──▶ PostgreSQL (5432)
                               │
                               └──(BOU-011)──▶ fichiers open data Parcoursup (CSV)
```

En développement, Angular relaie `/api` vers le backend (`proxy.conf.json`, ou `proxy.docker.json` dans Docker).

## 2. Arborescence

```
backend/src/main/java/fr/boussole/
  domain/          règles pures : ChanceCalculator (R-02 à R-04), WishListBalance (R-06), Chance, BacType, Mention
  model/           entités JPA : Formation, Student, Wish
  repository/      Spring Data JPA (recherche de formations)
  service/         WishListService (vœux + classement), CurrentStudentService
  web/             contrôleurs REST et DTO (records)
backend/src/main/resources/db/migration/   V1 schéma, V2 données de démonstration (fictives)
frontend/src/app/
  core/            modèles, ApiService (bascule sur données factices), mock-data
  components/      ChanceBadgeComponent
  pages/           home (recherche), formation (fiche), wishes (mes vœux), profile
```

## 3. Modèle de données

```
formation (parcoursup_code UNIQUE, name, filiere, establishment, city, region, selective,
           capacity, applicants, access_rate, pct_general, pct_techno, pct_pro,
           pct_mention_tb, pct_mention_b, pct_scholarship, session)
     ▲
     │
wish (position) >── student (email UNIQUE, display_name, bac_type, expected_mention, specialties, city)
```

Les pourcentages sont stockés de 0 à 100. Une formation correspond à **une session** Parcoursup (historique : BOU-034).

## 4. API REST

| Méthode | Route | Description |
|---|---|---|
| GET | `/actuator/health` | état de l'API |
| GET | `/api/formations?q=&filiere=&region=&page=&size=` | recherche paginée (50 max par page) |
| GET | `/api/formations/{id}` | fiche complète |
| GET | `/api/formations/compare?ids=1,2` | comparateur (BOU-012) — 501 pour l'instant |
| GET | `/api/me` | profil de l'élève connecté |
| PUT | `/api/me` | met à jour bac, mention visée, spécialités |
| GET | `/api/me/voeux` | liste classée + équilibre |
| POST | `/api/me/voeux` | ajoute `{"formationId": 12}` (409 si déjà présente, 422 au-delà de 10) |
| DELETE | `/api/me/voeux/{formationId}` | retire un vœu |

Documentation interactive : `/swagger-ui.html`. Les erreurs suivent le format *Problem Details* (RFC 9457).

Exemple `GET /api/me/voeux` :

```json
{"wishes": [{"position": 1, "formation": {"id": 5, "name": "BUT Informatique", "accessRate": 28.5, "…": "…"},
             "chance": "AMBITIEUX", "chanceLabel": "Vœu ambitieux",
             "reasons": ["Taux d'accès de 29 % : point de départ « Vœu ambitieux »."]}],
 "balance": {"safe": 0, "balanced": 0, "ambitious": 1,
             "message": "Ajoutez au moins 2 vœu(x) sûr(s) pour vous assurer une proposition."},
 "maxWishes": 10}
```

## 5. Classement

`ChanceCalculator.assess(AdmissionStats, StudentProfile)` applique R-02 puis R-03 (et R-04 avec BOU-003) et renvoie le classement et ses raisons. `WishListBalance.of(...)` applique R-06. Ces classes sont **pures** : testez-les sans Spring (`ChanceCalculatorTest`).

## 6. Configuration

| Variable | Défaut | Rôle |
|---|---|---|
| `DATABASE_URL` | `jdbc:postgresql://localhost:5432/boussole` | base |
| `DATABASE_USER` / `DATABASE_PASSWORD` | `boussole` / `boussole` | identifiants |
| `CORS_ALLOWED_ORIGINS` | `http://localhost:4200` | origines autorisées |

## 7. Tests

- `ChanceCalculatorTest` : règles de classement et d'équilibre, sans Spring.
- `FormationControllerTest` : `@WebMvcTest` + MockMvc, dépôt simulé.
- Un test lié à un ticket non fait est marqué `@Disabled("BOU-0XX")`.
