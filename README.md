#  Prédiction de la Température à Paris avec PyTorch

##  Objectif
Prédire la température du jour suivant à Paris à partir des **7 jours précédents**.

---

##  Dataset
Les données proviennent du dataset Kaggle :  
 [City Temperature (Daily Temperature of Major Cities)](https://www.kaggle.com/datasets/sudalairajkumar/daily-temperature-of-major-cities)

Avant d’exécuter le projet, téléchargez le dataset et placez-le dans un dossier `data/` à la racine du dépôt.

---

##  Modèle
- Framework : **PyTorch**
- Architecture : **MLP (Multi-Layer Perceptron)**
- Entrées : températures des **7 derniers jours**
- Sortie : température prédite du **jour suivant**

---

## Expérimentations
Le projet explore différentes fonctions d’activation :
- **ReLU**
- **GELU**
- **SiLU**
- **Sigmoid**

Les résultats détaillés (comparaisons et courbes d’apprentissage) sont présentés dans le notebook.

---

##  Utilisation
1. Cloner le repo :
   ```bash
   git clone https://github.com/mariammdssn/temperature-prediction-pytorch.git
   cd temperature-prediction-pytorch

