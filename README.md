# Fréquence des sessions et vitesse de course : les plus rapides sont-ils les plus assidus ?

## Auteurs
- STITOU, Ranya — `ranyast`
- LALLEMENT, Antoine — `AntoineLal`
- Groupe : `<Gr-03>`

## Prérequis
- Service Onyxia **vscode-pyspark** (Spark 3.5, Python 3.x) avec accès S3 : variables `LAB_BUCKET_NAME`, `AWS_S3_ENDPOINT`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN` (injectées par Onyxia), AWS CLI.
- Vérification : `pandas`, `pyarrow` (`pip install pandas pyarrow`).
- Test local sans Onyxia : Java 8/11/17 et `pip install pyspark==3.5.3 pandas pyarrow`.

## Dataset
| | |
|---|---|
| Nom | `running_data_france_final.csv` — sessions de course d'athlètes français en 2020 |
| URL | https://www.kaggle.com/datasets/mexwell/long-distance-running-dataset (fichier `run_ww_2020_d.csv`) |
| Licence | CC BY 4.0 (Attribution 4.0 International) — https://creativecommons.org/licenses/by/4.0/ |
| Date de téléchargement | `11/11/2026` |
| Taille | 4,48 Mo (65 880 lignes, 9 colonnes, 180 athlètes × 366 jours) |

Le fichier d'origine (`run_ww_2020_d.csv`, monde entier) a été **réduit** avec pandas pour respecter la contrainte de 1 à 5 Mo du sujet, en deux étapes :
1. **Filtre pays** : on ne garde que les lignes où `country` vaut `France` (comparaison sans casse ni espaces) → fichier intermédiaire de 21 Mo.
2. **Échantillon d'athlètes** : tirage aléatoire d'1/5 des athlètes français uniques (`sample(..., random_state=42)`, graine fixe donc reproductible), puis conservation de **toutes** leurs lignes → 180 athlètes, 4,48 Mo.

On échantillonne des athlètes entiers (et non des lignes) pour garder l'année complète de chaque athlète, ce qui est indispensable pour mesurer sa fréquence de sessions.

## Problématique
Les coureurs les plus rapides sont-ils nécessairement les plus assidus ? Nous mesurons, par athlète, le nombre de sessions sur l'année et la vitesse moyenne (km totaux / heures totales), puis la corrélation (Pearson, Spearman) et la vitesse par quartile de fréquence.

## Chemins S3 (`$LAB_BUCKET_NAME`)
| Couche | Chemin |
|---|---|
| Brut (bronze) | `s3://<bucket>/bronze/running/running_data_france_final.csv` |
| Nettoyé (silver) | `s3://<bucket>/silver/running/sessions.parquet` |
| Final (gold) | `s3://<bucket>/gold/running/{athletes,frequency_quartiles,correlations}.parquet` |

## Reproduction
```bash
git clone https://github.com/ranyast/Projet_Big_Data_ING5.git && cd Projet_Big_Data_ING5
pip install pandas pyarrow

# 1. Dépôt du brut sur S3 (bronze)
sh src/00_upload_raw.sh

# 2. Bronze -> Silver (nettoyage, affiche les compteurs de qualité)
PYTHONPATH=src python src/01_bronze_to_silver.py

# 3. Silver -> Gold (agrégats par athlète, quartiles, corrélations)
PYTHONPATH=src python src/02_silver_to_gold.py

# 4. Vérification indépendante (pandas, depuis le CSV brut, sans Spark)
python src/03_verify_pandas.py data/running_data_france_final.csv
```
- **Alternative k8s** pour l'étape 1 : `kubectl apply -f k8s/job-upload-raw.yaml`.
- **Figures et mesures du rapport** : `python src/04_figures.py local_out/gold/running/athletes.parquet local_out/figures`, `LOCAL_RUN=1 python src/05_benchmark.py data/running_data_france_final.csv <dossier_temp>` (pandas vs Spark, ×1 et ×100), puis `python src/build_report.py` (génère `rapport.pdf` à la racine, nécessite `matplotlib reportlab`).
- **Relance** : chaque étape écrase sa sortie (`overwrite`), donc idempotente ; relancer à partir de l'étape en échec.
- **Test local** (sans S3) : `export LOCAL_RUN=1` avant les étapes 2 et 3 ; sorties dans `local_out/`.
- **Résultat attendu** : 176 athlètes actifs, Pearson ≈ 0,20, Spearman ≈ 0,19, vitesse moyenne par quartile de fréquence 10,79 / 10,44 / 10,78 / 11,30 km/h. L'étape 4 doit donner les mêmes valeurs.
- Preuves d'exécution : `evidence/` (captures numérotées avec identifiant Onyxia et date).
