# ImmoMaroc Analytics

Interface web de Machine Learning pour le marché immobilier marocain : estimation de prix,
classification automatique du bien et segmentation du marché.

Le projet s'appuie sur le jeu de données `immobilier_maroc.csv` (510 lignes brutes, 500 après
nettoyage) et reproduit le pipeline du notebook de référence avec `random_state=42`.

---

## Fonctionnalités

- **Simulateur d'estimation** : prix prédit par régression linéaire, fourchette d'erreur,
  prix au m², percentile et comparaison avec la médiane de la ville.
- **Classification** : catégorie du bien (`Abordable`, `Moyen`, `Premium`) prédite par un
  Random Forest, avec probabilités par classe.
- **Segmentation KMeans** : rattachement du bien à l'un des 3 segments du marché.
- **Tableau de bord du marché** : distribution des prix, prix médian par ville, prix au m²,
  typologies, corrélations et nuage de points surface / prix.
- **Section modèles** : métriques, matrice de confusion, rapport par classe, coefficients.
- **Explorateur de biens** : recherche, filtres (ville, type, catégorie), tri et pagination
  sur les 500 biens nettoyés.
- Interface **en français**, thème sombre, responsive, Chart.js servi localement.

---

## Stack

| Couche | Technologie |
| --- | --- |
| API | Flask |
| Modélisation | scikit-learn, pandas, NumPy, joblib |
| Front end | HTML / CSS / JavaScript natif, Chart.js 4.4.1 (local) |

---

## Démarrage

### 1. Environnement

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### 2. (Ré)entraînement des modèles

Le dépôt contient déjà `models/bundle.joblib` et les fichiers `static/data/*.json`.
Pour les régénérer :

```powershell
python train_models.py
```

### 3. Lancement

```powershell
python app.py
```

Ouvrir ensuite **http://127.0.0.1:5000**.

Le port peut être changé avec la variable d'environnement `PORT` :

```powershell
$env:PORT=8000; python app.py
```

---

## Structure

```
immomaroc-analytics/
├── app.py                     # API Flask + rendu de l'interface
├── train_models.py            # nettoyage, entraînement, export des artefacts
├── requirements.txt
├── README.md
├── data/
│   └── immobilier_maroc.csv   # jeu de données source
├── models/
│   └── bundle.joblib          # préprocesseurs, modèles, analytics, listings
├── static/
│   ├── css/style.css
│   ├── js/app.js
│   ├── vendor/chart.umd.js
│   └── data/
│       ├── analytics.json     # agrégats EDA + métriques + clusters
│       └── biens.json         # 500 biens enrichis (catégorie, segment)
└── templates/
    └── index.html
```

---

## API

| Méthode | Route | Description |
| --- | --- | --- |
| GET | `/` | Interface web |
| GET | `/api/meta` | Villes, quartiers, types, états, plages, métriques |
| GET | `/api/analytics` | Agrégats du marché, résultats des modèles, clusters |
| POST | `/api/predict` | Estimation d'un bien (JSON) |
| GET | `/api/biens` | Explorateur paginé : `q`, `ville`, `type`, `categorie`, `sort`, `page`, `per_page` |

Exemple d'estimation :

```json
{
  "ville": "Casablanca",
  "quartier": "Maarif",
  "type_bien": "Appartement",
  "etat": "Bon état",
  "superficie_m2": 90,
  "nb_chambres": 2,
  "nb_salles_bain": 2,
  "etage": 3,
  "age_bien_ans": 8,
  "proximite_ecole": true,
  "proximite_transport": true,
  "proximite_commerces": true
}
```

---

## Résultats des modèles

### Régression du prix — régression linéaire

| Métrique | Valeur |
| --- | --- |
| R² (test) | **0,8281** |
| R² (entraînement) | 0,8629 |
| MAE | 684 936 MAD |
| RMSE | 969 603 MAD |
| R² validation croisée (5 folds) | 0,8518 ± 0,0255 |

### Classification de la catégorie (test)

| Modèle | Accuracy | F1 macro | F1 · CV 5 folds |
| --- | --- | --- | --- |
| SVM | 0,72 | 0,573 | 0,689 |
| KNN | 0,70 | 0,635 | 0,760 |
| Decision Tree | 0,82 | 0,799 | 0,831 |
| **Random Forest** | **0,85** | **0,838** | **0,882** |

### Clustering KMeans (k = 3)

| Segment | Biens | Surface moy. | Prix moyen | Lecture |
| --- | --- | --- | --- | --- |
| Cœur urbain connecté | 165 | 103 m² | 1,28 M MAD | Toujours proche des transports, catégories mixtes |
| Villas & grand standing | 153 | 300 m² | 5,77 M MAD | 94 % de Premium |
| Périphérie accessible | 182 | 97 m² | 1,19 M MAD | Sans transport proche, davantage d'Abordable |

Silhouette : **0,182** à k = 3 (séparation modérée, cohérente avec un marché continu).

---

## Notes méthodologiques

- **Métriques honnêtes.** Le notebook d'origine atteignait un R² de 0,9487 en incluant
  `prix_par_m2` parmi les variables : cette colonne est calculée à partir du prix cible et
  constitue une fuite de données. Le pipeline déployé l'exclut et obtient **0,8281** sur le test.
  La variante `log(prix)` a aussi été testée (R² = −0,0631) et n'a pas été retenue.
- **Pas de recherche d'hyperparamètres** (`GridSearchCV` / `RandomizedSearchCV`), conformément
  au cahier des charges. Les modèles utilisent leurs paramètres par défaut raisonnables.
- **Reproductibilité** : `random_state=42` partout, split 80/20 stratifié pour la classification.
- **Nettoyage** : suppression des doublons, traitement des valeurs manquantes, normalisation des
  variables numériques, encodage ordinal des variables catégorielles.
- **Classes déséquilibrées** (Premium ≈ 50 %, Moyen ≈ 20 %) : le F1 macro est privilégié face à
  l'accuracy pour comparer les classifieurs.
- Les estimations sont **indicatives** : le modèle est pédagogique et ne remplace pas une
  expertise immobilière.

---

## Auteur / contexte

Projet du module **Machine Learning** — formateur : SALHI Abderrahman.
Dataset : `immobilier_maroc.csv` — 500 biens, 5 villes, 25 quartiers.
