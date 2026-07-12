# Génération de musique classique avec l'IA

Ce projet explore la génération de musique classique à partir d'un corpus de fichiers MIDI. Il propose une chaîne complète : collecte et traitement des données MIDI, construction de jeux de données séquentiels, entraînement de modèles de deep learning, et génération de nouveaux morceaux.

## Contenu du dépôt

- `notebook.ipynb` : carnet principal en Python décrivant et exécutant les étapes du projet.
- `requirements.txt` : dépendances Python nécessaires.
- `Classical Music/` : corpus de fichiers MIDI organisé par compositeur.
- `models/` : modèles TensorFlow enregistrés (`gru_model.keras`, `lstm_model.keras`, `transformer_model.keras`).

## Objectif

Apprendre à générer des séquences musicales en utilisant des architectures différentes :

- Transformer simple et Transformer profond
- Réseau récurrent LSTM
- Réseau récurrent GRU

Le projet montre aussi l'impact du terme de température sur la génération et propose une architecture alternative basée sur un VAE.

## Principales étapes

1. Analyse des fichiers MIDI et compréhension de leur structure.
2. Collecte et centralisation des MIDI dans un dossier unique.
3. Extraction des notes et des durées à partir des tracks MIDI.
4. Construction de séquences de longueur fixe par fenêtre glissante.
5. Tokenisation des notes et durées pour l'entraînement.
6. Entraînement d'un Transformer, d'un LSTM et d'un GRU.
7. Génération de fichiers MIDI avec différents paramètres de température.
8. Sauvegarde des modèles entraînés dans le dossier `models/`.

## Dossier de données

Le projet utilise un jeu de données local stocké dans `Classical Music/` contenant des sous-dossiers par compositeur, parmi lesquels :

- Albéniz
- Bach
- Beethoven
- Borodin
- Brahms
- Burgmüller
- Chopin
- Debussy
- Granados
- Grieg
- Haydn
- Liszt
- Mendelssohn
- Mozart
- Mussorgsky
- Schubert
- Schumann
- Tchaïkovski

Chaque sous-dossier contient plusieurs fichiers `.mid` représentant des partitions classiques.

## Installation

1. Créer un environnement Python 3.8+.
2. Installer les dépendances :

```bash
pip install -r requirements.txt
```

> Sur Apple Silicon, utilisez éventuellement `tensorflow-macos` et `tensorflow-metal` à la place de `tensorflow`.

## Utilisation

Ouvrir et exécuter `notebook.ipynb` pour :

- charger et analyser les fichiers MIDI,
- prétraiter les données,
- entraîner les modèles,
- générer des nouveaux fichiers MIDI.

Les résultats générés sont sauvegardés dans des sous-dossiers de `songs/` lorsque le notebook est exécuté.

## Remarques

- Les sorties de génération sont encore perfectibles et peuvent apparaître chaotiques.
- Le notebook propose aussi une réflexion sur une architecture alternative basée sur un VAE pour améliorer la cohérence musicale.
