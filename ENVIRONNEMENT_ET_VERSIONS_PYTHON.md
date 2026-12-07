# Environnement et versions Python
**Étudiante :** Zaineb ELKHAL  
**Groupe :** Groupe 2 Finance  
**Projet :** Analyse et prévision du point mort d'inflation américain à 10 ans (T10YIE)

## 1. Environnement d'exécution
Le notebook fourni a été réalisé sur **Google Colab**, avec Python et les bibliothèques scientifiques suivantes :
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

Le PDF du notebook ne précise pas le numéro exact de version de Python ni les versions des bibliothèques. Il ne faut donc pas présenter des numéros de versions comme s'ils avaient été relevés pendant l'épreuve. Pour afficher les versions réelles de l'environnement Colab utilisé, exécuter la cellule ci-dessous dans le notebook.

## 2. Vérification des versions installées
```python
import sys
import numpy as np
import pandas as pd
import matplotlib
import seaborn as sns
import sklearn

print("Python :", sys.version)
print("NumPy :", np.__version__)
print("Pandas :", pd.__version__)
print("Matplotlib :", matplotlib.__version__)
print("Seaborn :", sns.__version__)
print("Scikit-learn :", sklearn.__version__)
```

## 3. Fichier requirements.txt
Les dépendances principales du notebook sont listées dans `requirements.txt`. Pour installer les bibliothèques dans un environnement Python local :

```bash
pip install -r requirements.txt
```

Google Colab fournit déjà un environnement Python ; l'installation manuelle n'est généralement pas nécessaire si les bibliothèques sont disponibles.

## 4. Imports nécessaires aux cellules de modélisation
Le PDF montre les imports de base, mais les cellules de modélisation utilisent aussi des fonctions et classes qui ne figurent pas dans la première cellule d'importation. Pour exécuter toutes les cellules de modélisation affichées, ajouter les imports correspondants :

```python
from sklearn.impute import SimpleImputer
from sklearn.linear_model import Ridge
from sklearn.ensemble import GradientBoostingRegressor
from sklearn.metrics import mean_squared_error, mean_absolute_error
```

La figure 5 utilise également les éléments suivants de Matplotlib :

```python
from matplotlib.patches import FancyBboxPatch, FancyArrowPatch
```

## 5. Paramètres à vérifier dans le notebook
Le PDF fait référence à `H`, `SEED` et `data_path`, sans montrer leurs définitions dans les pages fournies. Vérifier qu'ils sont définis avant leur utilisation. D'après la logique du notebook, l'horizon de prévision est de cinq jours ; confirmer que `H = 5` est bien la valeur retenue dans le notebook source.

## 6. Remarque sur la reproductibilité
Les versions exactes doivent être copiées depuis la sortie de la cellule de vérification exécutée dans le même environnement que le notebook. Le présent document ne suppose pas de versions qui ne sont pas indiquées dans le PDF.
