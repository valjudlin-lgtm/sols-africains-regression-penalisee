# Prédire le carbone d'un sol à partir de son spectre infrarouge

**Régression pénalisée en grande dimension : 1 157 sols, 3 563 variables**

Mesurer le carbone organique d'un sol en laboratoire est long et coûteux. Peut-on le prédire à partir de la lumière infrarouge qu'il absorbe ? Et quelles longueurs d'onde peut-on interpréter de façon fiable ?

## Résultats

Il y a trois fois plus de variables que d'observations : les moindres carrés s'ajustent parfaitement à l'apprentissage (R² = 1) et échouent complètement sur le test (RMSE de 264, contre 1,18 en prédisant la moyenne).

| Modèle (λ min) | RMSE de test | R² de test | Longueurs d'onde gardées |
|---|---|---|---|
| Ridge | 0,513 | 0,810 | 3 563 |
| **Lasso** | **0,436** | **0,863** | 57 |
| **Elastic net** (α = 0,5) | 0,437 | 0,862 | 122 |

**Prédiction :** le Lasso et l'elastic net font aussi bien l'un que l'autre, et mieux que Ridge sur les 10 découpages aléatoires testés.

**Interprétation :** les longueurs d'onde voisines sont très corrélées, donc la sélection du Lasso change d'un échantillon à l'autre. Sur 100 sous-échantillons, seules 5 longueurs d'onde sont choisies au moins 80 % du temps par le Lasso, contre 51 par l'elastic net.

## Méthode

1. Retrait de la bande d'absorption du CO₂ (15 variables).
2. Découpage 75 / 25, choix de λ par validation croisée à 10 groupes, avec les mêmes groupes pour les trois modèles.
3. Stabilité de la sélection : 100 sous-échantillons de moitié.
4. Robustesse de la prédiction : 10 découpages apprentissage / test.

## Reproduire

1. Télécharger `training.csv` sur [Kaggle – AfSIS Soil Properties](https://www.kaggle.com/competitions/afsis-soil-properties/data) et le placer dans ce dossier.
2. Installer les packages R `data.table` et `glmnet`.
3. Ouvrir `prediction_carbone_sol.Rmd` dans RStudio et cliquer sur **Knit** (LaTeX nécessaire pour le PDF).

Le rapport complet est dans [`rapport.pdf`](rapport.pdf).

## Contexte

Projet du cours de statistique en grande dimension, Master 2 Statistique et Sciences des Données, Université Grenoble Alpes (décembre 2026).

**Keevson Val** · [GitHub](https://github.com/valjudlin-lgtm) · [LinkedIn](https://www.linkedin.com/in/keevson-judlin-val-095baa2b5)
