# Classification Ascendante Hiérarchique des Comtés du Kenya

## Objectif du projet

Ce projet a été réalisé dans le cadre de mon Master 2 Data Science à Aix-Marseille Université. L’objectif est d’appliquer une **Classification Ascendante Hiérarchique (CAH)** afin d’identifier des groupes homogènes de comtés kenyans à partir de variables socio-économiques.

## Méthodologie

L’analyse suit les étapes classiques d’un pipeline de clustering :

1. Chargement des données (`kenya.rds`)
2. Prétraitement et normalisation des variables
3. Calcul des distances euclidiennes
4. Construction de la hiérarchie par la méthode de **Ward**
5. Visualisation du dendrogramme
6. Évaluation du nombre optimal de clusters à l’aide de :

   * RSQ
   * SPRSQ
   * PSF

## Technologies utilisées

* Python
* pandas
* NumPy
* SciPy
* scikit-learn
* matplotlib
* pyreadr

## Résultats

### Dendrogramme

Le dendrogramme met en évidence plusieurs groupes de comtés présentant des profils similaires.

![Dendrogramme](results/dendrogramme.png)

### Évaluation du nombre de clusters

Les indicateurs RSQ, SPRSQ et PSF suggèrent une partition pertinente des données.

## Compétences démontrées

* Analyse exploratoire de données
* Prétraitement et normalisation
* Clustering hiérarchique
* Analyse d’inertie
* Visualisation scientifique
* Structuration d’un projet Data Science pour GitHub

## Exécution du projet

### Installation

```bash
pip install -r requirements.txt
```

### Lancer l’analyse

```bash
python src/cah_analysis.py
```

Les figures et les résultats sont automatiquement enregistrés dans le dossier `results/`.

## Auteur

**Bourama Nimaga**
Master 2 Data Science — Aix-Marseille Université
Recherche d’une alternance en Data Science / IA / Machine Learning à partir de septembre 2026.
