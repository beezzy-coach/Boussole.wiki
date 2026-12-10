# Backlog initial — Boussole

> Chaque ticket existe aussi en **issue GitHub** et sur le **kanban** du projet (onglet *Projects* du dépôt).
> Dans le code, `grep -rn "BOU-0XX" .` montre les endroits où intervenir.

| Niveau | Pour qui | Tickets |
|---|---|---|
| 🟢 Débutant | Premiers pas : une seule couche, peu de fichiers | BOU-001, BOU-002, BOU-003, BOU-004, BOU-005, BOU-006, BOU-007, BOU-014, BOU-017, BOU-018, BOU-019, BOU-020, BOU-021, BOU-022, BOU-023, BOU-024, BOU-025 |
| 🟡 Intermédiaire | Une fonctionnalité complète, souvent sur plusieurs couches | BOU-008, BOU-010, BOU-011, BOU-012, BOU-013, BOU-015, BOU-016, BOU-026, BOU-027, BOU-028, BOU-029, BOU-030, BOU-031, BOU-032, BOU-033, BOU-034, BOU-035, BOU-036, BOU-037, BOU-038, BOU-039, BOU-040, BOU-046 |
| 🔴 Avancé | Performance, sécurité, intégrations, DevOps | BOU-009, BOU-041, BOU-042, BOU-043, BOU-044, BOU-045, BOU-047, BOU-048, BOU-049, BOU-050 |

**Ordre conseillé :** BOU-003 → BOU-004, BOU-011 → BOU-028 / BOU-029 / BOU-034, BOU-010 → BOU-033, BOU-012 → BOU-039. Le reste peut se faire en parallèle.

### Dépendances principales

```
BOU-011 (import Parcoursup) ──▶ BOU-009 (mise à jour auto), BOU-028 (ONISEP), BOU-029 (insertion),
      │                          BOU-038 (apprentissage), BOU-045 (similaires)
      └──▶ BOU-034 (historique) ──▶ BOU-050 (validation des seuils)
BOU-010 (auth API) ──▶ BOU-033 (auth front), BOU-036 (partage), BOU-040 (RGPD)
BOU-012 (API comparer) ──▶ BOU-039 (écran comparer)
BOU-005 (renumérotation) ──▶ BOU-015 (réordonner)
BOU-008 (recherche tolérante) ──▶ BOU-047 (performance)
BOU-041 (CI) ──▶ BOU-042 (client OpenAPI), BOU-043 (cloud), BOU-049 (sécurité)
```

> Ajoutez ici toute nouvelle story (même format), puis créez l'issue correspondante.

---

## 🟢 Débutant

### [BOU-001] Créer une page 404 personnalisée

**Compétences :** `frontend`

**User Story**
> En tant que **lycéen**, je veux voir une page claire quand je me trompe d'adresse, afin de retrouver mon chemin.

**Critères d'acceptation**
- [ ] Étant donné une URL inexistante, une page « Vous avez perdu le nord ? 🧭 » s'affiche.
- [ ] Liens vers la recherche de formations et vers « Mes vœux ».
- [ ] L'en-tête et le pied de page restent visibles.

**Fichiers concernés :** `frontend/src/app/pages/not-found.page.ts` (à créer), `frontend/src/app/app.routes.ts`
**💡 Indices :** route `path: '**'` en dernier.

---

### [BOU-002] Paginer les résultats de recherche

**Compétences :** `frontend`

**User Story**
> En tant que **lycéen**, je veux parcourir tous les résultats, afin de ne pas rater une formation.

**Critères d'acceptation**
- [ ] Bouton « Voir plus » qui charge la page suivante et l'ajoute à la liste.
- [ ] Le bouton disparaît quand tous les résultats sont affichés.
- [ ] Une nouvelle recherche repart de la page 0.

**Fichiers concernés :** `frontend/src/app/pages/home.page.ts`

---

### [BOU-003] La mention visée compte dans le classement

**Compétences :** `backend`

**User Story**
> En tant que **lycéen**, je veux que ma mention visée soit prise en compte, afin d'avoir un classement plus juste.

**Critères d'acceptation**
- [ ] Mention TB visée et moins de 30 % d'admis avec TB : un cran plus sûr (règle R-04).
- [ ] Sans mention et plus de 50 % d'admis avec B ou TB : un cran plus ambitieux.
- [ ] Une raison lisible est ajoutée dans chaque cas.
- [ ] Le test `expectedMentionCounts` n'est plus `@Disabled` et passe.

**Fichiers concernés :** `backend/src/main/java/fr/boussole/domain/ChanceCalculator.java`
**💡 Indices :** méthodes `harder()` et `easier()` de `Chance`.

---

### [BOU-004] Encourager au moins un vœu ambitieux

**Compétences :** `backend`

**User Story**
> En tant que **lycéen**, je veux être encouragé à viser haut, afin de ne pas m'autocensurer.

**Critères d'acceptation**
- [ ] Si la liste a assez de vœux sûrs mais aucun ambitieux : message « Osez au moins un vœu ambitieux… » (règle R-06).
- [ ] Le test `balanceEncouragesAmbition` n'est plus `@Disabled` et passe.

**Fichiers concernés :** `backend/src/main/java/fr/boussole/domain/WishListBalance.java`

---

### [BOU-005] Renuméroter les vœux après un retrait

**Compétences :** `backend`

**User Story**
> En tant que **lycéen**, je veux que mes vœux restent numérotés 1, 2, 3… après en avoir retiré un, afin de garder une liste propre.

**Critères d'acceptation**
- [ ] Après retrait, les positions restantes sont renumérotées sans trou, dans le même ordre.
- [ ] Test unitaire du service.

**Fichiers concernés :** `backend/src/main/java/fr/boussole/service/WishListService.java`, `backend/src/main/java/fr/boussole/model/Wish.java`

---

### [BOU-006] Rendre l'interface responsive

**Compétences :** `frontend` `ux/ui`

**User Story**
> En tant que **lycéen sur son téléphone**, je veux utiliser Boussole sur mon téléphone, afin de chercher une formation n'importe où.

**Critères d'acceptation**
- [ ] Sous 640 px : menu compact, formulaire de recherche sur une colonne, barres « Qui est admis ? » lisibles.
- [ ] Aucun défilement horizontal à 360 px.
- [ ] Boutons d'au moins 44 × 44 px.

**Fichiers concernés :** `frontend/src/styles.css`, `frontend/src/app/pages/`

---

### [BOU-007] Expliquer « sûr », « équilibré », « ambitieux »

**Compétences :** `frontend` `ux/ui`

**User Story**
> En tant que **lycéen**, je veux comprendre ce que veut dire chaque classement, afin de ne pas le prendre pour une prédiction.

**Critères d'acceptation**
- [ ] Encadré d'explication sur la page « Mes vœux » : les 3 classements, leurs couleurs et la phrase « ce n'est pas une prédiction ».
- [ ] Couleurs issues de `CHANCE_COLORS`.

**Fichiers concernés :** `frontend/src/app/pages/wishes.page.ts`

---

### [BOU-014] Savoir si une formation est déjà dans mes vœux

**Compétences :** `frontend`

**User Story**
> En tant que **lycéen**, je veux voir sur la fiche si la formation est déjà dans ma liste, afin de ne pas l'ajouter deux fois.

**Critères d'acceptation**
- [ ] La fiche affiche « Dans vos vœux (n° 3) » et un bouton « Retirer » à la place de « Ajouter ».
- [ ] Le message d'erreur 409 de l'API n'apparaît plus en usage normal.

**Fichiers concernés :** `frontend/src/app/pages/formation.page.ts`

---

### [BOU-017] Afficher la pression sur la formation

**Compétences :** `frontend`

**User Story**
> En tant que **lycéen**, je veux voir combien il y a de candidats par place, afin de mesurer la concurrence.

**Critères d'acceptation**
- [ ] Tuile « Candidats par place » (arrondi à l'unité) sur la fiche.
- [ ] Texte d'aide : ce chiffre compte tous les vœux, pas les inscrits.

**Fichiers concernés :** `frontend/src/app/pages/formation.page.ts`

---

### [BOU-018] Filtrer par région

**Compétences :** `frontend`

**User Story**
> En tant que **lycéen**, je veux ne voir que les formations de ma région, afin de rester près de chez moi.

**Critères d'acceptation**
- [ ] Liste déroulante des régions dans le formulaire de recherche (le paramètre `region` existe déjà dans l'API).
- [ ] Le filtre se combine avec le texte et le type de formation.

**Fichiers concernés :** `frontend/src/app/pages/home.page.ts`, `frontend/src/app/core/api.service.ts`

---

### [BOU-019] Page « Comment ça marche ? »

**Compétences :** `frontend` `documentation`

**User Story**
> En tant que **parent d'élève**, je veux comprendre comment Boussole classe les vœux, afin de faire confiance à l'outil.

**Critères d'acceptation**
- [ ] Page `/methode` : sources des données, règles R-02 à R-06 en langage simple, limites.
- [ ] Lien dans le pied de page.

**Fichiers concernés :** `frontend/src/app/pages/method.page.ts` (à créer)

---

### [BOU-020] Afficher la version de l'application

**Compétences :** `backend` `devops`

**User Story**
> En tant que **équipe**, je veux connaître la version déployée, afin de diagnostiquer un problème signalé.

**Critères d'acceptation**
- [ ] `GET /actuator/info` renvoie la version du `pom.xml` et le commit Git.
- [ ] Le pied de page affiche la version.

**Fichiers concernés :** `backend/pom.xml`, `frontend/src/app/app.component.ts`

---

### [BOU-021] Animer le kanban et la définition de « terminé »

**Compétences :** `gestion de projet`

**User Story**
> En tant que **équipe**, je veux des règles de fonctionnement claires, afin de travailler ensemble sans friction.

**Critères d'acceptation**
- [ ] Définitions de « prêt » et de « terminé » rédigées dans le wiki.
- [ ] Revue du backlog : priorités, dépendances et colonne Backlog à jour.
- [ ] Premier point hebdo publié dans Discussions.

**Fichiers concernés :** wiki, kanban

---

### [BOU-022] Cahier de recette

**Compétences :** `tests & qualité` `analyse fonctionnelle`

**User Story**
> En tant que **équipe**, je veux une liste de vérifications manuelles avant chaque version, afin de ne rien casser pour les lycéens.

**Critères d'acceptation**
- [ ] Page wiki « Recette » : 15 scénarios minimum (recherche, fiche, ajout/retrait de vœux, profil, API injoignable, mobile…).
- [ ] Chaque scénario : étapes, résultat attendu, navigateur testé.

**Fichiers concernés :** wiki, page Recette (à créer)

---

### [BOU-023] Tester le classement cas par cas

**Compétences :** `tests & qualité` `backend`

**User Story**
> En tant que **équipe**, je veux des tests paramétrés sur toutes les bornes du classement, afin qu'une modification de règle ne passe jamais inaperçue.

**Critères d'acceptation**
- [ ] `@ParameterizedTest` couvrant 39,9 / 40 / 79,9 / 80 % et chaque type de bac autour de 10 %.
- [ ] Tests de `Chance.harder()` et `Chance.easier()`.

**Fichiers concernés :** `backend/src/test/java/fr/boussole/domain/`

---

### [BOU-024] Démarrer sans Docker en une commande

**Compétences :** `devops`

**User Story**
> En tant que **contributeur**, je veux lancer l'API sans installer Maven, afin de démarrer en 5 minutes.

**Critères d'acceptation**
- [ ] Maven Wrapper (`./mvnw`) ajouté au dossier `backend`.
- [ ] README : section « Sans Docker » mise à jour (Windows et macOS/Linux).

**Fichiers concernés :** `backend/mvnw` (à créer), `README.md`
**💡 Indices :** `mvn wrapper:wrapper` génère les fichiers.

---

### [BOU-025] Expliquer « sélective » et « non sélective »

**Compétences :** `frontend` `analyse fonctionnelle`

**User Story**
> En tant que **lycéen**, je veux comprendre ce qu'est une formation non sélective, afin de savoir que j'y ai droit sous conditions.

**Critères d'acceptation**
- [ ] Infobulle accessible (clavier) à côté de la mention « formation non sélective ».
- [ ] Texte relu, aligné sur les explications officielles de Parcoursup.

**Fichiers concernés :** `frontend/src/app/pages/home.page.ts`, `frontend/src/app/pages/formation.page.ts`

---

## 🟡 Intermédiaire

### [BOU-008] Recherche tolérante (accents, fautes, pluriels)

**Compétences :** `backend` `base de données`

**User Story**
> En tant que **lycéen**, je veux trouver « Génie électrique » en tapant « genie electrique », afin de chercher comme j'écris.

**Critères d'acceptation**
- [ ] Migration Flyway : extensions `unaccent` et `pg_trgm`, index adapté.
- [ ] Accents et casse ignorés ; résultats triés par pertinence.
- [ ] Test d'intégration de la requête.

**Fichiers concernés :** `backend/src/main/java/fr/boussole/repository/FormationRepository.java`, migration Flyway

---

### [BOU-010] API : inscription et connexion (JWT)

**Compétences :** `backend` `cybersécurité`

**User Story**
> En tant que **lycéen**, je veux créer mon compte, afin de retrouver ma liste de vœux sur tous mes appareils.

**Critères d'acceptation**
- [ ] `POST /api/auth/register` et `POST /api/auth/login` (mot de passe haché bcrypt).
- [ ] Spring Security : `/api/me/**` exige un jeton ; `/api/formations/**` reste public.
- [ ] `CurrentStudentService` lit l'élève depuis le jeton (le TODO est retiré).
- [ ] Tests : inscription, connexion, accès refusé sans jeton.

**Fichiers concernés :** `backend/src/main/java/fr/boussole/security/` (à créer), `backend/src/main/java/fr/boussole/service/CurrentStudentService.java`
**💡 Indices :** règle R-09 sur les mineurs.

---

### [BOU-011] Importer les vraies données Parcoursup

**Compétences :** `backend` `api & intégration` `data`

**User Story**
> En tant que **lycéen**, je veux consulter les vrais chiffres de chaque formation, afin de construire ma liste sur des données fiables.

**Critères d'acceptation**
- [ ] Import du jeu « Parcoursup — vœux de poursuite d'études et admissions » (open data, CSV) pour la dernière session.
- [ ] Correspondance des colonnes documentée dans la page « Sources des données » du wiki.
- [ ] Import idempotent (upsert sur le code Parcoursup) ; les formations de démonstration sont supprimées.
- [ ] Test sur un extrait du fichier (10 lignes) versionné dans les ressources de test.

**Fichiers concernés :** `backend/src/main/java/fr/boussole/integration/ParcoursupImporter.java` (à créer)
**💡 Indices :** lisez la page « Sources des données » du wiki.

---

### [BOU-012] API : comparer des formations

**Compétences :** `backend`

**User Story**
> En tant que **lycéen**, je veux comparer 2 à 4 formations côte à côte, afin de choisir entre elles.

**Critères d'acceptation**
- [ ] `GET /api/formations/compare?ids=2,1` renvoie les fiches dans l'ordre demandé.
- [ ] Moins de 2 ou plus de 4 identifiants : 400 ; un identifiant inconnu : 404.
- [ ] Le test `compareReturnsFormationsInTheRequestedOrder` n'est plus `@Disabled` et passe.

**Fichiers concernés :** `backend/src/main/java/fr/boussole/web/FormationController.java`

---

### [BOU-013] Liste de vœux en mode démonstration

**Compétences :** `frontend`

**User Story**
> En tant que **visiteur de la démo en ligne**, je veux tester la liste de vœux sur la version de démonstration, afin de découvrir l'outil sans installer l'API.

**Critères d'acceptation**
- [ ] En mode démo, ajout et retrait fonctionnent en mémoire, avec le même classement que l'API (règles R-02 à R-06 portées en TypeScript).
- [ ] Tests unitaires du classement côté front, sur les mêmes cas que `ChanceCalculatorTest`.

**Fichiers concernés :** `frontend/src/app/core/api.service.ts`, `frontend/src/app/core/chance.ts` (à créer)

---

### [BOU-015] Réordonner mes vœux

**Compétences :** `frontend` `backend`
**Dépend de :** BOU-005

**User Story**
> En tant que **lycéen**, je veux classer mes vœux par ordre de préférence, afin de préparer ma réflexion.

**Critères d'acceptation**
- [ ] Glisser-déposer (et boutons ↑ ↓ pour le clavier) sur la page « Mes vœux ».
- [ ] `PUT /api/me/voeux/ordre` avec la liste ordonnée des identifiants ; 400 si la liste ne correspond pas.

**Fichiers concernés :** `frontend/src/app/pages/wishes.page.ts`, `backend/src/main/java/fr/boussole/web/MeController.java`
**💡 Indices :** Angular CDK `DragDropModule`.

---

### [BOU-016] Choisir ses spécialités dans la liste officielle

**Compétences :** `frontend` `backend`

**User Story**
> En tant que **lycéen**, je veux choisir mes deux spécialités dans une liste, afin de ne pas faire de faute et de permettre des conseils adaptés.

**Critères d'acceptation**
- [ ] Liste des spécialités du bac général (référentiel dans une table), deux choix distincts.
- [ ] Pour un bac technologique : choix de la série (STMG, STI2D…) ; pour un bac pro : saisie libre.
- [ ] Migration de la colonne `specialties` vers une table de liaison.

**Fichiers concernés :** `frontend/src/app/pages/profile.page.ts`, migration Flyway

---

### [BOU-026] Formations à moins de X km

**Compétences :** `géomatique` `backend`

**User Story**
> En tant que **lycéen**, je veux chercher les formations à moins de 50 km de chez moi, afin de limiter mes frais de logement.

**Critères d'acceptation**
- [ ] Paramètre `aroundKm` : distance calculée depuis la ville de l'élève (formule de haversine ou PostGIS).
- [ ] Distance affichée dans chaque résultat.
- [ ] Commune de l'élève choisie dans le profil (API Géo).

**Fichiers concernés :** `backend/src/main/java/fr/boussole/repository/FormationRepository.java`, `frontend/src/app/pages/home.page.ts`

---

### [BOU-027] Carte des formations

**Compétences :** `géomatique` `frontend`

**User Story**
> En tant que **lycéen**, je veux voir les formations sur une carte, afin de repérer celles près de chez moi.

**Critères d'acceptation**
- [ ] Carte Leaflet / OpenStreetMap avec les résultats de la recherche ; regroupement des points proches.
- [ ] Clic sur un point : nom, établissement, lien vers la fiche.

**Fichiers concernés :** `frontend/src/app/pages/map.page.ts` (à créer)

---

### [BOU-028] Description et débouchés (ONISEP)

**Compétences :** `api & intégration` `backend`
**Dépend de :** BOU-011

**User Story**
> En tant que **lycéen**, je veux lire ce qu'on apprend dans une formation et ce qu'elle permet de faire, afin de choisir en connaissance de cause.

**Critères d'acceptation**
- [ ] Import des fiches formations de l'ONISEP (open data) et rapprochement avec les formations Parcoursup.
- [ ] Section « Ce que vous apprendrez » et « Et après ? » sur la fiche, avec lien vers la source.

**Fichiers concernés :** `backend/src/main/java/fr/boussole/integration/OnisepImporter.java` (à créer)

---

### [BOU-029] Insertion professionnelle (InserSup)

**Compétences :** `data` `api & intégration`
**Dépend de :** BOU-011

**User Story**
> En tant que **parent d'élève**, je veux connaître le taux d'emploi des diplômés, afin d'aider mon enfant à se projeter.

**Critères d'acceptation**
- [ ] Import des indicateurs d'insertion (InserSup, open data) quand ils existent pour la formation.
- [ ] Affichage prudent : taux d'emploi à 6, 12 et 18 mois, effectifs, « donnée indisponible » sinon.

**Fichiers concernés :** `backend/src/main/java/fr/boussole/integration/` 

---

### [BOU-030] Tests d'intégration avec une vraie base

**Compétences :** `tests & qualité` `base de données`

**User Story**
> En tant que **équipe**, je veux tester les requêtes et les migrations sur PostgreSQL, afin de détecter les erreurs SQL avant la production.

**Critères d'acceptation**
- [ ] Testcontainers PostgreSQL ; migrations Flyway appliquées sur une base vierge.
- [ ] Tests du `FormationRepository` (filtres combinés) et d'un parcours complet : profil → vœux → classement.

**Fichiers concernés :** `backend/src/test/java/fr/boussole/`

---

### [BOU-031] Tests du front

**Compétences :** `tests & qualité` `frontend`

**User Story**
> En tant que **équipe**, je veux des tests automatiques sur les composants, afin de modifier l'interface sans crainte.

**Critères d'acceptation**
- [ ] Outil de test installé (Jest ou Vitest) avec `npm test`.
- [ ] Tests de `ChanceBadgeComponent`, de `ApiService` (bascule sur les données factices) et de la page Mes vœux.

**Fichiers concernés :** `frontend/`

---

### [BOU-032] Accessibilité (RGAA)

**Compétences :** `ux/ui` `frontend`

**User Story**
> En tant que **lycéen malvoyant**, je veux utiliser Boussole au clavier et avec un lecteur d'écran, afin d'accéder à la même information.

**Critères d'acceptation**
- [ ] Audit Lighthouse accessibilité ≥ 95 sur toutes les pages.
- [ ] Barres « Qui est admis ? » accompagnées d'un texte lisible par les lecteurs d'écran.
- [ ] Titres hiérarchisés, focus visible, formulaires étiquetés.

**Fichiers concernés :** `frontend/src/`

---

### [BOU-033] Écrans d'inscription et de connexion

**Compétences :** `frontend` `cybersécurité`
**Dépend de :** BOU-010

**User Story**
> En tant que **lycéen**, je veux créer mon compte depuis l'application, afin de garder ma liste.

**Critères d'acceptation**
- [ ] Pages `/inscription` et `/connexion` ; jeton gardé en mémoire (pas de `localStorage` pour le jeton).
- [ ] Intercepteur HTTP ajoutant le jeton ; redirection vers `/connexion` sur 401.
- [ ] Routes protégées par un guard.

**Fichiers concernés :** `frontend/src/app/core/auth/` (à créer)

---

### [BOU-034] Évolution du taux d'accès sur plusieurs années

**Compétences :** `data` `backend` `frontend`
**Dépend de :** BOU-011

**User Story**
> En tant que **lycéen**, je veux voir si une formation devient plus ou moins accessible, afin de ne pas me fier à une seule année.

**Critères d'acceptation**
- [ ] Import de 3 sessions ; table d'historique par formation.
- [ ] Petit graphique sur la fiche ; tendance « en hausse / stable / en baisse ».

**Fichiers concernés :** `backend/src/main/java/fr/boussole/integration/`, `frontend/src/app/pages/formation.page.ts`

---

### [BOU-035] Exporter ma liste en PDF

**Compétences :** `backend`

**User Story**
> En tant que **lycéen**, je veux imprimer ma liste de vœux avec leurs classements, afin d'en parler avec mon professeur principal.

**Critères d'acceptation**
- [ ] `GET /api/me/voeux.pdf` : liste, classements, raisons, date d'édition, mention « classement indicatif ».
- [ ] Bouton « Télécharger en PDF » sur la page Mes vœux.

**Fichiers concernés :** `backend/src/main/java/fr/boussole/web/MeController.java`

---

### [BOU-036] Partager ma liste en lecture seule

**Compétences :** `backend` `cybersécurité`
**Dépend de :** BOU-010

**User Story**
> En tant que **lycéen**, je veux partager ma liste avec mes parents par un lien, afin d'en discuter avec eux.

**Critères d'acceptation**
- [ ] Lien de partage signé, révocable, expirant après 30 jours ; lecture seule, sans données de profil.
- [ ] Page publique `/partage/:jeton`.

**Fichiers concernés :** `backend/src/main/java/fr/boussole/web/ShareController.java` (à créer)

---

### [BOU-037] Calendrier Parcoursup et rappels

**Compétences :** `frontend` `backend`

**User Story**
> En tant que **lycéen**, je veux connaître les dates clés de Parcoursup, afin de ne rater aucune échéance.

**Critères d'acceptation**
- [ ] Frise des dates officielles de la session (table administrable, pas de date en dur dans le code).
- [ ] Bandeau « Plus que 5 jours pour formuler vos vœux » quand une échéance approche.

**Fichiers concernés :** `frontend/src/app/components/calendar.component.ts` (à créer)

---

### [BOU-038] Filtre « en apprentissage »

**Compétences :** `backend` `data`
**Dépend de :** BOU-011

**User Story**
> En tant que **lycéen**, je veux trouver les formations en apprentissage, afin d'être payé pendant mes études.

**Critères d'acceptation**
- [ ] Colonne `apprenticeship` importée depuis les données Parcoursup ; filtre dans l'API et le formulaire.
- [ ] Badge « Apprentissage » sur les résultats.

**Fichiers concernés :** `backend/src/main/java/fr/boussole/repository/FormationRepository.java`, migration Flyway

---

### [BOU-039] Écran de comparaison

**Compétences :** `frontend` `ux/ui`
**Dépend de :** BOU-012

**User Story**
> En tant que **lycéen**, je veux comparer côte à côte jusqu'à 4 formations, afin de voir leurs différences d'un coup d'œil.

**Critères d'acceptation**
- [ ] Case « Comparer » sur les résultats et dans « Mes vœux » ; page `/comparer?ids=…`.
- [ ] Tableau : taux d'accès, places, profil des admis, ville ; meilleure valeur mise en évidence sans couleur seule.

**Fichiers concernés :** `frontend/src/app/pages/compare.page.ts` (à créer)

---

### [BOU-040] Exporter et supprimer mes données

**Compétences :** `backend` `cybersécurité`
**Dépend de :** BOU-010

**User Story**
> En tant que **lycéen**, je veux récupérer ou supprimer toutes mes données, afin d'exercer mes droits RGPD.

**Critères d'acceptation**
- [ ] `GET /api/me/export` (JSON : profil, vœux) et `DELETE /api/me` (suppression définitive, cascade).
- [ ] Boutons dans le profil, avec confirmation.

**Fichiers concernés :** `backend/src/main/java/fr/boussole/web/MeController.java`

---

### [BOU-046] Mentions légales et protection des mineurs

**Compétences :** `analyse fonctionnelle` `documentation` `cybersécurité`

**User Story**
> En tant que **responsable du projet**, je veux un cadre RGPD adapté à des utilisateurs mineurs, afin d'être conforme dès l'inscription.

**Critères d'acceptation**
- [ ] Analyse documentée (wiki) : âge du consentement numérique en France (15 ans), information adaptée aux jeunes, minimisation.
- [ ] Politique de confidentialité rédigée en langage simple ; mentions légales.
- [ ] Points bloquants remontés en tickets.

**Fichiers concernés :** wiki, page RGPD (à créer)

---

## 🔴 Avancé

### [BOU-009] Mise à jour annuelle automatique des données

**Compétences :** `devops` `data`
**Dépend de :** BOU-011

**User Story**
> En tant que **équipe**, je veux que les nouvelles données Parcoursup soient importées dès leur publication, afin que Boussole reste à jour.

**Critères d'acceptation**
- [ ] Tâche planifiée détectant une nouvelle session dans l'open data et lançant l'import.
- [ ] Rapport d'import (lignes ajoutées, modifiées, rejetées) publié dans les journaux et par e-mail aux mainteneurs.
- [ ] Retour arrière possible vers la session précédente.

**Fichiers concernés :** `backend/src/main/java/fr/boussole/integration/`

---

### [BOU-041] Intégration continue GitHub Actions

**Compétences :** `devops` `tests & qualité`

**User Story**
> En tant que **équipe**, je veux que chaque Pull Request soit compilée et testée, afin de ne jamais casser `main`.

**Critères d'acceptation**
- [ ] Workflow `ci.yml` : `mvn verify` (Java 21) et `ng build` (Node 20), en parallèle, avec cache.
- [ ] Statut requis pour fusionner (règle de protection de `main`, à demander aux mainteneurs).

**Fichiers concernés :** `.github/workflows/ci.yml` (à créer)

---

### [BOU-042] Client TypeScript généré depuis l'OpenAPI

**Compétences :** `frontend` `devops`
**Dépend de :** BOU-041

**User Story**
> En tant que **équipe**, je veux que les types du front soient toujours ceux de l'API, afin de supprimer les erreurs de format.

**Critères d'acceptation**
- [ ] Génération du client depuis `/v3/api-docs` dans un script npm.
- [ ] `core/models.ts` remplacé par les types générés.
- [ ] La CI échoue si le client généré n'est pas à jour.

**Fichiers concernés :** `frontend/src/app/core/`

---

### [BOU-043] Déploiement dans le cloud

**Compétences :** `cloud` `devops`
**Dépend de :** BOU-041

**User Story**
> En tant que **équipe**, je veux une version en ligne mise à jour à chaque fusion, afin de faire tester de vrais lycéens.

**Critères d'acceptation**
- [ ] Images Docker publiées sur GitHub Container Registry.
- [ ] Déploiement chez un hébergeur européen, base managée, HTTPS.
- [ ] Secrets dans le gestionnaire de l'hébergeur, jamais dans le dépôt.

**Fichiers concernés :** `.github/workflows/deploy.yml` (à créer)

---

### [BOU-044] Observabilité

**Compétences :** `devops` `cloud`

**User Story**
> En tant que **équipe**, je veux suivre la santé du service, afin de tenir la charge pendant l'ouverture des vœux en janvier.

**Critères d'acceptation**
- [ ] Micrometer + endpoint Prometheus ; métriques métier (recherches, vœux ajoutés).
- [ ] Tableau de bord Grafana fourni en JSON dans le dépôt.
- [ ] Journaux structurés (JSON) en production.

**Fichiers concernés :** `backend/`

---

### [BOU-045] Formations similaires

**Compétences :** `ia` `data`
**Dépend de :** BOU-011

**User Story**
> En tant que **lycéen**, je veux découvrir des formations proches de celles qui m'intéressent, afin d'élargir mes choix.

**Critères d'acceptation**
- [ ] Similarité calculée sur des critères explicables (filière, mots du nom, profil des admis, taux d'accès), sans données personnelles.
- [ ] Section « Formations proches » sur la fiche, avec la raison de chaque suggestion.
- [ ] Évaluation documentée (pertinence jugée sur 30 exemples).

**Fichiers concernés :** `backend/src/main/java/fr/boussole/service/SimilarityService.java` (à créer)

---

### [BOU-047] Recherche rapide sur 20 000 formations

**Compétences :** `architecture` `base de données`
**Dépend de :** BOU-008

**User Story**
> En tant que **équipe**, je veux une recherche en moins de 200 ms sur toutes les formations, afin de tenir le pic de janvier.

**Critères d'acceptation**
- [ ] Index adaptés (trigrammes, filtres) ; plan d'exécution documenté.
- [ ] Test de charge documenté (k6 ou Gatling) : 200 requêtes/s.

**Fichiers concernés :** `backend/src/main/java/fr/boussole/repository/`, migration Flyway

---

### [BOU-048] Application installable (PWA) et mode hors ligne

**Compétences :** `mobile` `frontend`

**User Story**
> En tant que **lycéen**, je veux installer Boussole sur mon téléphone et consulter ma liste sans réseau, afin d'y accéder au lycée.

**Critères d'acceptation**
- [ ] Manifest, icônes, service worker ; liste de vœux et fiches consultées disponibles hors connexion.
- [ ] Bandeau « hors connexion » et date des données affichées.

**Fichiers concernés :** `frontend/`
**💡 Indices :** `ng add @angular/pwa`.

---

### [BOU-049] Durcir la sécurité de l'API

**Compétences :** `cybersécurité`
**Dépend de :** BOU-041

**User Story**
> En tant que **équipe**, je veux une API résistante aux attaques courantes, afin de protéger des comptes de mineurs.

**Critères d'acceptation**
- [ ] En-têtes de sécurité, limitation des tentatives de connexion, journalisation des échecs.
- [ ] Scan OWASP ZAP en CI sans alerte haute.
- [ ] Dépendances vérifiées (Dependabot ou OWASP Dependency-Check).

**Fichiers concernés :** `backend/src/main/java/fr/boussole/security/`, `.github/workflows/`

---

### [BOU-050] Valider le classement sur les données historiques

**Compétences :** `data` `analyse fonctionnelle`
**Dépend de :** BOU-034

**User Story**
> En tant que **équipe**, je veux vérifier que « sûr » veut vraiment dire « très probable » sur les années passées, afin d'ajuster les seuils honnêtement.

**Critères d'acceptation**
- [ ] Étude sur les données publiques de plusieurs sessions : stabilité des taux d'accès, effet du type de bac.
- [ ] Rapport dans le wiki et proposition de nouveaux seuils pour R-02 / R-03.

**Fichiers concernés :** `analysis/` (à créer), wiki

---
