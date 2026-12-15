# OULAD Big Data Analytics avec Apache Spark

## Présentation du projet

Ce projet consiste à exploiter le dataset **OULAD (Open University Learning Analytics Dataset)** en utilisant **Apache Spark** afin de traiter et analyser un grand volume de données éducatives.

L'objectif est de découvrir les possibilités du Big Data pour le traitement des données étudiantes, l'analyse des activités d'apprentissage et l'exploitation des données d'évaluation.

## Objectifs

- Découvrir et exploiter le dataset OULAD.
- Manipuler des données volumineuses avec Apache Spark.
- Nettoyer et préparer les données avant leur analyse.
- Réaliser des opérations de transformation et d'agrégation.
- Analyser les activités des étudiants sur la plateforme d'apprentissage.
- Étudier le traitement des données en micro-batch et visualiser la latence.

## Dataset

Le projet utilise le dataset **Open University Learning Analytics Dataset (OULAD)**.

Il contient plusieurs fichiers décrivant les informations relatives aux étudiants, aux cours, aux évaluations et aux interactions avec la plateforme pédagogique.

Principaux fichiers utilisés :

- `assessments`
- `courses`
- `studentAssessment`
- `studentInfo`
- `studentRegistration`
- `studentVle`
- `vle`

## Technologies utilisées

- **Python** : langage de programmation.
- **Apache Spark 4.0.5** : traitement distribué des données.
- **PySpark** : manipulation des données avec Spark.
- **Google Colab** : environnement de développement.
- **Matplotlib** : visualisation des résultats.

## Étapes du projet

1. Installation et configuration d'Apache Spark dans Google Colab.
2. Chargement et exploration des fichiers OULAD.
3. Analyse descriptive des différentes tables.
4. Nettoyage et préparation des données.
5. Traitement et transformation avec PySpark.
6. Agrégation et analyse des données étudiantes.
7. Expérimentation du traitement en micro-batch.
8. Visualisation des résultats et de la latence de traitement.

## Résultats

Après le nettoyage des données `studentVle` :

- Nombre de lignes conservées : **9 868 110**
- Nombre total de clics : **38 343 063**
- Nombre de clics supprimés : **1 262 036**

Les analyses ont également permis d'explorer les types d'évaluations, les interactions des étudiants et les caractéristiques des cours.

## Structure du projet

```text
oulad-big-data-spark/
│
├── README.md
├── notebooks/
│   └── OULAD_Spark_Analysis.ipynb


## Installation

Installer PySpark :

```bash
pip install pyspark
```

## Source du dataset

Le dataset OULAD est disponible sur Kaggle :

https://www.kaggle.com/datasets/anlgrbz/open-university-learning-analytics-dataset

## Auteur

Projet académique réalisé dans le cadre de la formation en Data Science.

**Domaine :** Big Data & Data Analytics  
**Technologie principale :** Apache Spark / PySpark
