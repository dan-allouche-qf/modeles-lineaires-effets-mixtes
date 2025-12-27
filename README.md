# Modèles Linéaires à Effets Mixtes (LMM)

**Travail d'Étude et de Recherche (TER)**

**Auteurs :** Dan Allouche & Manon Abisseror  
**Date :** 27 Mai 2019

---

## Présentation du projet

Ce projet constitue une étude approfondie de la transition du modèle linéaire classique vers les **modèles mixtes**. Ces derniers permettent de traiter des données dépendantes (mesures répétées, données de panel) en combinant des effets fixes et des effets aléatoires.

Le travail s'articule autour de la formalisation mathématique suivante :

$$Y = X\theta + Z\beta + \epsilon$$

où $\theta$ représente les effets fixes (définissant la moyenne du modèle) et $\beta$ les effets aléatoires (définissant la variance du modèle).

## Contenu théorique

L'étude détaille les concepts statistiques fondamentaux nécessaires à la compréhension des modèles complexes :

### Chapitre 1 : Du modèle linéaire aux modèles mixtes
**Fondements du modèle linéaire :**
- Définition et hypothèses du modèle linéaire
- Rappels sur les **Moindres Carrés Ordinaires (MCO)**
- Tests statistiques (**Student**, **Fisher**)
- Introduction aux **Moindres Carrés Généralisés (MCG)**
- Sélection de modèles
- Application sur les données de panel : Sleepstudy

### Chapitre 2 : Modèle linéaire mixte
**Estimation des paramètres :**
- Étude de la variance et des structures de corrélation
- Méthodes du **Maximum de Vraisemblance (ML)** et du **Maximum de Vraisemblance Restreint (REML)**
- Mise en œuvre de l'**algorithme EM** (Expectation-Maximization) pour l'optimisation
- Estimation de θ à Σ connu
- Estimation de Σ par ANOVA

**Inférence et sélection :**
- Prédiction des effets aléatoires via le **BLUP** (Best Linear Unbiased Predictor)
- Utilisation des critères d'information (**BIC**, AIC) pour la sélection du modèle optimal
- Tests statistiques (Wald, rapport de vraisemblance)
- Analyse de la validité du modèle (résidus, effets aléatoires)

### Chapitre 3 : Packages de R
- Présentation des packages R pour les modèles mixtes
- Utilisation du package `lmer` (fonction principale de `lme4`)
- Suite de l'analyse des données Sleepstudy
- Simulation

## Application pratique avec R

L'étude théorique est illustrée par une analyse complète du jeu de données **`sleepstudy`** (Belencky et al., 2003), traitant de l'impact de la privation de sommeil sur le temps de réaction.

### Outils utilisés :
- **Langage :** R
- **Packages :** `lme4` (fonction `lmer`), `nlme`, `lattice` pour la visualisation
- **Modélisation :** Comparaison de modèles à pentes et ordonnées à l'origine aléatoires

### Résultats principaux :
Le projet démontre la supériorité des modèles mixtes pour l'analyse de données longitudinales, en validant notamment un modèle ajusté (modèle `m6` dans le rapport) qui minimise le critère BIC tout en respectant les hypothèses sur les résidus.

## Extensions abordées

Le document évoque également des extensions possibles :
- Modèles non-linéaires à effets mixtes
- Modèles linéaires généralisés mixtes (MLGM)
- Méthodes d'estimation avancées (algorithme SAEM)

## Fichiers du projet

- `Modeles_Lineaires_Effets_Mixtes.pdf` : Document principal contenant l'ensemble de l'étude théorique et pratique

## Bibliographie

Le document fait référence à de nombreuses sources académiques incluant :
- Ouvrages sur le modèle linéaire et ses extensions
- Thèses de doctorat sur les modèles mixtes
- Documentation universitaire (Toulouse, Grenoble, Lyon, Montpellier, Rennes, Lille)
- Documentation des packages R

## Applications

Les modèles mixtes sont particulièrement utiles pour :
- L'analyse de données de panel
- Les mesures répétées
- Les données corrélées avec structure hiérarchique
- Les études longitudinales

---

*Pour plus de détails sur les démonstrations mathématiques et les codes de simulation, veuillez consulter le fichier `Modeles_Lineaires_Effets_Mixtes.pdf` présent dans ce dépôt.*

