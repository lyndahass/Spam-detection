# Classification de messages indésirables (Spam Detection)

## Présentation du projet

Ce projet consiste à développer un modèle de Machine Learning capable de classifier automatiquement des messages en deux catégories :

- **Spam** : messages indésirables.
- **Ham** : messages légitimes.

L'objectif est d'appliquer des techniques de traitement automatique du langage naturel (NLP) et de Machine Learning afin de détecter automatiquement les messages indésirables à partir de leur contenu textuel.

## Objectifs

- Explorer et analyser un jeu de données textuelles.
- Nettoyer et prétraiter les messages.
- Transformer les textes en données numériques à l'aide de TF-IDF.
- Entraîner et comparer différent modèles de classification.
- Évaluer les performances des modèles et tester leur capacité à classifier de nouveaux messages.

## Jeu de données

Le projet utilise un jeu de données téléchargé depuis Kaggle, contenant des messages classés en deux catégories : Spam et Ham.

Il comporte deux colonnes principales :

- **Category** : indique la catégorie du message (Spam ou Ham).
- **Message** : contient le contenu du message(texte).

Après le nettoyage des données, le jeu de données contient **5 157 messages**.

## Technologies et bibliothèques utilisées

- **Python** : langage de programmation.
- **Pandas et NumPy** : pour la manipulation et analyse des données.
- **Matplotlib et Seaborn** :pour la visualisation des données.
- **NLTK** : prétraitement du texte.
- **Scikit-learn** : vectorisation TF-IDF, entraînement et évaluation des modèles.
- **Jupyter Notebook** : environnement de développement.

## Étapes du projet

### 1. Exploration et analyse des données (EDA)

- Chargement et exploration du jeu de données.
- Vérification des valeurs manquantes et des doublons.
- Analyse de la répartition des catégories Spam et Ham.
- Étude de la longueur et du nombre de mots des messages.

### 2. Prétraitement des données textuelles (NLP)

- Conversion des textes en minuscules.
- Suppression de la ponctuation.
- Suppression des mots vides (Stop Words).
- Nettoyage et normalisation des messages.

### 3. Préparation des données

- Encodage des catégories : Ham = 0 et Spam = 1.
- Séparation des données en deux ensembles : entraînement (80 %) et test (20 %).
- Vectorisation des textes avec TF-IDF (`max_features=5000`, `ngram_range=(1,2)`).

### 4. Entraînement des modèles

Trois algorithmes de classification ont été entraînés et comparés qui sont :

- Multinomial Naive Bayes
- Logistic Regression
- LinearSVC

### 5. Évaluation des modèles

Les modèles ont été évalués à l'aide de plusieurs métriques :

- Accuracy
- Precision
- Recall
- F1-score
- Matrice de confusion

## Résultats et comparaison des modèles

Les trois modèles ont été évalués sur le même ensemble de test composé de 1 032 messages.

| Modèle | Accuracy |
|---|---:|
| Multinomial Naive Bayes | 97,00 % |
| Logistic Regression | 95,74 % |
| LinearSVC | 97,48 % |

**LinearSVC obtient la meilleure accuracy**, avec environ 97,48 %.

Il présente également le meilleur F1-score pour la classe Spam (0,89), ce qui montre un bon équilibre entre précision et détection des messages indésirables.

## Matrice de confusion

La matrice de confusion du modèle LinearSVC permet d'observer les prédictions correctes et les erreurs de classification.

Résultats obtenus :

```text
[[899, 5],
 [21, 107]]
```

- **899** messages Ham correctement classés.
- **5** messages Ham classés à tort comme Spam.
- **21** messages Spam classés à tort comme Ham.
- **107** messages Spam correctement détectés.

Le modèle identifie correctement la majorité des messages, mais certains spams ne sont pas détectés.

## Test sur de nouveaux messages

Le modèle LinearSVC a également été testé sur deux nouveaux messages qui ne figuraient pas dans le jeu de données d'origine.

| Message | Prédiction |
|---|---|
| Congratulations! You have won a free prize. Click here to claim now! | Spam |
| Hi, are we still meeting tomorrow? | Ham |

Le modèle a correctement classé ces deux exemples, en identifiant le premier comme Spam et le second comme Ham.

## Limites du modèle

Malgré ses bonnes performances, le modèle présente certaines limites :

- Le jeu de données utilisé reste limité et ne représente pas nécessairement tous les types de messages indésirables.
- TF-IDF prend en compte la fréquence des mots, mais ne comprend pas réellement le contexte ni le sens des phrases.
- Le modèle peut commettre des erreurs, notamment classer certains spams comme des messages légitimes.
- Les performances sur des données réelles et plus variées restent à vérifier.

## Perspectives d'amélioration

Plusieurs pistes pourraient permettre d'améliorer ce projet :

- Utiliser un jeu de données plus volumineux et diversifié.
- Explorer d'autres techniques de prétraitement du texte.
- Tester des représentations textuelles basées sur les embeddings.
- Expérimenter des modèles NLP plus avancés, notamment les Transformers.
- Évaluer le modèle sur des données réelles supplémentaires.

## Conclusion

Ce projet m'a permis de mettre en pratique les principales étapes d'un pipeline NLP et de Machine Learning, depuis l'exploration des données jusqu'à l'évaluation des modèles de classification.

Parmi les trois algorithmes testés, LinearSVC a obtenu les meilleures performances, avec une accuracy de **97,48 %** et un F1-score de **0,89 pour la classe Spam**.

Ce travail m'a également permis de mieux comprendre les avantages et les limites de la vectorisation TF-IDF et des algorithmes classiques de Machine Learning appliqués à la classification de textes.