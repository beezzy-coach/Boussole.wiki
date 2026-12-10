# Maquettes — Boussole

> Maquettes texte, à transformer en vraies maquettes par l'équipe.

## 1. Recherche

```
┌────────────────────────────────────────────────────────────────┐
│ 🧭 Boussole                 Formations  Mes vœux  Mon profil   │
├────────────────────────────────────────────────────────────────┤
│               Après le bac, je vais où ?                       │
│ ┌────────────────────────────────────────────────────────────┐ │
│ │ [ informatique, Lyon…     ] [Type ▾] [Région ▾] [Rechercher]│ │
│ └────────────────────────────────────────────────────────────┘ │
│ 12 formation(s)                                                │
│ ┌────────────────────────────────────────────────────────────┐ │
│ │ BUT Informatique · BUT                    [ + Mes vœux ]   │ │
│ │ IUT de Lyon — Lyon                                         │ │
│ │ Taux d'accès : 28 %   · 4 candidats par place              │ │
│ └────────────────────────────────────────────────────────────┘ │
│                     [ Voir plus ] (BOU-002)                    │
└────────────────────────────────────────────────────────────────┘
```

## 2. Fiche formation

```
← Toutes les formations
BUT Informatique
BUT · IUT de Lyon — Lyon (69) · session 2025
┌─────────┐ ┌────────┐ ┌───────────┐ ┌────────────┐
│ Taux    │ │ Places │ │ Candidats │ │ Boursiers  │
│ d'accès │ │  48    │ │  1 240    │ │   27 %     │
│  28 %   │ └────────┘ └───────────┘ └────────────┘
└─────────┘
Qui est admis ?
Bac général        ██████████████░░░░  60 %
Bac technologique  █████████░░░░░░░░░  38 %
Bac professionnel  ░░░░░░░░░░░░░░░░░░   2 %
Mention TB : 18 % · B : 33 %
[ Ajouter à mes vœux ]   ou   ✔ Dans vos vœux (n° 3) [Retirer] (BOU-014)
```

## 3. Mes vœux

```
┌─────────────────────────────────────────────────┐
│ 2 sûrs · 3 équilibrés · 1 ambitieux             │
│ Votre liste est équilibrée.                     │
└─────────────────────────────────────────────────┘
6 / 10 vœux                    [Télécharger en PDF] (BOU-035)
1. Licence Informatique — Université de Lyon   (Vœu sûr)
   ▸ Pourquoi ce classement ?
2. BUT Informatique — IUT de Lyon              (Vœu ambitieux)
   ▸ Taux d'accès de 28 % : point de départ « Vœu ambitieux ».
⋮⋮ glisser pour réordonner (BOU-015)
```

## 4. Mon profil

```
Mon bac              [Bac général ▾]
Mention que je vise  [Bien ▾]
Mes spécialités      [Mathématiques ▾] [NSI ▾]  (BOU-016)
[ Enregistrer ]  → « vos vœux ont été reclassés »
```

## Arbre de composants

```
AppComponent (en-tête, bandeau données factices, pied de page)
├── HomePage (recherche, résultats)
├── FormationPage (fiche, profil des admis)
├── WishesPage (équilibre, liste classée) ── ChanceBadgeComponent
└── ProfilePage (bac, mention, spécialités)
```
