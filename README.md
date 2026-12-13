<div align="center">
  <a href="https://openclassrooms.com">
    <img src="https://upload.wikimedia.org/wikipedia/fr/0/0d/Logo_OpenClassrooms.png?utm_source=fr.wikipedia.org&utm_campaign=imageinfo&utm_content=thumbnail_unscaled" alt="Logo" width="80" height="80">
  </a>
  <h3 align="center">OCR Projet 2 - ModeTrends</h3>
  <p align="center">
    Requêter des services IA
    <br />
    <a href="./"><strong>Explore »</strong></a>
  </p>
</div>

## Présentation
L'agence ModeTrends souhaite automatiser l'analyse des tendances vestimentaires grâces aux photos sur les réseaux sociaux.
Le projet consiste en la création d'un script python permettant de requêter l'IA d'Hugging Face "SegFormer" afin de répondre aux attentes de l'agence.

**Objectifs :**
- Obtention d'un Token API Hugging Face
- récupération du jeu de données d'images
- Développement du script d'analyse et de segmentation
- Visualisation et analyse des résultats

## Technologies & bibliothèques
**Technologies :**
* [![Python][Python]][Python-url]
* [![uv][uv]][uv-url]
  
**Bibliothèques principales :**
* **Traitement d'images & calcul :** NumPy, Pillow, Matplotlib
* **Requêtes & utilitaires :** Requests, tqdm, python-dotenv

## Installation

Installer les dépendances via uv :
```
uv sync --locked
```
Ouvrir le fichier `.ipynb` et sélectionner l'environnement virtuel `.venv` comme Kernel.

## Configuration du .env

Créer le fichier `.env` à la racine du projet.
Compléter le fichier à l'aide du `.env.exemple`.

<br />**Auteur :** Thomas TOUFFIC - [@TOSThomas](https://github.com/TOSThomas)

[uv]: https://img.shields.io/badge/uv-DE5FE9?style=for-the-badge&logo=uv&logoColor=white
[uv-url]: https://docs.astral.sh/uv/

[Python]: https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white
[Python-url]: https://www.python.org/
