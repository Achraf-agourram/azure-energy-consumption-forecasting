# Rapport de Projet : Conception et Déploiement d'un Pipeline End-to-End de Prévision de la Consommation sur Microsoft Azure

## 1. Contexte et Objectifs du Projet

Dans le cadre d'une initiative data au sein d'une entreprise Fintech, ce projet vise à concevoir et déployer une architecture cloud complète et automatisée sur **Microsoft Azure** pour la prévision de séries temporelles (consommation énergétique horaire).

L'objectif principal est d'industrialiser le cycle de vie de la donnée — de l'ingestion brute jusqu'à la mise à disposition d'un pipeline d'inférence en temps réel — tout en garantissant la scalabilité des ressources, la maîtrise des coûts et le strict respect des exigences de sécurité et de gouvernance (**RGPD**).

---

## 2. Architecture du Système et Gouvernance

### 2.1 Architecture Globale

La solution s'articule autour de quatre briques technologiques majeures de l'écosystème Azure, toutes déployées dans la région **North Europe** afin d'assurer la souveraineté et la conformité RGPD des données :

1. **Azure Data Lake Storage Gen2 (`datacorecengine`)** : Stockage hiérarchique haute performance structuré en zones (`incoming` pour le transit, `consumption-data/raw/YYYY/MM/DD/` pour l'archivage brut immuable).
2. **Azure Data Factory (ADF)** : Orchestration et ingestion automatisée des flux de données avec validation des métadonnées et du schéma.
3. **Azure Machine Learning (Workspace `ml-worksapce`)** : Environnement centralisé pour la gestion des Datastores, des Data Assets, et la conception visuelle des pipelines via **Azure ML Designer**.
4. **Azure Compute** : Cluster de calcul élastique dimensionné pour optimiser le ratio coût/performance lors des phases d'entraînement et de prétraitement.

### 2.2 Spécifications Techniques des Ressources

Conformément au cahier des charges, l'infrastructure de calcul et de stockage respecte les paramètres suivants :

| Composant | Paramètre | Configuration Appliquée |
| :--- | :--- | :--- |
| **Général** | Région de déploiement | `North Europe` |
| **Stockage** | Compte ADLS Gen2 | `datacorecengine` (Hierarchical Namespace activé) |
| **Compute Cluster** | Type de calcul | `CPU` |
| **Compute Cluster** | Taille de VM | `StandardDS11v2` (2 vCPU, 14 Go RAM) |
| **Compute Cluster** | Mise à l'échelle (Autoscale) | Activé — Min : `0` nœud / Max : `1` nœud |

---

## 3. Processus de Mise en Œuvre Détaillé

### Étape 1 & 2 : Ingestion des Données et Organisation du Data Lake

La première phase consiste à mettre en place le stockage dans Azure Data Lake Storage Gen2 (`datacorecengine`). Deux conteneurs principaux ont été provisionnés : `incoming` (zone de dépôt source) et `consumption-data` (zone cible structurée), avec un niveau d'accès privé (`Private`) pour garantir la confidentialité des données.

![Conteneurs ADLS Gen2](./images/0.png)

Dans **Azure Data Factory**, un service lié (`AzureDataLakeStorage1`) de type *Azure Data Lake Storage Gen2* a été configuré pour établir la passerelle sécurisée entre l'orchestrateur et le lac de données.

![Service lié Azure Data Lake Storage Gen2](./images/1.png)

Deux datasets au format `DelimitedText` (CSV) ont ensuite été paramétrés :
* **`sourceDataset`** : Pointe vers le conteneur `incoming` pour lire le fichier brut `pjme-hourly.csv` (encodage UTF-8, délimiteur virgule `,`, sans compression).
* **`sinkDataset`** : Définit la structure de sortie avec l'option *First row as header* activée afin de préserver l'intégrité des noms de colonnes lors de l'écriture.

![Configuration du sourceDataset](./images/2.png)
![Configuration du sinkDataset](./images/3.png)

Le pipeline d'ingestion **`PL_Ingest_Consum...`** a été assemblé avec deux activités séquentielles :
1. **`Copy data1`** : Transfère le fichier vers le Data Lake dans une arborescence horodatée dynamiquement.
2. **`Get Metadata1`** : Vérifie l'existence, la taille et la structure du fichier généré en sortie afin de valider le succès de l'ingestion.

![Exécution réussie du pipeline ADF](./images/4.png)

À l'issue de l'exécution réussie du pipeline, le fichier `pjme-hourly.csv` (4,57 MiB) est correctement stocké dans le conteneur `consumption-data` selon la convention de nommage `/raw/2026/11/25/`.

![Organisation du Data Lake /raw/YYYY/MM/DD/](./images/5.png)

---

### Étape 3 & 4 : Configuration d'Azure Machine Learning

Au sein du portail **Azure Machine Learning Studio**, un Datastore nommé **`consumptiondata`** a été créé. Il établit la connexion sécurisée entre le workspace ML et le compte de stockage ADLS Gen2 (`stdatacorecengine`).

![Configuration du Datastore dans Azure ML](./images/6.png)

À partir de ce Datastore, un actif de données versionné (**Data asset**) nommé **`dataasset` (Version 1)** a été enregistré en pointant directement vers les données CSV du répertoire `/raw/`.

![Création du Data Asset dans Azure ML](./images/7.png)

---

### Étape 5 à 8 : Nettoyage des Données et Feature Engineering dans Azure ML Designer

L'ensemble du flux de traitement analytique (`PL_Consumption_Data_Cleaning`) a été modélisé dans **Azure ML Designer** sur le cluster `StandardDS11v2` :

1. **Chargement et Profilage (`Summarize Data`)** : Importation de l'actif de données (`dataasset2`) et calcul parallèle des statistiques descriptives (moyenne, min, max, valeurs manquantes, valeurs uniques).
2. **Nettoyage des Données** :
   * **`Clean Missing Data`** : Application d'une stratégie d'interpolation adaptée aux séries temporelles pour combler d'éventuelles lacunes sans briser la continuité chronologique, tout en exportant la transformation de nettoyage (*Cleaning transformation*).
   * **`Remove Duplicate Rows`** : Suppression des enregistrements redondants en se basant sur la clé temporelle `Datetime`.
   * **`Edit Metadata` (x2)** : Conversion explicite du type de la colonne `Datetime` au format `DateTime` standard et ajustement des métadonnées des colonnes.

![Pipeline de nettoyage dans Azure ML Designer](./images/10.png)

3. **Feature Engineering (`Execute Python Script`)** : Extraction des composantes cycliques et calendaires à partir de l'index temporel (`Hour`, `Daysofweek`, `Month`, `Quarter`, `Year`, `Dayofyear`) afin de permettre au modèle de capturer la saisonnalité journalière, hebdomadaire et annuelle.
4. **Préparation et Partitionnement** :
   * **`Select Columns in Dataset`** : Filtrage des variables pertinentes (variables temporelles extraites et variable cible `PJME_MW`).
   * **`Split Data`** : Découpage séquentiel (non aléatoire) à **80 % pour l'entraînement** et **20 % pour le test** afin de respecter la causalité temporelle et éviter toute fuite de données (*data leakage*).

---

### Étape 9 à 12 : Entraînement, Évaluation et Pipeline d'Inférence Temps Réel

1. **Algorithme et Entraînement (`Train Model`)** : Utilisation de l'algorithme **`Boosted Decision Tree Regression`** (régression par arbres de décision boostés), particulièrement performant pour modéliser les relations non linéaires des séries temporelles multivariées, entraîné sur la cible `PJME_MW`.
2. **Scoring et Évaluation** : Application du modèle entraîné sur les 20 % de données de test via **`Score Model`**, suivie du calcul des métriques de performance via **`Evaluate Model`**.

![Pipeline d'entraînement et d'évaluation dans Azure ML Designer](./images/11.png)

3. **Enregistrement et Inférence Temps Réel** :
   * Enregistrement du modèle entraîné depuis le module `Train Model` sous le nom **`forecastingmodelv1` (Version 1)**.
   * Conversion vers un **Real-time inference pipeline**, qui intègre automatiquement le module **`Apply Transformation`** (réappliquant les règles apprises lors du nettoyage), les étapes de prétraitement et de *Feature Engineering*, le modèle enregistré **`forecastingmodelv1`**, ainsi que les points d'entrée/sortie **Web Service Output**.

![Pipeline d'inférence en temps réel dans Azure ML Designer](./images/13.png)

---

## 4. Résultats Obtenus et Gestion des Incidents

### 4.1 Résolution d'Incident de Sécurité (IAM / RBAC)

Lors de la première exécution du pipeline dans Azure ML Designer, le module **`Summarize Data`** a levé une exception critique (`ScriptExecution.StreamAccess.Unexpected` / `PermissionDenied`).

![Erreur d'autorisation RBAC sur le stockage ADLS Gen2](./images/8.png)

* **Analyse de la cause racine** : L'identité managée (*Managed Identity*) utilisée par le compute cluster Azure ML ne disposait pas des droits de lecture suffisants sur le conteneur ADLS Gen2 sous-jacent pour diffuser le flux de données en mémoire.
* **Action corrective** : Attribution du rôle RBAC **Storage Blob Data Reader** (et **Storage Blob Data Contributor** pour l'écriture des artefacts intermédiaires) sur le compte de stockage `datacorecengine`, résolvant immédiatement l'erreur d'accès.

### 4.2 Analyse Exploratoire et Qualité des Données

Une fois les droits RBAC corrigés, le module **`Summarize Data`** a permis d'établir le profil complet du jeu de données brut :

![Résultats statistiques de Summarize Data](./images/9.png)

| Métrique / Attribut | Variable `Datetime` | Variable Cible `PJME_MW` | Analyse & Impact ML |
| :--- | :--- | :--- | :--- |
| **Nombre total de lignes (`Count`)** | `145 366` | `145 366` | Volume historique conséquent (~16,5 ans de données horaires). |
| **Valeurs uniques (`Unique Value Count`)** | `145 362` | `28 441` | **4 doublons temporels détectés** (`145 366 - 145 362`), justifiant pleinement l'usage du module *Remove Duplicate Rows*. |
| **Valeurs manquantes (`Missing Value Count`)** | `0` | `0` | Aucune valeur nulle brute, garantissant une excellente intégrité initiale. |
| **Plage / Min** | `2002-01-01 01:00:00` | `14 544.0` MW | Début de l'historique et creux minimal de consommation observé. |
| **Plage / Max** | `2018-08-03 00:00:00` | `62 009.0` MW | Fin de l'historique et pic maximal de charge enregistré. |
| **Moyenne (`Mean`)** | `2010-04-18 03:25:25` | `32 080.22` MW | Consommation horaire moyenne de référence pour l'évaluation des erreurs. |

### 4.3 Évaluation des Performances du Modèle

L'exécution du module **`Evaluate Model`** sur le jeu de test (20 % les plus récents de l'historique) fournit les métriques de performance suivantes pour le modèle **`forecastingmodelv1`** (*Boosted Decision Tree Regression*) :

![Métriques d'évaluation du modèle](./images/12.png)

| Métrique d'Évaluation | Valeur Obtenue | Interprétation Technique |
| :--- | :--- | :--- |
| **Mean Absolute Error (MAE)** | `3 087.60` MW | Écart absolu moyen entre la consommation prédite et la consommation réelle (soit ~9,6 % de la consommation moyenne de 32 080 MW). |
| **Root Mean Squared Error (RMSE)** | `4 130.96` MW | Racine de l'erreur quadratique moyenne, pénalisant davantage les écarts importants lors des pics de charge. |
| **Relative Squared Error (RSE)** | `0.4054` | Le modèle réduit la variance de l'erreur d'environ **59,5 %** ($R^2 \approx 0.5946$) en s'appuyant uniquement sur les variables calendaires extraites. |
| **Relative Absolute Error (RAE)** | `0.6127` | Erreur relative absolue par rapport à un modèle naïf prédisant la moyenne historique. |

---

## 5. Conclusion et Perspectives

Ce projet a permis de bâtir un pipeline Data & ML complet, sécurisé et reproductible sur Microsoft Azure. L'association d'**Azure Data Factory** et d'**ADLS Gen2** garantit une traçabilité rigoureuse des données brutes par partitionnement temporel, tandis qu'**Azure Machine Learning** assure l'industrialisation du nettoyage, du *feature engineering*, de l'entraînement sur ressources élastiques (`StandardDS11v2` avec autoscale à 0 nœud au repos) et de la préparation au déploiement en inférence temps réel.

**Axes d'amélioration futurs :**
* **Enrichissement des features** : L'utilisation exclusive des variables calendaires permet déjà de capter près de 60 % de la variance. L'ajout de variables exogènes (températures horaires, humidité) et de variables retardées (*lag features* à $t-24h$, $t-168h$) réduira significativement le MAE et le RMSE.
* **Automatisation MLOps** : Automatiser le déclenchement du pipeline ADF via un *Schedule Trigger* quotidien couplé à un réentraînement périodique et au déploiement sur un *Managed Online Endpoint* dans Azure ML.