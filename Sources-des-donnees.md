# Sources des données — Boussole

> ⚠️ À lire **avant** tout ticket d'import (BOU-011, BOU-028, BOU-029, BOU-034).

## 1. Open data Parcoursup

- Portail : `https://data.enseignementsup-recherche.gouv.fr/` (ministère de l'Enseignement supérieur et de la Recherche).
- Jeu de données : « Parcoursup — vœux de poursuite d'études et de réorientation dans l'enseignement supérieur et réponses des établissements », une version par session.
- Format : CSV (séparateur `;`), une ligne par formation ; licence Ouverte Etalab 2.0.
- Colonnes utiles (à vérifier sur la session importée, les intitulés changent parfois) : code de la formation, intitulé, filière, établissement, commune, département, région, coordonnées GPS, sélectivité, capacité, nombre de candidats, taux d'accès, répartition des admis par type de bac, par mention, part de boursiers.

La correspondance exacte colonne ↔ champ de `formation` est à documenter **ici** dans le cadre de BOU-011.

## 2. ONISEP (BOU-028)

- Données ouvertes de l'ONISEP : description des formations, métiers associés ; licence Ouverte.
- Rapprochement avec Parcoursup par code de formation ou, à défaut, par intitulé + établissement (à documenter).

## 3. InserSup (BOU-029)

- Indicateurs d'insertion professionnelle des diplômés (taux d'emploi à 6, 12, 18 mois), publiés en open data par le ministère.
- Ne jamais afficher un indicateur calculé sur un effectif trop faible (seuil à fixer, ex. 20 diplômés).

## 4. Obligations

- **Citer la source** sur chaque fiche (« Source : Parcoursup, session 2025, données ouvertes MESR »).
- **Dater** les chiffres (session) ; ne jamais mélanger deux sessions sans le dire.
- **Données de démonstration** : les formations `DEMO-xxx` sont fictives et doivent disparaître dès l'import réel.
