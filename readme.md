# Big Data — Analyse exploratoire appliquée à l'assurance

**[▶ Ouvrir le dashboard Streamlit en ligne](https://projet-n1-big-data-analyse-exploratoire-assurance-st.streamlit.app/)**  ·  **[📑 Présentation du projet (PowerPoint)](docs/Presentation_Assistance_Duree_Traitement.pptx)**

## Présentation

Ce projet analyse des données opérationnelles de gestion de dossiers d'assistance en assurance (automobile). **L'objectif est de comprendre les facteurs qui influencent la durée de traitement d'un dossier et d'en tirer des enseignements utiles à la décision.**

La démarche va des données brutes jusqu'à un **dashboard interactif** : nettoyage et jointure de trois sources, modélisation économétrique (régression MCO), analyse en composantes principales, comparaison de modèles de Machine Learning, puis un simulateur destiné aux managers pour estimer la durée de traitement d'un dossier à partir de ses caractéristiques.

## Aperçu du dashboard

| Statistiques descriptives | Régression OLS | ACP |
|---|---|---|
| ![Statistiques descriptives](images/dashboard_stats_descriptives.png) | ![Régression OLS](images/dashboard_ols.png) | ![ACP](images/dashboard_pca.png) |

*Captures réalisées avec le fichier `data/base_econometrie_clean.csv` chargé dans le dashboard.*

## Contenu des analyses

La démarche s'articule autour de quatre modules :

1. **Traitement des données** (`notebooks/traitement_de_donnees.ipynb`)
   Nettoyage et harmonisation de trois jeux de données (dossiers, ressources, temps de traitement), suppression des doublons, gestion des valeurs manquantes, puis jointure en une base unique pour l'analyse économétrique.

2. **Modélisation économétrique** (`notebooks/Econometrie.ipynb`)
   Régression MCO sur `log(1 + durée)`, vérification de la multicolinéarité (VIF), variables d'interaction et diagnostic des résidus. Met en évidence un paradoxe sur l'expérience des agents au sein de la population CAS.

3. **Machine Learning** (`notebooks/Machine_Learning_final.ipynb`)
   Classification « dossier court / dossier long » (seuil : la médiane). Entraînement et comparaison de Random Forest, Gradient Boosting et KNN, avec courbes d'apprentissage et comparaison train/test pour contrôler le surapprentissage.

4. **Dashboard Streamlit** (`notebooks/dashboard.py`)
   Application interactive en 7 pages : accueil, statistiques descriptives, économétrie & OLS, **ACP** (réalisée dans le dashboard), Machine Learning, comparaison des modèles et prédiction en direct.

## Résultats clés

### Économétrie (modèle final)

Régression MCO sur `log(1 + durée)`, 364 459 observations, R² = 0,051. Le VIF, calculé sur le modèle de base (sans l'interaction), reste inférieur à 5 pour toutes les variables.

| Variable | Effet sur la durée de traitement |
|---|---|
| Population CAS (vs CAC) | environ **+98 %** (à expérience nulle) |
| Cause : bris de glace (vs accident) | environ **−25 %** |
| Cause : panne mécanique (vs accident) | environ **−15 %** |
| Cause : incendie (vs accident) | pas de différence significative |
| Expérience | effet négatif hors CAS, **inversé au sein de la population CAS** (interaction positive et significative) |

Le R² est faible : les variables retenues n'expliquent qu'environ 5 % de la variabilité des durées. Une lecture possible de l'effet de l'expérience dans la population CAS est que les dossiers les plus complexes sont confiés aux agents les plus expérimentés.

### Machine Learning

Classification binaire autour de la médiane de la durée (les deux classes sont équilibrées : un tirage au hasard donne 50 % d'accuracy). Jeu de test : 20 % des observations, tirées au hasard ligne par ligne.

| Modèle | Accuracy | F1 macro | AUC |
|---|---|---|---|
| Random Forest (100 arbres, profondeur 12) | 0,611 | 0,596 | 0,655 |
| Gradient Boosting (base) | 0,612 | 0,599 | — |
| Gradient Boosting (optimisé, `RandomizedSearchCV`) | 0,608 | 0,593 | 0,650 |
| KNN (k = 15) | 0,600 | 0,600 | 0,642 |

Les variables les plus importantes sont la population (CAS / CAC), suivie de l'expérience de l'agent. Le KNN conserve un écart structurel entre train et validation (surapprentissage), alors que les modèles à base d'arbres se stabilisent.

## Dashboard Streamlit

Le dashboard propose sept pages (barre latérale à gauche) :

| Page | Contenu |
|---|---|
| 🏠 Accueil | Indicateurs clés et structure du projet |
| 📊 Statistiques descriptives | Distribution de la durée, durée par variable catégorielle, effet de l'expérience |
| 📈 Économétrie & OLS | R², coefficients, VIF, diagnostic des résidus |
| 🧬 PCA | Plan factoriel, cercle des corrélations |
| 🤖 Machine Learning | Entraînement du modèle choisi, matrice de confusion, importance des variables |
| 🏆 Comparaison des modèles | Tableau et graphiques comparatifs |
| 🔮 Prédiction en direct | Estimation pour un dossier dont on choisit les caractéristiques |

**Charger les données :** dans la barre latérale, cliquer sur « 📂 Charger votre CSV » et sélectionner `data/base_econometrie_clean.csv` (où qu'il se trouve sur votre machine). Le dashboard se met à jour automatiquement.

> ⚠️ Sans fichier chargé, le dashboard fonctionne avec des **données simulées**, à titre de démonstration uniquement.

## Données

| Fichier | Contenu | Lignes |
|---|---|---|
| `data/dossier.csv` | Caractéristiques des dossiers (client, cause, énergie, outil…) | 101 234 |
| `data/ressources.csv` | Agents : présence, site, contrat, expérience | 389 353 |
| `data/temps.csv` | Étapes de traitement et durées | 431 598 |
| `data/base_econometrie.csv` | Base unique issue de la jointure des trois sources | 366 290 |
| `data/base_econometrie_clean.csv` | Même base sans les valeurs extrêmes (au-delà du 99,5ᵉ percentile), avec `log_duree` et `Tranche_Experience` | 364 459 |

Une ligne de `base_econometrie*.csv` correspond à **une étape de traitement** d'un dossier (un agent, à un instant donné), et non à un dossier : un même dossier apparaît donc sur plusieurs lignes.

`dossier.csv` est encodé en latin-1 et mal formé : le notebook de traitement utilise un parseur dédié pour le lire.

## Lancer le projet en local

```bash
git clone https://github.com/AboubacarK0/Big-Data-Analyse-Exploratoire-Assurance.git
cd Big-Data-Analyse-Exploratoire-Assurance
pip install -r requirements.txt
```

Lancer le dashboard :

```bash
streamlit run notebooks/dashboard.py
```

Les notebooks se lisent dans l'ordre (`traitement_de_donnees`, `Econometrie`, `Machine_Learning_final`) et utilisent des chemins relatifs (`../data/`) : les exécuter depuis le dossier `notebooks/`.

## Stack technique

- **Langage :** Python 3.13.7
- **Environnement :** Notebooks Jupyter (VS Code)
- **Librairies :** pandas, NumPy, Matplotlib, Seaborn, statsmodels, scikit-learn, Streamlit

## Structure du dépôt

```text
.
├── data/                  # Données sources et bases préparées
├── docs/                  # Présentation PowerPoint du projet
├── images/                # Captures d'écran du dashboard
├── notebooks/
│   ├── traitement_de_donnees.ipynb
│   ├── Econometrie.ipynb
│   ├── Machine_Learning_final.ipynb
│   └── dashboard.py       # Application Streamlit
├── requirements.txt
└── readme.md
```
