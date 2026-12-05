# 🧩 Néonaure — jeu de logique en Python (PyQt6)

Application de bureau pour jouer à un **casse-tête de type Suguru / Tectonic** : remplir une grille découpée
en zones, avec un **solveur automatique par backtracking**, un chronomètre, la sauvegarde des parties
et deux thèmes (clair / sombre).

Projet réalisé en équipe de 3 dans le cadre d'une SAÉ du BUT Informatique (IUT du Littoral Côte d'Opale).

<p align="center">
  <img src="docs/partie.png" alt="Une partie en cours" width="720">
</p>

| Menu | Choix de la grille |
|---|---|
| ![Menu](docs/menu.png) | ![Choix de la grille](docs/choix-grille.png) |

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PyQt6](https://img.shields.io/badge/PyQt6-41CD52?logo=qt&logoColor=white)
![MVC](https://img.shields.io/badge/architecture-MVC-blue)

## Règles du jeu

La grille est découpée en **zones** (les traits épais). Il faut remplir chaque case de sorte que :

1. une zone de N cases contienne tous les chiffres de **1 à N**, une seule fois chacun ;
2. deux cases **voisines** (y compris en diagonale) n'aient jamais le même chiffre.

## Fonctionnalités

- Une dizaine de grilles de difficulté variable, avec aperçu avant de choisir
- **Vérifier** la grille (les conflits sont surlignés)
- **Résoudre** automatiquement la grille (solveur par backtracking exécuté dans un thread pour ne pas figer l'interface)
- Chronomètre, nouvelle partie, **sauvegarde et chargement** au format JSON
- Thème clair / sombre, polices personnalisées

## Lancer le projet

```bash
pip install PyQt6
python main.py
```

## Architecture (MVC)

```
main.py                 point d'entrée : menu de démarrage puis fenêtre de jeu
classes/
├── Case.py, Motif.py,  modèle : une case, une zone (motif) et la grille complète
│   Grille.py           chargée depuis un fichier JSON
├── solver.py           solveur par backtracking (zones triées par taille)
├── Controller.py       relie les actions de l'interface au modèle
├── vue.py, MenuGauche.py  interface PyQt6 (grille, sélection, menu latéral)
└── theme_*.qss         thèmes clair et sombre
vue/menu.py             écran d'accueil
Grille/*.json           grilles de jeu
```

La documentation détaillée des classes du modèle (Case, Motif, Grille) est dans [`docs/modeles.md`](docs/modeles.md).

> Remarque : le bouton « Vérifier » valide uniquement une grille remplie à la main par le joueur.
> Après « Résoudre », la vérification indique que la grille n'est pas valide : c'est voulu.

## Équipe

- Isaac PILLE-YARD ([@Isaacpille](https://github.com/Isaacpille))
- Youenn DEZITTER ([@Eryoumayt](https://github.com/Eryoumayt))
- Arthur LECLERC ([@Nitchitos](https://github.com/Nitchitos))

Dépôt d'origine du groupe : https://github.com/Eryoumayt/SAE-IHm
