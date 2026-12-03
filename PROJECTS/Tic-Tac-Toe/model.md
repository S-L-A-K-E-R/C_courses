# Projet C — Le Morpion (Tic-Tac-Toe)

**Objectif :** développer un jeu de morpion jouable à deux dans un terminal, en langage C, en utilisant un tableau à deux dimensions.

![Démonstration d'une partie complète : victoire de X](assets/01-partie-victoire.webp)

> Les animations illustrent une version avancée du jeu. Les couleurs, les effets visuels et le système de scores sont facultatifs : concentrez-vous d'abord sur le fonctionnement du jeu.

## 1. Règles du jeu

Le morpion se joue à deux joueurs, sur une grille de **3 × 3 cases**. Le premier joueur utilise le symbole `X`, le second le symbole `O`. Les joueurs jouent à tour de rôle, en plaçant leur symbole dans une case vide.

Un joueur gagne s'il aligne trois de ses symboles sur une même ligne, une même colonne ou l'une des deux diagonales. Si les neuf cases sont remplies et qu'aucun joueur n'a gagné, la partie se termine par un **match nul**.

## 2. Initialiser et afficher la grille

Vous devez utiliser un tableau à deux dimensions de type `char`, contenant 3 lignes et 3 colonnes. Au début de la partie, toutes les cases doivent être vides. Vous pouvez utiliser le caractère espace `' '` ou le caractère `'.'` pour représenter une case vide.

La grille doit être affichée au lancement du programme, puis après chaque coup valide. Il doit être possible de distinguer les cases, les lignes, les colonnes et les symboles des joueurs.

![Exemple de grille vide avec coordonnées](assets/00-grille-vide.png)

Il est fortement recommandé de créer une fonction dédiée à l'affichage de la grille, afin de ne pas répéter le même code à plusieurs endroits du programme.

## 3. Demander les coordonnées du joueur

À chaque tour, le programme doit indiquer quel joueur doit jouer, puis demander une position composée de deux coordonnées :

- **X** : numéro de la colonne, de 1 à 3 (de gauche à droite).
- **Y** : numéro de la ligne, de 1 à 3 (de haut en bas).

Par exemple, la position `X = 3`, `Y = 2` correspond à la case de droite, sur la deuxième ligne.

Attention : en C, les indices d'un tableau de taille 3 vont de `0` à `2`, et non de `1` à `3`. Il faut donc convertir les coordonnées saisies par le joueur avant d'accéder au tableau. Le premier indice désigne la ligne (Y), le second la colonne (X).

![Correspondance entre coordonnées et indices du tableau](assets/04-coordonnees.png)

Vous pouvez demander les deux coordonnées séparément ou les lire sur une même ligne (par exemple `3 2`).

## 4. Vérifier la validité d'un coup

Avant de placer le symbole dans la grille, le programme doit vérifier que :

- Les deux coordonnées sont des nombres entiers compris entre 1 et 3.
- La case choisie est libre.

Si le coup est invalide, affichez un message d'erreur clair et demandez une nouvelle position **au même joueur**. Ne modifiez pas la grille et ne passez pas au joueur suivant.

Ne tentez jamais d'accéder au tableau avant d'avoir vérifié que les coordonnées sont valides.

![Démonstration de coordonnées invalides et d'une case occupée](assets/02-coups-invalides.webp)

## 5. Alterner les joueurs

Le joueur `X` commence la partie. Après chaque coup valide, si la partie n'est pas terminée, le joueur suivant prend la main : `X`, puis `O`, puis `X`, et ainsi de suite.

Il doit être impossible de jouer deux coups valides consécutifs avec le même symbole.

## 6. Détecter la fin de la partie

Après chaque coup valide, votre programme doit vérifier si le joueur actuel a gagné. Pensez à vérifier les huit alignements possibles : les trois lignes, les trois colonnes et les deux diagonales.

![Exemples des quatre directions d'alignement](assets/05-alignements.png)

Si le joueur gagne, affichez le nom ou le symbole du gagnant et arrêtez la partie. Si aucun joueur ne gagne, vérifiez si la grille est pleine. Si c'est le cas, annoncez un match nul et arrêtez la partie.

**Important :** vérifiez la victoire avant le match nul. Le dernier coup de la partie peut remplir la grille tout en créant un alignement gagnant.

![Démonstration d'un match nul](assets/03-match-nul.webp)

## 7. Organisation du programme

Organisez votre programme en utilisant des fonctions. Voici quelques exemples de responsabilités que vous pouvez séparer :

- Initialiser la grille.
- Afficher la grille.
- Demander et vérifier les coordonnées.
- Vérifier si un joueur a gagné.
- Vérifier si la grille est pleine.

Vous êtes libres de choisir le nom, les paramètres et le type de retour de vos fonctions. Évitez les répétitions inutiles et utilisez des noms de variables explicites.

## 8. Fonctionnalités bonus (facultatives)

Lorsque le jeu fonctionne entièrement, vous pouvez améliorer l'expérience utilisateur :

- Utiliser des couleurs différentes pour les joueurs X et O.
- Mettre en évidence les trois cases gagnantes, avec une animation si souhaité.
- Proposer de rejouer sans redémarrer le programme.
- Ajouter un tableau de scores pour les victoires et les matchs nuls.
- Permettre de choisir le nom des joueurs ou développer un adversaire contrôlé par l'ordinateur.

Les bonus ne remplacent pas les fonctionnalités obligatoires. Un jeu simple, complet et fiable est préférable à un jeu complexe qui ne respecte pas les règles.

## 9. Vérifications avant le rendu

- [ ] Le programme compile et se lance correctement.
- [ ] La grille est un tableau de caractères à deux dimensions de taille 3 × 3.
- [ ] La grille vide et les coups joués sont correctement affichés.
- [ ] Les coordonnées X et Y sont comprises entre 1 et 3 et converties correctement.
- [ ] Une position hors limites, non numérique ou déjà occupée est refusée.
- [ ] Un coup invalide ne change pas le joueur actuel.
- [ ] Les joueurs X et O alternent après chaque coup valide.
- [ ] Les huit alignements gagnants sont pris en compte.
- [ ] Le match nul est détecté, et la victoire est prioritaire au dernier coup.
- [ ] La partie s'arrête dès qu'un résultat est obtenu.
- [ ] Le programme est organisé en fonctions et le code est lisible.

**À rendre :** le code source C de votre projet (`.c` et, si nécessaire, `.h`), ainsi que les éventuelles instructions de compilation ou dépendances si vous avez ajouté des fonctionnalités particulières.
