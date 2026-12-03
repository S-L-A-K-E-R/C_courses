# Prog. C — Projet S1 : Morpion (Tic-Tac-Toe)

## 1. Objectif du projet

Votre objectif est de développer un jeu de **morpion (Tic-Tac-Toe) complet et jouable à un ou deux joueurs**, en langage C, dans un terminal.

Le but n'est pas de créer le programme le plus complexe possible, mais de concevoir un jeu fonctionnel, d'écrire du code que vous comprenez et de savoir expliquer vos choix.

> [!IMPORTANT]
> **Pas besoin de demander à une IA de tout faire !** 
> Profitez de ce premier projet pour mettre en pratique vos connaissances, expérimenter et apprendre à résoudre des problèmes par vous-mêmes.

![Démonstration d'une partie complète avec victoire](assets/01-partie-victoire.webp)

*(les couleurs, animations et scores éventuellement visibles sont facultatifs)*

Le projet est à réaliser **en binôme** et fera l'objet d'une soutenance en fin de semestre (voir section 5).

## 2. Fonctionnalités obligatoires

### 2.1. Menu principal

Au lancement du programme, affichez un menu principal permettant de choisir entre :

- Une partie à deux joueurs (joueur contre joueur).
- Une partie à un joueur (joueur contre ordinateur).
- Quitter le programme.

Exemple :

```text
=============================
           MORPION
=============================
1. Joueur contre joueur
2. Joueur contre ordinateur
3. Quitter

Votre choix :
```

Un **choix invalide** doit entraîner l'affichage d'un message d'erreur et permettre à l'utilisateur de réessayer. À la fin de chaque partie, le programme doit revenir au menu principal sans qu'il soit nécessaire de le relancer.

### 2.2. Initialisation des joueurs

Au début de chaque nouvelle partie :

- Demandez les noms des deux joueurs en **mode 2 joueurs**, ou seulement celui du joueur humain (en **mode 1 joueur**) (l'ordinateur peut avoir un nom prédéfini).
- Stockez les noms dans des tableaux de caractères. Des noms en un seul mot sont suffisants.
- Attribuez un symbole à chacun : `X` au joueur 1 et `O` au joueur 2 (ou à l'ordinateur).
- Initialisez une grille de jeu vide.
- **Choisissez aléatoirement le joueur qui commence** à chaque nouvelle partie, quel que soit le mode.

Au besoin, revoyez les [chaînes de caractères en C](https://www.w3schools.com/c/c_strings.php) et le chapitre du cours sur les nombres aléatoires.

<br>

### 2.3. Représentation et affichage de la grille

La grille contient exactement **3 lignes et 3 colonnes**, soit 9 cases.

Vous êtes libres de choisir une représentation adaptée parmi les notions étudiées en cours. Par <ins>exemple</ins> :

| Représentation possible | Principe |
| --- | --- |
| `char board[3][3]` | Un tableau 2D contenant des caractères. |
| `int board[9]` | Un tableau 1D de 9 entiers représentant les cases. |

Choisissez ce avec quoi vous êtes le plus à l'aise et soyez capables d'expliquer comment vous accédez à une case.

Chaque case doit permettre de distinguer trois états : **vide**, occupée par `X`, ou occupée par `O`. Les valeurs stockées en mémoire n'ont pas besoin d'être les mêmes que les symboles affichés à l'écran.

Au début de chaque partie, les neuf cases doivent être vides. Affichez la grille avant le premier tour et après chaque coup valide, y compris le dernier coup de la partie.

![Exemple de grille vide avec coordonnées](assets/00-grille-vide.png)

Vous êtes libres de personnaliser l'affichage, à condition que la grille soit lisible et que les positions soient clairement indiquées.

<br>

### 2.4. Tours de jeu et coordonnées

Les joueurs placent leur symbole à tour de rôle. Indiquez clairement le nom et le symbole du joueur dont c'est le tour.

Pour un joueur humain, demandez deux coordonnées :

- **X** : la colonne, comprise entre 1 et 3.
- **Y** : la ligne, comprise entre 1 et 3.

Pour rappel, les indices des tableaux en C commencent à **0**, contrairement aux coordonnées demandées à l'utilisateur.

Le changement de joueur n'a lieu qu'après un coup valide et uniquement si la partie n'est pas terminée.

<br>

### 2.5. Vérification des saisies

![Démonstration de coordonnées invalides et d'une case occupée](assets/02-coups-invalides.webp)

Avant toute modification de la grille, votre programme doit vérifier que le coup est autorisé.

- Les coordonnées saisies doivent être des entiers compris entre 1 et 3 inclus.
- Une case déjà occupée ne peut pas être sélectionnée, quel que soit le symbole présent.
- Les coordonnées hors limites (`0`, `-1`, `4`...), les lettres et les valeurs incorrectes (`2.5`, `2abc`...) doivent être refusées.

En cas de saisie invalide, affichez un message d'erreur et demandez au même joueur de réessayer, sans modifier la grille.


### 2.6. Conditions de victoire

Un joueur remporte la partie lorsqu'il aligne trois de ses symboles horizontalement, verticalement ou en diagonale.

Votre programme doit automatiquement vérifier les **8 alignements gagnants** possibles après chaque coup valide : 3 lignes, 3 colonnes et 2 diagonales. Cette règle s'applique à `X` et à `O`.

![Exemples des directions d'alignement](assets/05-alignements.png)

Lorsqu'un joueur gagne, affichez la grille finale, annoncez le nom du gagnant et mettez immédiatement fin à la partie.

### 2.7. Match nul et nouvelle partie

Si les neuf cases sont occupées et qu'aucun joueur n'a gagné, la partie se termine par un **match nul**.

Annoncez le match nul, puis revenez au menu principal, comme après une victoire.

![Démonstration d'une partie se terminant par un match nul](assets/03-match-nul.webp)

<br>

### 2.8. Mode solo : jouer contre l'ordinateur

Le joueur humain joue contre un adversaire contrôlé par votre programme. Développez ce mode progressivement, en deux versions.

#### V1 — Adversaire aléatoire

Lorsque c'est au tour de l'ordinateur, le **programme doit choisir <ins>aléatoirement</ins> une case libre**.
Il n'y a pas d'intelligence ou de logique : il prend juste une case au pif !

#### V2 — Adversaire stratégique

Une fois la V1 fonctionnelle, améliorez-la : votre ordinateur doit être capable de prendre des décisions en fonction de l'état de la grille.

Vous n'avez **pas besoin** de développer un algorithme imbattable ou d'utiliser du `machine learning`.

Exemple de raisonnement possible pour une IA V2 :\
[**Making the Computer Player Strategic** (Beauty and Joy of Computing, UC Berkeley)](https://bjc.berkeley.edu/bjc-r/cur/programming/5-algorithms/6-tic-tac-toe/4-making-computer-player-strategic.html)

<br>

## 3. Barème — 20 points

| Critère d'évaluation | Points |
| --- | ---: |
| Grille : représentation, initialisation et affichage | 2 |
| Coups : coordonnées, alternance, validation et protection des cases occupées | 4 |
| Règles : détection des victoires et des matchs nuls, fin de partie | 4 |
| Menu, noms, nouvelle partie et tirage au sort | 2 |
| Mode solo V1 : adversaire aléatoire | 1 |
| Mode solo V2 : adversaire stratégique | 4 |
| Qualité du code : fonctions, lisibilité et organisation | 3 |
| **Total** | **20** |

La soutenance fera l'objet d'une **note distincte sur 20** (voir section 5.3).

La réalisation d'un morpion fonctionnel constitue l'élément essentiel du projet.\
Une interface attrayante ou des fonctionnalités supplémentaires ne remplacent pas les mécaniques obligatoires. 

<br>

## 4. Bonus créatif — jusqu'à +2 points

Une fois votre morpion fonctionnel, laissez libre cours à votre créativité et allez plus loin avec une fonctionnalité de votre choix !

Quelques pistes :

- Une interface dans le terminal plus soignée, avec des `couleurs` ou des `animations`.
- Un troisième niveau de difficulté, plus avancé (IA **V3** ?).
- Un tableau des scores (victoires, défaites, matchs nuls) conservé au fil des parties (file handling).
- Un système de replay permettant de revoir les coups précédents un par un.
- Un système d'annulation du dernier coup, avec des règles adaptées aux modes de jeu.
- Une grille plus grande ou une variante originale du morpion.
- Une interface graphique avec une bibliothèque telle que [raylib](https://www.raylib.com/) (niveau avancé, entièrement facultatif).

<br>

... et bien plus encore : à vous d’expérimenter et de développer vos compétences !


Jusqu'à 2 points pourront être ajoutés à la note de base.

<br>

## 5. Travail en binôme, GitHub et soutenance

### 5.1. Constitution des groupes

Le projet est à réaliser **par groupes de deux étudiants**. Vérifiez que vous êtes bien inscrits dans le fichier Excel qui répertorie les groupes. Si ce n'est pas le cas, contactez-moi pendant le cours ou rapprochez-vous de votre délégué.


### 5.2. GitHub

L'utilisation de **GitHub est fortement recommandée** pour collaborer, conserver l'historique de votre travail et découvrir les bonnes pratiques de développement en équipe. Vous pouvez créer un dépôt commun et y enregistrer régulièrement vos modifications.

C'est l'occasion de faire vos premiers pas avec GitHub !


### 5.3. Soutenance de fin de semestre et rendus attendus

Une soutenance sera organisée en fin de semestre et fera l'objet d'une **note indépendante sur 20**.

**Rendus attendus :**

- L'ensemble des fichiers sources (`.c` et, le cas échéant, `.h`) nécessaires à la compilation et à l'exécution du projet.
- Un support de présentation PowerPoint (`.pptx`) pour le jour de la soutenance.

**Déroulement de la soutenance :**

1. **Démonstration du jeu** : lancez votre programme et présentez brièvement ses principales fonctionnalités en le faisant tourner.


2. **Présentation technique** : donnez une vue d'ensemble de votre projet et expliquez le fonctionnement de ses grandes parties (affichage de la grille, gestion des saisies, menu...).


3. **Retour d'expérience** : présentez les difficultés rencontrées, les solutions trouvées et la manière dont vous avez réparti et organisé le travail au sein du binôme.


> [!IMPORTANT]
> Avant de rendre votre projet, vérifiez que votre programme compile et fonctionne correctement !
