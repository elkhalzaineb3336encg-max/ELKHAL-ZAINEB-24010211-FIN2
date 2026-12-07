# Fiche de projet, sources et références

**Étudiante :** Zaineb ELKHAL  
**Groupe :** Groupe 2 Finance  
**Sujet :** Analyse et prévision du point mort d'inflation américain à 10 ans (T10YIE)

## Données
Fichier `DATA CC.csv`, contenant `observation_date` et `T10YIE`. Le notebook présente 6 222 observations, 255 valeurs manquantes (4,1 %) et aucune date dupliquée. Période affichée : 2003–2026.

## Outils
Python, Google Colab, NumPy, Pandas, Matplotlib, Seaborn et Scikit-learn.

## Méthodes
Analyse descriptive, variations quotidiennes, volatilité glissante sur 21 jours, autocorrélations, variables retardées, momentum, Ridge Regression et Gradient Boosting.

## Résultats de validation
Naïf : RMSE 0,0953 ; MAE 0,0693.  
Ridge : RMSE 0,0965 ; MAE 0,0690.  
Gradient Boosting : RMSE 0,1007 ; MAE 0,0718.

## Références documentaires
- Notebook Google Colab exporté en PDF : `ZAINEB ELKHAL 24010211 - Colab CC.pdf` (07/12/2026).
- Fichier de données : `DATA CC.csv`.

**À compléter :** la source institutionnelle originale de `DATA CC.csv` et la fiche attribuée par l'enseignant ne figurent pas dans le PDF reçu. Elles doivent être ajoutées sans supposition.
