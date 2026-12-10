# Cahier des charges fonctionnel — Boussole

## 1. Contexte

Chaque année, près d'un million de candidats formulent leurs vœux sur Parcoursup, parmi plus de 20 000 formations. Beaucoup de lycéens construisent leur liste **sans savoir qui est réellement admis** dans les formations qu'ils visent : certains s'autocensurent, d'autres ne mettent aucun vœu « sûr » et se retrouvent sans proposition.

Ces chiffres sont publics (open data Parcoursup), mais dispersés et peu lisibles. Boussole les rend **compréhensibles** et aide à construire une liste **équilibrée**.

### Objectifs

- Rendre lisibles les chiffres publics de chaque formation (taux d'accès, profil des admis).
- Classer chaque vœu en « sûr », « équilibré » ou « ambitieux », **avec ses raisons** (R-05).
- Encourager une liste équilibrée : assez de vœux sûrs, et au moins un vœu ambitieux (R-06).
- Ne jamais prétendre prédire une admission.

## 2. Personas

| Persona | Profil | Besoin principal |
|---|---|---|
| **Yanis, 17 ans, Lyon** | Terminale générale, maths + NSI, vise une mention bien | Savoir si un BUT Informatique est accessible et quoi mettre en vœux sûrs |
| **Clara, 18 ans, Saint-Étienne** | Bac technologique STI2D | Trouver les formations où les bacheliers technologiques sont bien représentés |
| **Mehdi, 18 ans, Lille** | Bac professionnel, premier de sa famille à viser le supérieur | Oser candidater en BTS sans se décourager |
| **Mme Durand, professeure principale** | 30 élèves à accompagner | Un outil simple à recommander, qui explique ses classements |
| **Contributeur** | Développeur, du débutant au confirmé | Un ticket clair, un environnement qui démarre en une commande, une revue bienveillante |

## 3. Périmètre

### Inclus dans le MVP

- Recherche de formations (texte, type, région), fiche détaillée avec le profil des admis.
- Profil de l'élève (type de bac, mention visée, spécialités).
- Liste de vœux (10 au maximum), classement de chaque vœu et équilibre de la liste.
- Compte élève (connexion), export et suppression des données.

### Hors MVP (évolutions)

- Débouchés (ONISEP) et insertion professionnelle (InserSup) : BOU-028, BOU-029.
- Formations similaires (BOU-045), application installable (BOU-048).
- **Jamais** : vente de données, publicité, classement des lycées ou des élèves, prédiction d'admission présentée comme certaine.

## 4. Exigences fonctionnelles

Les identifiants `F-xx` sont référencés dans le [Backlog](Backlog).

### 4.1 Formations

| Id | Exigence |
|---|---|
| F-01 | Rechercher par texte (nom, établissement, ville), type de formation et région. |
| F-02 | Voir la fiche : taux d'accès, places, candidats, profil des admis (bac, mentions), boursiers. |
| F-03 | Comparer 2 à 4 formations côte à côte. |

### 4.2 Vœux

| Id | Exigence |
|---|---|
| F-10 | Ajouter ou retirer une formation de sa liste (10 vœux maximum). |
| F-11 | Voir le classement de chaque vœu et ses raisons. |
| F-12 | Voir l'équilibre de la liste et un conseil en une phrase. |
| F-13 | Réordonner, exporter (PDF) et partager sa liste. |

## 5. Règles métier

| Id | Règle |
|---|---|
| **R-01** | 10 vœux au maximum dans la liste, comme sur Parcoursup. |
| **R-02** | Point de départ selon le taux d'accès : ≥ 80 % → **sûr** ; de 40 à 80 % → **équilibré** ; < 40 % → **ambitieux**. |
| **R-03** | Si moins de 10 % des admis ont le même type de bac que l'élève : un cran plus ambitieux. |
| **R-04** | Mention visée : TB et moins de 30 % d'admis avec TB → un cran plus sûr ; sans mention et plus de 50 % d'admis avec B ou TB → un cran plus ambitieux. |
| **R-05** | Le classement est **indicatif** et toujours accompagné de ses raisons. Aucun texte ne parle de « chances d'être pris » ni de pourcentage d'admission personnel. |
| **R-06** | Équilibre : au moins 2 vœux sûrs conseillés ; si la liste a assez de vœux sûrs et aucun ambitieux, encourager à en ajouter un. |
| **R-07** | Couleurs : sûr `#16A34A`, équilibré `#2563EB`, ambitieux `#9333EA` (jamais de rouge : ambitieux n'est pas un échec). Le texte accompagne toujours la couleur. |
| **R-08** | Les données de l'élève (profil, vœux) ne sont accessibles qu'à lui ; chaque requête filtre sur l'élève connecté. |
| **R-09** | Utilisateurs souvent **mineurs** : minimisation des données (ni nom de famille, ni établissement d'origine, ni notes), information en langage simple, consentement adapté à l'âge (BOU-046). |

## 6. Exigences non fonctionnelles

- **Pic de charge** en janvier–mars (ouverture des vœux) : recherche < 200 ms (BOU-047).
- **Accessibilité** : RGAA ; l'information n'est jamais portée par la couleur seule.
- **Sobriété** : pas de bibliothèque front lourde sans justification.

## 7. Glossaire

| Terme | Définition |
|---|---|
| **Parcoursup** | Plateforme nationale d'admission dans l'enseignement supérieur. |
| **Taux d'accès** | Part des candidats ayant reçu une proposition d'admission dans la formation. |
| **Formation sélective** | Formation qui peut refuser un candidat (BUT, BTS, CPGE, écoles…). Une licence est non sélective, sous conditions. |
| **BUT** | Bachelor universitaire de technologie (3 ans, en IUT). |
| **CPGE** | Classe préparatoire aux grandes écoles. |
| **ONISEP** | Office national d'information sur les enseignements et les professions. |
| **InserSup** | Dispositif public de mesure de l'insertion professionnelle des diplômés. |
