# Projet T10YIE — ZAINEB ELKHAL, Groupe 2 Finance

## Présentation du projet
Ce projet étudie l'évolution du point mort d'inflation américain à 10 ans (T10YIE) et compare des approches de prévision de sa variation à cinq jours.

## Structure du dépôt
- `presentation/` : présentation de six diapositives en PPTX et PDF.
- `figures/` : cinq graphiques séparés en PNG.
- `video/` : emplacement prévu pour la vidéo personnelle `demonstration.mp4`.
- `docs/` : fiche de projet, sources et références.
- `requirements.txt` : bibliothèques Python nécessaires.

## Données
Le notebook utilise `DATA CC.csv`, avec les colonnes `observation_date` et `T10YIE`.
- 6 222 observations initiales.
- Période affichée : 2003 à 2026.
- 255 valeurs manquantes (4,1 %).
- Aucune date dupliquée.
- Minimum : 0,04 % le 20/11/2008.
- Maximum : 3,02 % le 21/04/2022.

## Méthodologie
Les variables explicatives visibles dans le notebook sont `niveau_t`, `lag_1`, `lag_5`, `lag_21`, `mom_5` et `vol_21`. La cible est la variation du T10YIE à cinq jours. Le découpage est chronologique : 70 % entraînement, 15 % validation et 15 % test, avec une purge de cinq jours entre les blocs.

## Résultats de validation
| Modèle | RMSE | MAE |
|---|---:|---:|
| Naïf (Δ = 0) | 0,0953 | 0,0693 |
| Ridge (défaut) | 0,0965 | 0,0690 |
| Gradient Boosting (défaut) | 0,1007 | 0,0718 |

Le modèle naïf obtient le RMSE le plus faible ; Ridge obtient le MAE le plus faible. Le Gradient Boosting ne dépasse pas la référence naïve sur ces résultats de validation.

## Exécution
1. Ouvrir le notebook Google Colab fourni avec le projet.
2. Vérifier le chemin d'accès au fichier `DATA CC.csv`.
3. Exécuter les cellules dans l'ordre.
4. Consulter les graphiques et le tableau de validation.

## Vidéo de démonstration
Enregistrer une capture d'écran commentée individuelle en français de 60 à 90 secondes, en montrant les résultats déjà produits pendant l'épreuve. Le fichier attendu est `video/demonstration.mp4` (720p minimum, 16:9 conseillé, voix audible). Si le fichier est hébergé ailleurs, ajouter ici un lien de lecture accessible à l'enseignant sans demande d'autorisation et tester ce lien avant la remise.

## Vérifications techniques à faire
Le PDF exporté du notebook ne permet pas de confirmer toutes les définitions/imports nécessaires aux cellules de modélisation. Vérifier dans le notebook source les définitions de `H`, `SEED`, `data_path` et les imports de `SimpleImputer`, `Ridge`, `GradientBoostingRegressor`, `mean_squared_error` et `mean_absolute_error`. Le score final sur l'ensemble test n'apparaît pas dans le PDF fourni ; aucun score de test n'est donc indiqué ici.

## Sources
- Notebook Google Colab exporté : `ZAINEB ELKHAL 24010211 - Colab CC.pdf`.
- Jeu de données local : `DATA CC.csv`. La source institutionnelle initiale du CSV n'est pas identifiée dans le PDF et doit être complétée à partir des informations fournies par l'enseignant ou du fichier d'origine.
