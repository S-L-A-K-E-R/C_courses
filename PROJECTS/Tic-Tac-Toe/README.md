# Prog. C — Projet S1 : Morpion (Tic-Tac-Toe)

## 1. Objectif du projet

Votre objectif est de développer un jeu de **morpion (Tic-Tac-Toe) complet et jouable à un ou deux joueurs**, en langage C, dans un terminal.

En cours, vous avez déjà manipulé des tableaux, notamment des tableaux à deux dimensions, initialisé des cases et placé un `X` à une position donnée. Ce projet vous permettra de réutiliser ces connaissances pour réaliser un véritable jeu.

Le but n'est pas de créer le programme le plus complexe possible, mais de concevoir un jeu fonctionnel, d'écrire du code que vous comprenez et de savoir expliquer vos choix.

> [!IMPORTANT]
> **Pas besoin de demander à une IA de tout faire !** Profitez de ce premier projet pour mettre en pratique vos connaissances, expérimenter et apprendre à résoudre des problèmes par vous-mêmes. Ces compétences vous serviront pendant le reste de votre cursus à l'ECE, en C comme dans les autres langages de programmation. ;)

![Démonstration d'une partie complète avec victoire](assets/01-partie-victoire.webp)

Les visuels de ce document sont des exemples de comportement, pas des interfaces à reproduire à l'identique. Les couleurs, animations et scores éventuellement visibles sont facultatifs.

Le projet est à réaliser **en binôme** et fera l'objet d'une soutenance en fin de semestre (voir section 7).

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

- Demandez les noms des deux joueurs en mode deux joueurs, ou seulement celui du joueur humain en mode solo (l'ordinateur peut avoir un nom prédéfini).
- Stockez les noms dans des tableaux de caractères. Des noms en un seul mot sont suffisants. Si vous utilisez `scanf`, limitez la longueur lue à la capacité de votre tableau, en laissant une place pour le caractère de fin de chaîne.
- Attribuez un symbole à chacun : `X` au joueur 1 et `O` au joueur 2 (ou à l'ordinateur).
- Initialisez une grille de jeu vide.
- **Choisissez aléatoirement le joueur qui commence** à chaque nouvelle partie, quel que soit le mode.

Au besoin, revoyez les [chaînes de caractères en C](https://www.w3schools.com/c/c_strings.php) et le chapitre du cours sur les nombres aléatoires.

### 2.3. Représentation et affichage de la grille

La grille contient exactement **3 lignes et 3 colonnes**, soit 9 cases.

Vous êtes libres de choisir une représentation adaptée parmi les notions étudiées en cours. Par exemple :

| Représentation possible | Principe |
| --- | --- |
| `char board[3][3]` | Un tableau 2D contenant des caractères. |
| `int board[9]` | Un tableau 1D de 9 entiers représentant les cases. |

Ce ne sont que deux exemples : d'autres combinaisons sont possibles. Choisissez celle avec laquelle vous êtes le plus à l'aise et soyez capables d'expliquer comment vous accédez à une case.

Chaque case doit permettre de distinguer trois états : **vide**, occupée par `X`, ou occupée par `O`. Les valeurs stockées en mémoire n'ont pas besoin d'être les mêmes que les symboles affichés à l'écran.

Au début de chaque partie, les neuf cases doivent être vides. Affichez la grille avant le premier tour et après chaque coup valide, y compris le dernier coup de la partie.

![Exemple de grille vide avec coordonnées](assets/00-grille-vide.png)

Vous êtes libres de personnaliser l'affichage, à condition que la grille soit lisible et que les positions soient clairement indiquées.

### 2.4. Tours de jeu et coordonnées

Les joueurs placent leur symbole à tour de rôle. Indiquez clairement le nom et le symbole du joueur dont c'est le tour.

Pour un joueur humain, demandez deux coordonnées :

- **X** : la colonne, comprise entre 1 et 3.
- **Y** : la ligne, comprise entre 1 et 3.

Par exemple, la position `(3, 2)` correspond à la troisième colonne et à la deuxième ligne.

![Correspondance entre coordonnées et indices dans un exemple de tableau 2D](assets/04-coordonnees.png)

Pour rappel, les indices des tableaux en C commencent à **0**, contrairement aux coordonnées demandées à l'utilisateur. Réfléchissez à la manière de convertir ces coordonnées selon la représentation que vous avez choisie (1D ou 2D).

Le changement de joueur n'a lieu qu'après un coup valide, si la partie n'est pas terminée.

### 2.5. Vérification des saisies

Avant toute modification de la grille, votre programme doit vérifier que le coup est autorisé.

- Les coordonnées saisies doivent être des entiers compris entre 1 et 3 inclus.
- Une case déjà occupée ne peut pas être sélectionnée, quel que soit le symbole présent.
- Les coordonnées hors limites (`0`, `-1`, `4`...), les lettres et les valeurs incorrectes (`2.5`, `2abc`...) doivent être refusées. Il en va de même pour les choix invalides du menu.
- En cas d'erreur, affichez un message compréhensible et demandez **au même joueur** de réessayer. La grille ne doit pas être modifiée.

Le programme ne doit ni accéder à un élément du tableau avec un indice invalide, ni planter, ni rester bloqué en cas de saisie incorrecte.

> [!TIP]
> Si vous utilisez `scanf`, vérifiez si la lecture a réussi et réfléchissez à la gestion des caractères qui restent dans le flux d'entrée. Une conversion entière réussie ne garantit pas, à elle seule, que toute la saisie est correcte.

![Démonstration de coordonnées invalides et d'une case occupée](assets/02-coups-invalides.webp)

### 2.6. Conditions de victoire

Un joueur remporte la partie lorsqu'il aligne trois de ses symboles horizontalement, verticalement ou en diagonale.

Votre programme doit automatiquement vérifier les **8 alignements gagnants** possibles après chaque coup valide : 3 lignes, 3 colonnes et 2 diagonales. Cette règle s'applique à `X` et à `O`. Trois cases vides ne constituent pas une victoire !

![Exemples des directions d'alignement](assets/05-alignements.png)

Lorsqu'un joueur gagne, affichez la grille finale, annoncez le nom du gagnant et mettez immédiatement fin à la partie. Aucun coup supplémentaire ne doit être joué.

### 2.7. Match nul et nouvelle partie

Si les neuf cases sont occupées et qu'aucun joueur n'a gagné, la partie se termine par un **match nul**.

Attention : la victoire est prioritaire sur le match nul, y compris lorsque le dernier coup remplit la neuvième case.

![Démonstration d'une partie se terminant par un match nul](assets/03-match-nul.webp)

Après une victoire ou un match nul, revenez au menu principal. À chaque nouvelle partie, la grille doit être réinitialisée, les noms demandés selon le mode choisi et le premier joueur tiré au sort de nouveau.

### 2.8. Mode solo : jouer contre l'ordinateur

Le joueur humain joue contre un adversaire contrôlé par votre programme. Développez ce mode progressivement, en deux versions.

#### V1 — Adversaire aléatoire

Lorsque c'est au tour de l'ordinateur, le programme doit choisir aléatoirement et jouer automatiquement un coup valide sur une case libre, sans demander de coordonnées à l'utilisateur.

Il applique les mêmes règles que pour un joueur humain : affichage, victoire, match nul et changement de tour. Si l'ordinateur est tiré au sort au début, il doit jouer le premier coup. Il ne doit jamais écraser une case occupée ni jouer après la fin de la partie.

À vous de trouver comment sélectionner une case disponible en utilisant les notions de nombres aléatoires vues en cours.

#### V2 — Adversaire stratégique

Une fois la V1 fonctionnelle, améliorez-la : votre ordinateur doit être capable de prendre des décisions en fonction de l'état de la grille.

Au minimum, il doit savoir profiter d'une occasion de gagner immédiatement, ou bloquer une victoire adverse imminente s'il ne peut pas lui-même gagner. En l'absence de situation particulière, il peut continuer à choisir une case libre au hasard.

Conservez les deux niveaux de difficulté, accessibles au joueur en mode solo. Vous n'avez pas besoin de développer un algorithme imbattable ou d'utiliser du machine learning.

**Ressource pédagogique :** [Making the Computer Player Strategic — Beauty and Joy of Computing, UC Berkeley](https://bjc.berkeley.edu/bjc-r/cur/programming/5-algorithms/6-tic-tac-toe/4-making-computer-player-strategic.html). Le tutoriel est en anglais et utilise un autre langage : inspirez-vous du raisonnement et adaptez-le à votre propre programme en C.

## 3. Organisation du code

L'utilisation de fonctions est **fortement recommandée** et fait partie de l'évaluation de la qualité du code. Évitez de placer tout votre jeu dans `main()`.

Identifiez les actions qui se répètent ou qui peuvent être isolées. Réfléchissez aux informations dont chaque fonction a besoin et à ce qu'elle doit éventuellement retourner.

Vous êtes libres de choisir le nombre de fonctions, leurs noms, leurs paramètres, les types de retour et l'organisation de vos fichiers. Il n'existe pas une seule bonne manière de programmer ce jeu.

Utilisez des noms explicites, une indentation cohérente et des commentaires lorsque la logique mérite une explication. Une version en terminal, sans bibliothèque graphique, est suffisante pour obtenir la note maximale.

## 4. Tests du programme

Avant de rendre votre projet, assurez-vous que les situations suivantes fonctionnent correctement :

| Test | Résultat attendu |
| --- | --- |
| Lancer une partie à deux joueurs | Grille vide, deux noms, premier joueur tiré au sort. |
| Lancer une partie en solo | Grille vide, nom du joueur humain, choix du niveau. |
| L'ordinateur commence | Il joue automatiquement sur une case libre. |
| Saisir une position valide | Le symbole est placé dans la bonne case. |
| Saisir une coordonnée incorrecte ou hors limites | Message d'erreur ; le même joueur réessaie. |
| Sélectionner une case occupée | Message d'erreur ; la grille reste inchangée. |
| L'ordinateur aléatoire joue avec une seule case libre | Il choisit cette case, sans rester bloqué. |
| L'ordinateur stratégique peut gagner immédiatement | Il joue le coup gagnant. |
| L'adversaire peut gagner au prochain tour, sans victoire immédiate possible pour l'ordinateur | L'ordinateur bloque la menace si un seul coup permet de le faire. |
| Compléter une ligne, une colonne ou une diagonale | Le bon gagnant est annoncé ; la partie s'arrête. |
| Réaliser un alignement au neuvième coup | Victoire, et non match nul. |
| Remplir la grille sans gagnant | Match nul ; aucun coup supplémentaire. |
| Lancer une deuxième partie, éventuellement dans un autre mode | Nouvelle grille, joueurs réinitialisés, nouveau tirage au sort. |
| Saisir un choix invalide dans le menu | Message d'erreur ; le menu reste utilisable. |
| Sélectionner « Quitter » | Le programme se termine normalement. |

Testez les victoires des deux symboles, les huit alignements possibles et les deux possibilités de premier joueur. Faites plusieurs parties : une seule partie réussie ne garantit pas que votre programme fonctionne dans tous les cas.

## 5. Barème — 20 points

| Critère d'évaluation | Points |
| --- | ---: |
| Grille : représentation, initialisation et affichage | 2 |
| Coups : coordonnées, alternance, validation et protection des cases occupées | 3 |
| Règles : détection des victoires et des matchs nuls, fin de partie | 4 |
| Menu, noms, nouvelle partie et tirage au sort | 2 |
| Mode solo V1 : adversaire aléatoire | 2 |
| Mode solo V2 : adversaire stratégique | 2 |
| Qualité du code : fonctions, lisibilité et organisation | 2 |
| Soutenance : démonstration et compréhension du code par les deux membres | 3 |
| **Total** | **20** |

La réalisation d'un morpion fonctionnel constitue l'élément essentiel du projet. Une interface attrayante ou des fonctionnalités supplémentaires ne remplacent pas les mécaniques obligatoires. Des points partiels pourront être attribués selon les fonctionnalités effectivement réalisées et démontrées.

## 6. Bonus créatif — jusqu'à +2 points

Une fois les fonctionnalités obligatoires opérationnelles, vous pouvez développer une fonctionnalité supplémentaire de votre choix. Ce bonus est l'occasion de faire preuve de créativité, de curiosité et d'autonomie.

Quelques pistes :

- Une interface dans le terminal plus soignée, avec des couleurs ou des animations.
- Un troisième niveau de difficulté, plus avancé que l'adversaire stratégique.
- Un tableau des scores (victoires, défaites, matchs nuls) conservé au fil des parties.
- Un tournoi ou une série de parties en deux manches gagnantes.
- Un système de replay permettant de revoir les coups précédents un par un.
- Un système d'annulation du dernier coup, avec des règles adaptées aux modes de jeu.
- Une grille plus grande ou une variante originale du morpion.
- Une interface graphique avec une bibliothèque telle que [raylib](https://www.raylib.com/) (niveau avancé, entièrement facultatif).

Ces idées ne sont que des exemples. Vous êtes encouragés à imaginer vos propres fonctionnalités. Votre bonus doit se distinguer de celui des autres binômes.

Vous devrez être capables de présenter votre bonus et d'expliquer comment vous l'avez réalisé. Les points seront attribués en fonction de son originalité, de son bon fonctionnement et de votre compréhension, pas uniquement de sa complexité. Jusqu'à 2 points pourront être ajoutés à la note de base, la note finale étant plafonnée à 20/20.

## 7. Travail en binôme, GitHub et soutenance

### 7.1. Constitution des groupes

Le projet est à réaliser **par groupes de deux étudiants**. Vérifiez que vous êtes bien inscrits dans le fichier Excel qui répertorie les groupes. Si ce n'est pas le cas, contactez-moi pendant le cours ou rapprochez-vous de votre délégué.

Répartissez le travail entre vous, mais assurez-vous que chacun comprend l'ensemble du projet et puisse expliquer le code réalisé.

### 7.2. GitHub

L'utilisation de **GitHub est fortement recommandée** pour collaborer, conserver l'historique de votre travail et découvrir les bonnes pratiques de développement en équipe. Vous pouvez créer un dépôt commun et y enregistrer régulièrement vos modifications. C'est l'occasion de faire vos premiers pas avec Git et GitHub !

### 7.3. Utilisation de l'intelligence artificielle

Il n'est pas attendu que votre code soit parfait ou que vous sachiez tout faire dès le départ. Expérimenter, faire des erreurs, tester et déboguer font partie de l'apprentissage.

Vous pouvez consulter les supports de cours, la documentation et d'autres ressources pédagogiques. Vous pouvez utiliser une intelligence artificielle pour comprendre une notion, interpréter une erreur de compilation ou obtenir un indice. En revanche, ne lui demandez pas de générer votre projet ou de programmer ses fonctionnalités à votre place. Ne rendez pas de code que vous ne pouvez pas expliquer.

**Un programme simple que vous avez réalisé et que vous comprenez vaut mieux qu'un programme complexe que vous êtes incapables d'expliquer.**

### 7.4. Soutenance de fin de semestre

Compte tenu des circonstances particulières de cette année, une soutenance sera organisée en fin de semestre.

Préparez un support de présentation et apportez votre code source ainsi qu'une version fonctionnelle du jeu. Lors de la soutenance, présentez vos choix d'implémentation, démontrez les fonctionnalités réalisées et expliquez votre travail à deux.

Il pourra être demandé à chacun d'expliquer une partie du code, de simuler manuellement le déroulement d'une partie, de justifier un choix ou de réaliser une petite modification de votre programme. La démonstration et la compréhension du code font partie de la note.

## 8. Rendu du projet

Rendez l'ensemble des fichiers sources (`.c` et, le cas échéant, `.h`) nécessaires à la compilation et à l'exécution de votre projet, ainsi que votre support de présentation.

Ajoutez un court fichier `README.md` expliquant comment compiler et lancer le jeu, présentant vos fonctionnalités supplémentaires et signalant les éventuelles limitations connues. Si vous utilisez une bibliothèque externe pour un bonus, indiquez également les instructions d'installation et de compilation.

Avant de rendre votre projet, vérifiez que votre programme compile, que toutes les mécaniques obligatoires fonctionnent et que les deux membres du groupe sont capables d'expliquer leur implémentation.

**Amusez-vous à développer votre jeu et appropriez-vous ce projet !**
