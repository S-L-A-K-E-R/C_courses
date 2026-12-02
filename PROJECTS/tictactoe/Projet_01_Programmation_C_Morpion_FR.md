# Prog. C — Projet S1 : Morpion (Tic-Tac-Toe)

## 1. Objectif du projet

Votre objectif est de développer un jeu de **morpion (Tic-Tac-Toe) complet et jouable à 1-2 joueurs**, en langage C, dans le terminal habituel.

En cours, vous avez déjà appris à créer un tableau à deux dimensions, à initialiser ses cases et à placer un `X` à une position donnée. \
Ce projet part de ce travail pour vous amener à réaliser un jeu complet.

L'objectif principal n'est pas de créer le programme le plus complexe possible, mais de réaliser un jeu fonctionnel en utilisant les notions étudiées en cours d'écrire du code que vous comprenez et d'être capable d'expliquer son fonctionnement.

<br>

\> **Pas besoin d'utiliser l'AI pour tout faire !** \
C'est un super moyen de mettre en place vos connaissances et vous exercer sur la programmation C (pour le reste de l'année, pour bien apprendre à coder ...).

Ca vous servira pour le reste de vos années à l'ECE ainsi que pour tous les autres languages de programmation que vous pourriez apprendre. ;)

<br>

## 2. Fonctionnalités obligatoires

### 2.1. Menu principal

Au lancement du programme, affichez un menu principal permettant à l'utilisateur de :

- Lancer une nouvelle partie.
- Quitter le programme.

<br>

```text
========================
        MORPION
========================
1. Nouvelle partie
2. Quitter

Votre choix : 1
```

Un **choix invalide** doit entraîner l'affichage d'un message d'erreur et permettre à l'utilisateur de réessayer.

À la fin de chaque partie, le programme doit revenir au menu principal, sans qu'il soit nécessaire de le relancer.

<br>

### 2.2. Initialisation des joueurs

Au début de chaque nouvelle partie :

- **Demandez les noms des deux joueurs** *(à l'aide de `scanf`... voir les [STRING en prog. C](https://www.w3schools.com/c/c_strings.php) au besoin !)*.
- Stockez leurs noms dans des tableaux de caractères. 
- Attribuez le symbole `X` au joueur 1 et le symbole `O` au joueur 2.
- Initialisez une grille de jeu vide. Choississez un joueur aléatoire pour commencer 

<br>

### 2.3. Grille de jeu

La grille doit être représentée par un tableau de caractères à deux dimensions, comportant **3 lignes et 3 colonnes**.
(REVIEW TODO: let them have the choice, but guide them a bit. I don't want to make it too directed, otherwise they'll just push everything to an AI and sleep... :( )

```c
char board[3][3];
```

(REVIEW TODO: add a possible "INT" list of 9 dimensions, it has to be up to them. But they take whatever is the most comfortable for them).


Chaque case ne peut contenir que l'un des caractères suivants :

| Caractère | Signification      |
| :-------: | ------------------ |
|   `' '`   | Case vide (espace) |
|   `'X'`   | Joueur 1           |
|   `'O'`   | Joueur 2           |

Au début de chaque partie, les neuf cases doivent contenir le caractère espace. Attention : `' '`, `'0'` et `'\0'` sont des caractères différents.

La grille doit être affichée avant le premier tour et après chaque coup valide, y compris le dernier coup de la partie. Elle doit être lisible et ressembler à une véritable grille de morpion.

Exemple de grille vide :

```
      1   2   3  *(X)*
    +---+---+---+
  1 |   |   |   |
    +---+---+---+
  2 |   |   |   |
    +---+---+---+
  3 |   |   |   |
    +---+---+---+
  *(Y)*
```

Vous êtes libres de personnaliser l'affichage dans le terminal, à condition que la grille reste claire et lisible.

<br>

### 2.4. Tours de jeu et coordonnées

Les joueurs placent leur symbole à tour de rôle. 

Affichez le nom et le symbole du joueur dont c'est le tour, puis demandez-lui de saisir deux coordonnées :

- `x_pos` : la colonne, comprise entre 1 et 3.
- `y_pos` : la ligne, comprise entre 1 et 3.

Pour rappel, les indices d'un tableau en C commencent à 0. L'utilisateur saisit des coordonnées comprises entre 1 et 3, alors que les indices du tableau vont de 0 à 2. Dans notre tableau à deux dimensions, le premier indice correspond à la ligne et le second à la colonne.

Exemple :

```text
Au tour d'Alice (X)
Saisissez X (1-3) : 3
Saisissez Y (1-3) : 2

      1   2   3
    +---+---+---+
  1 |   |   |   |
    +---+---+---+
  2 |   |   | X |
    +---+---+---+
  3 |   |   |   |
    +---+---+---+

Au tour de Bob (O)
```

La position `(3, 2)` correspond à la deuxième ligne et à la troisième colonne de la grille affichée. Le changement de joueur ne doit avoir lieu qu'après un coup valide.

### 2.5. Vérification des saisies

Le programme doit vérifier les saisies de l'utilisateur avant toute modification de la grille.

- Les deux coordonnées doivent être des nombres entiers compris entre 1 et 3 inclus.
- Les valeurs telles que `0`, `-1`, `4`, les lettres et les saisies numériques incorrectes (par exemple `2.5` ou `2abc`) doivent être refusées. Les saisies invalides dans le menu doivent également être gérées.
- Un joueur ne peut pas placer son symbole dans une case déjà occupée, quel que soit le symbole présent.
- Lorsqu'un coup est invalide, affichez un message d'erreur compréhensible et demandez au même joueur de réessayer. Ne modifiez pas la grille et ne faites pas perdre son tour au joueur.
- Le programme ne doit ni accéder à un élément du tableau avec des indices invalides, ni planter, ni rester bloqué en cas de saisie incorrecte.

Lorsque vous utilisez `scanf`, pensez à vérifier si la valeur attendue a bien été lue et à gérer les caractères indésirables avant de demander une nouvelle saisie.

### 2.6. Conditions de victoire

Après chaque coup valide, le programme doit automatiquement vérifier si le joueur qui vient de jouer a gagné.

Un joueur remporte la partie lorsqu'il aligne trois symboles identiques horizontalement, verticalement ou en diagonale.

```text
Horizontale      Verticale        Diagonales

X | X | X        X |   |          X |   |        |   | X
--+---+--        --+---+--        --+---+--      --+---+--
  |   |          X |   |            | X |        | X |
--+---+--        --+---+--        --+---+--      --+---+--
  |   |          X |   |            |   | X    X |   |
```

Votre programme doit vérifier les huit alignements gagnants possibles : trois lignes, trois colonnes et deux diagonales. Un alignement de cases vides ne doit jamais être considéré comme une victoire. Les règles s'appliquent aussi bien au symbole `X` qu'au symbole `O`.

Lorsqu'un joueur gagne, affichez la grille finale, annoncez le nom du gagnant et mettez immédiatement fin à la partie.

### 2.7. Match nul et nouvelle partie

Si les neuf cases sont occupées et qu'aucun joueur n'a gagné, la partie se termine par un match nul.

La victoire est prioritaire sur le match nul, même si le coup gagnant remplit la dernière case disponible.

Exemples de messages de fin de partie :

```text
Félicitations, Alice ! Vous avez gagné la partie !
```

```text
Match nul ! Aucun joueur n'a gagné.
```

Après une victoire ou un match nul, revenez au menu principal. Le lancement d'une nouvelle partie doit réinitialiser la grille, demander à nouveau le nom des deux joueurs et donner le premier tour au joueur `X`.

## 3. Organisation du code

L'utilisation de fonctions est **fortement recommandée** et fait partie de l'évaluation de la qualité du code. Évitez de placer l'intégralité du jeu dans la fonction `main()`.

Voici quelques exemples de fonctions que vous pourriez créer :

| Fonction proposée   | Rôle                                                       |
| ------------------- | ---------------------------------------------------------- |
| `displayMenu()`     | Afficher le menu principal                                 |
| `initializeBoard()` | Réinitialiser toutes les cases avec des espaces            |
| `displayBoard()`    | Afficher l'état actuel de la grille                        |
| `isValidMove()`     | Vérifier si un coup est autorisé                           |
| `checkWinner()`     | Détecter un alignement gagnant                             |
| `isBoardFull()`     | Vérifier s'il reste des cases vides                        |
| `playGame()`        | Gérer le déroulement de la partie et les tours des joueurs |

Il s'agit de suggestions : les noms et les signatures de ces fonctions ne sont pas imposés. À vous de choisir comment organiser votre programme.

Utilisez des noms de variables et de fonctions explicites, une indentation cohérente et des commentaires lorsqu'ils permettent d'expliquer une logique qui n'est pas évidente.

Votre programme doit pouvoir être compilé et exécuté à l'aide d'un compilateur C. Une version fonctionnant uniquement dans le terminal est suffisante pour obtenir la note maximale.

## 4. Tests du programme

Avant de rendre votre projet, assurez-vous de pouvoir reproduire les situations suivantes :

| Test                                              | Résultat attendu                                           |
| ------------------------------------------------- | ---------------------------------------------------------- |
| Lancer une nouvelle partie                        | Grille vide, saisie des deux noms et premier tour pour `X` |
| Saisir une position valide                        | Le bon symbole est placé dans la bonne case                |
| Saisir une coordonnée hors limites ou incorrecte  | Message d'erreur ; le même joueur réessaie                 |
| Sélectionner une case occupée                     | Message d'erreur ; le symbole existant reste inchangé      |
| Compléter une ligne, une colonne ou une diagonale | Le bon gagnant est annoncé                                 |
| Réaliser un alignement gagnant au neuvième coup   | Victoire, et non match nul                                 |
| Remplir la grille sans gagnant                    | Un match nul est annoncé                                   |
| Lancer une deuxième partie                        | La grille et les joueurs sont réinitialisés                |
| Saisir un choix invalide dans le menu             | Message d'erreur ; le menu reste utilisable                |
| Sélectionner « Quitter »                          | Le programme se termine normalement                        |

Testez les victoires des deux joueurs ainsi que les huit alignements gagnants possibles. Effectuez plusieurs parties, et ne vous contentez pas d'un seul exemple fonctionnel.

## 5. Barème — 20 points

| Critère d'évaluation                                                                                                  | Points |
| --------------------------------------------------------------------------------------------------------------------- | -----: |
| Grille : tableau de caractères 2D, initialisation et affichage                                                        |      3 |
| Coups : conversion des coordonnées, alternance des joueurs, vérification des saisies et protection des cases occupées |      4 |
| Règles du jeu : détection des victoires et des matchs nuls, gestion correcte de la fin de partie                      |      5 |
| Menu principal, noms des joueurs et possibilité de lancer une nouvelle partie                                         |      2 |
| Qualité du code : fonctions, lisibilité et organisation                                                               |      3 |
| Démonstration individuelle et compréhension du code rendu                                                             |      3 |
| **Total**                                                                                                             | **20** |

La réalisation d'un morpion fonctionnel constitue l'élément essentiel de ce projet. Des fonctionnalités supplémentaires ou une interface attrayante ne peuvent pas remplacer les mécaniques de jeu obligatoires. Des points partiels pourront être attribués pour les fonctionnalités effectivement réalisées et démontrées.

## 6. Bonus créatif — jusqu'à +2 points

Une fois les fonctionnalités obligatoires opérationnelles, vous pouvez développer une fonctionnalité supplémentaire de votre choix. Ce bonus a pour objectif d'encourager votre créativité, votre curiosité et votre autonomie.

Quelques pistes possibles :

- Une interface dans le terminal plus soignée, avec des couleurs ou des animations.
- Un mode solo contre l'ordinateur, avec différents niveaux de difficulté.
- Un tableau des scores conservant le nombre de victoires, de défaites et de matchs nuls au fil des parties.
- Un mode tournoi ou une série de parties en deux manches gagnantes.
- Un système de replay permettant de rejouer visuellement les coups précédents, un par un.
- Un système d'annulation du dernier coup, avec des règles convenues entre les deux joueurs.
- Un nouveau mode de jeu, une grille plus grande ou une variante originale du morpion.
- Une interface graphique utilisant une bibliothèque comme raylib (niveau avancé, entièrement facultatif).

Ces idées ne sont que des exemples. Vous êtes encouragés à imaginer vos propres fonctionnalités. Votre bonus doit se distinguer de celui des autres étudiants : si plusieurs étudiants choisissent le même concept général, chacun devra personnaliser son implémentation ou ses mécaniques de jeu plutôt que de proposer une fonctionnalité identique.

Vous devrez être capables de présenter votre bonus et d'expliquer comment vous l'avez réalisé.

Les points bonus seront attribués en fonction de l'originalité, du bon fonctionnement et de votre compréhension de la fonctionnalité, et non uniquement en fonction de sa complexité. Jusqu'à 2 points pourront être ajoutés à la note de base, la note finale étant plafonnée à 20/20. Aucune bibliothèque externe n'est nécessaire pour réaliser les fonctionnalités obligatoires.

## 7. Travail individuel et utilisation de l'intelligence artificielle

Il s'agit de votre premier projet de programmation. Vous devez concevoir et réaliser votre propre solution. Il n'est pas attendu que vous écriviez un code parfait ou que vous sachiez tout faire dès le départ. Expérimenter, faire des erreurs, tester et déboguer font partie de l'apprentissage.

Vous pouvez consulter les supports de cours, la documentation et d'autres ressources pédagogiques. Vous pouvez utiliser une intelligence artificielle comme outil d'apprentissage pour comprendre une notion, interpréter une erreur de compilation ou obtenir un indice. En revanche, ne demandez pas à une IA de générer votre projet ou de programmer ses fonctionnalités à votre place. Ne rendez pas de code que vous n'êtes pas capables d'expliquer.

Lors de l'évaluation, il pourra vous être demandé d'expliquer une partie de votre code, de simuler manuellement le déroulement d'une partie, de justifier le fonctionnement de votre solution ou de réaliser une petite modification de votre programme. La démonstration et la compréhension de votre code font partie de votre note.

**Un programme simple que vous avez réalisé et que vous comprenez vaut mieux qu'un programme complexe que vous êtes incapables d'expliquer.**

## 8. Rendu du projet

Rendez l'ensemble des fichiers sources (`.c` et, le cas échéant, `.h`) nécessaires à la compilation et à l'exécution de votre projet. Ajoutez un court fichier `README.md` expliquant comment compiler et lancer le jeu, présentant les fonctionnalités supplémentaires et signalant les éventuelles limitations connues. Si vous utilisez une bibliothèque externe pour un bonus, indiquez également les instructions d'installation et de compilation.

Avant de rendre votre projet, vérifiez que votre programme compile, que toutes les mécaniques de jeu obligatoires fonctionnent et que vous êtes capables d'expliquer votre propre implémentation.

**Amusez-vous à développer votre jeu et appropriez-vous ce projet !**
