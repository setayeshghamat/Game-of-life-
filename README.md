# 🧬 Jeu de la Vie – Automate Cellulaire de Conway

Le **Jeu de la Vie** est un automate cellulaire inventé par John Conway en 1970. Il simule l'évolution d'une population de cellules sur une grille en suivant des règles simples, inspirées de phénomènes biologiques comme la croissance bactérienne.


## 🔁 Règles du Jeu

L’état d’une cellule à l’étape `n` dépend uniquement de l’état de ses **8 voisins** à l’étape `n - 1` :

* **Naissance** : Une cellule morte avec **exactement 3 voisins vivants** devient vivante à l’étape suivante.
* **Survie** : Une cellule vivante avec **2 ou 3 voisins vivants** reste vivante.
* **Mort** :

  * Moins de 2 voisins : **mort par isolement**.
  * Plus de 3 voisins : **mort par surpopulation**.


## ⚙️ Lancement du Projet

### Mode Texte

#### Compilation :

```bash
make MODE=TEXTE
```

#### Exécution :

```bash
./bin/main grilles/grille(votre_grille).txt
```

#### Commandes clavier :

* `Entrée` : faire évoluer la grille d'une génération.
* `c` : activer/désactiver le **mode cyclique** (les bords de la grille sont connectés).
* `v` : activer/désactiver le **vieillissement** des cellules.
* `o` : activer/désactiver la **détection d'oscillation**.
* `n` : charger une **nouvelle grille**.
* `q` : quitter le jeu.


### Mode Graphique

#### Compilation :

```bash
make
```

#### Exécution :

```bash
./bin/main grilles/grille(votre_grille).txt
```

#### Interactions :

* **Clic gauche** : faire évoluer la grille.
* **Clic droit** : quitter le jeu.
* `c`, `o`, `n` : mêmes fonctions que dans le mode texte.


## 🔄 Changement de Mode

Avant de changer de mode (texte ↔ graphique), vous devez **nettoyer le projet** :

```bash
make clean
```

Ensuite, recompilez avec l’option appropriée (`make` ou `make MODE=TEXTE`).


## 🔗 Ressource Supplémentaire

Pour en savoir plus sur le Jeu de la Vie :
[Jeu de la Vie – Université du Mans](http://ressources.univ-lemans.fr/AccesLibre/UM/Pedago/physique/02/recre/conway.html)
