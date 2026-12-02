# Cours 4 - Les circuits combinatoires

Nous avons vu jusqu'à présent les différents composants d'un ordinateur et la manière dont ils exécutent des programmes. Cependant, il reste un dernier point à éclaircir : comment le processeur fait-il pour réaliser les calculs ? Comment fonctionnent les instructions `ADD`, `SUB` ou encore `MULT` ?

Pour répondre à cette question, il nous faut zoomer une toute dernière fois directement dans l'UAL, pour nous rendre compte qu'à l'intérieur se trouve une multitude de circuits électroniques appelés des **circuits combinatoires**.

## Circuits et booléens

Vous le savez déjà, mais l'ordinateur ne manipule que des signaux électriques. Pour simplifier, on peut représenter ces signaux par deux niveaux :

- Un niveau de tension bas, représenté par un **0**.

- Un niveau de tension haut, représenté par un **1**.

Nos circuits combinatoires doivent donc être capables de manipuler ces signaux tout en produisant un résultat.

Pour cela, nous allons utiliser des **variables booléennes** (comme en Python), qui ne peuvent prendre que deux valeurs : 0 ou 1 (faux ou vrai).

!!! example "Première manipulation"

    Prenons un exemple : un ordinateur doit allumer un voyant uniquement lorsque deux conditions sont réunies : un bouton A est activé ET un bouton B est activé.

    Comment pourrait-on représenter le fonctionnement de ce système avec uniquement des 0 et des 1 ?

    Pour cela, on va essayer de représenter la situation dans un tableau dont vous complèterez la dernière colonne :

    | Bouton A | Bouton B | Voyant |
    |:---:|:---:|:---:|
    | 0 | 0 | ... |
    | 0 | 1 | ... |
    | 1 | 0 | ... |
    | 1 | 1 | ... |

On remarque que le voyant s'allume uniquement lorsque les deux boutons sont activés. On peut représenter ce comportement par une opération logique appelée **ET**.

Il existe trois opérations booléennes fondamentales que nous avons déjà vues en Python, mais dont voici un rappel du fonctionnement :

### L'opération ET

L'opération ET produit 1 uniquement lorsque les deux valeurs sont égales à 1.

On peut noter cette opération `A ET B`, ou plus simplement `A AND B`.

| A | B | A ET B |
|:---:|:---:|:---:|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

### L'opération OU

L'opération OU produit 1 lorsqu'au moins une des deux valeurs est égale à 1.

Attention : cela fonctionne également lorsque les deux valeurs sont égales à 1 !

| A | B | A OU B |
|:---:|:---:|:---:|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

### L'opération NON

L'opération NON permet d'inverser une valeur : 0 devient 1 et 1 devient 0.

| A | NON A |
|:---:|:---:|
| 0 | 1 |
| 1 | 0 |

## Les portes logiques

Nous venons de découvrir trois opérations permettant de manipuler des valeurs booléennes. Mais comment réaliser concrètement ces opérations dans un ordinateur, en particulier dans l'UAL ?

Pour cela, les circuits électroniques utilisent des composants appelés **portes logiques**. Chaque porte réalise une opération logique et possède une ou plusieurs entrées ainsi qu'une sortie.

On retrouve notamment les trois portes correspondant aux opérations que nous venons de voir :

- La porte **ET** (AND).

- La porte **OU** (OR).

- La porte **NON** (NOT).

Chaque porte reçoit des signaux électriques en entrée et produit un signal en sortie correspondant au résultat de l'opération logique.

!!! note "À retenir"

    Une porte logique est un composant électronique qui réalise une opération booléenne. Elle transforme une ou plusieurs valeurs binaires en un résultat binaire.
	
### Représentation des portes logiques

Chaque porte logique possède un symbole graphique normalisé qui permet de la reconnaître facilement dans un schéma de circuit.

Voici les représentations des trois portes que nous venons de découvrir :

![Symboles des portes logiques ET, OU et NON](images/portes-logiques.png)

Sur ces schémas, on retrouve :

- Les **entrées**, situées à gauche du symbole, qui reçoivent les valeurs binaires.

- La **sortie**, située à droite du symbole, qui donne le résultat de l'opération.

Attention à la représentation de la porte NON : le petit cercle situé à sa sortie indique que le signal est inversé.

!!! example "À vous de jouer"

    Pour chaque situation, indiquer quelle porte logique permet de réaliser le comportement demandé.

    1. Une alarme se déclenche si deux détecteurs sont activés simultanément.

    2. Un voyant s'allume si au moins l'un des deux interrupteurs est activé.

    3. Un signal de sortie vaut toujours l'inverse du signal d'entrée.

## Les circuits combinatoires

Une porte logique peut être utilisée seule, mais il est également possible d'en associer plusieurs pour réaliser des opérations plus complexes.

On obtient alors un **circuit combinatoire** : un ensemble de portes logiques reliées entre elles, dont les sorties dépendent uniquement des valeurs présentes sur les entrées.

Prenons l'exemple d'un circuit constitué de très nombreuses portes dans le processeur :

![Exemple de circuit combinatoire](images/circuit-combinatoire.png)

Pour comprendre le fonctionnement d'un tel circuit, il faut suivre les signaux depuis les entrées jusqu'à la sortie. Chaque porte réalise son opération, puis transmet son résultat à la porte suivante. Néanmoins pour préserver votre santé mentale, nous allons nous concentrer sur des circuits plus simples pour le moment.

### Lire un circuit combinatoire

Pour lire un circuit, il faut commencer par repérer ses entrées et sa sortie, puis suivre les connexions entre les différentes portes logiques.

On commence par les portes qui reçoivent directement les valeurs d'entrée. On calcule leur résultat, puis on utilise ce résultat pour alimenter les portes suivantes.

#### Exemple 1 : un circuit avec une seule porte

Considérons un circuit composé d'une porte ET qui reçoit deux entrées A et B.

![Circuit composé d'une porte ET](images/circuit-et.png)

Si A vaut 1 et B vaut 0, la porte ET effectue le calcul suivant :

\(1 \text{ ET } 0 = 0\)

La sortie du circuit vaut donc 0.

!!! example "À vous de jouer"

    On considère le même circuit, mais avec les valeurs suivantes :

    | A | B | Sortie |
    |:---:|:---:|:---:|
    | 1 | 1 | ... |
    | 0 | 0 | ... |
    | 0 | 1 | ... |

    Compléter le tableau.

#### Exemple 2 : un circuit composé de plusieurs portes

Considérons maintenant un circuit composé de deux portes : une porte ET suivie d'une porte OU.

![Circuit composé d'une porte ET suivie d'une porte OU](images/circuit-deux-portes.png)

Ce circuit possède trois entrées : A, B et C.

Pour comprendre son fonctionnement, il faut procéder étape par étape :

1. La première porte effectue l'opération ET entre A et B.

2. Le résultat obtenu est transmis à la deuxième porte.

3. La deuxième porte effectue l'opération OU entre ce résultat et C.

Prenons un exemple avec A = 1, B = 0 et C = 1.

- On fait d'abord la première porte : \(1 \text{ ET } 0 = 0\).

- Puis ensuite on utilise ce résultat pour effectuer la deuxième porte : \(0 \text{ OU } 1 = 1\).

La sortie finale du circuit vaut donc **1**.

On peut également représenter ce fonctionnement avec une **expression booléenne** de la forme :

\(S = (A \text{ ET } B) \text{ OU } C\)

Les parenthèses permettent de comprendre qu'il faut d'abord effectuer l'opération ET, puis utiliser son résultat pour effectuer l'opération OU.

!!! note "Astuce"

    Lorsqu'un circuit possède plusieurs portes, il est souvent utile de nommer les résultats intermédiaires.

    Par exemple, on peut appeler X le résultat de la première porte :

    \(X = A \text{ ET } B\)

    Puis utiliser X pour calculer la sortie :

    \(S = X \text{ OU } C\)
	
	Retenez bien que les formules de la forme S = ... sont appelées des **expressions booléennes**

#### Construire une table de vérité

Jusqu'à présent, nous avons étudié le résultat d'un circuit pour une combinaison précise de valeurs. Mais il est également possible de déterminer son fonctionnement pour toutes les combinaisons possibles des entrées.

Pour cela, on construit une **table de vérité**.

Reprenons notre circuit précédent :

\(S = (A \text{ ET } B) \text{ OU } C\)

On commence par calculer le résultat de la première porte, que l'on note X, puis celui de la deuxième porte.

| A | B | C | X = A ET B | S = X OU C |
|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 | 1 |
| 0 | 1 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 0 | 0 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 1 | 1 |
| 1 | 1 | 1 | 1 | 1 |

On remarque que pour trois entrées, il existe \(2^3 = 8\) combinaisons possibles.

!!! example "À vous de jouer"

    On considère maintenant un circuit dont le fonctionnement est décrit par l'expression suivante :

    \(S = (A \text{ OU } B) \text{ ET } C\)

    1. Combien de portes logiques sont nécessaires pour réaliser ce circuit ?

    2. Quelle opération doit être effectuée en premier ?

    3. Compléter la table de vérité suivante :

    | A | B | C | X = A OU B | S = X ET C |
    |:---:|:---:|:---:|:---:|:---:|
    | 0 | 0 | 0 | ... | ... |
    | 0 | 0 | 1 | ... | ... |
    | 0 | 1 | 0 | ... | ... |
    | 0 | 1 | 1 | ... | ... |
    | 1 | 0 | 0 | ... | ... |
    | 1 | 0 | 1 | ... | ... |
    | 1 | 1 | 0 | ... | ... |
    | 1 | 1 | 1 | ... | ... |

### Passer d'une expression à un circuit

Jusqu'à présent, nous avons appris à lire un circuit pour comprendre son fonctionnement. Mais on peut également faire le chemin inverse : à partir d'une expression booléenne, construire le circuit correspondant.

Prenons l'expression suivante :

\(S = (A \text{ ET } B) \text{ OU } C\)

Pour construire le circuit :

1. On commence par repérer l'opération effectuée en premier : A ET B.

2. On place une porte ET avec A et B en entrée.

3. On relie la sortie de cette porte à une porte OU, qui reçoit également C en entrée.

4. La sortie de la porte OU correspond au résultat final S.

On obtient ainsi un circuit composé de deux portes logiques qui correspond à celui de l'exemple 2 :

![Circuit composé d'une porte ET suivie d'une porte OU](images/circuit-deux-portes.png)

## À retenir

- Un ordinateur manipule des signaux électriques que l'on peut représenter par des valeurs binaires 0 et 1.

- Les opérations booléennes fondamentales sont ET, OU et NON.

- Les portes logiques sont des composants électroniques qui réalisent ces opérations.

- Un circuit combinatoire associe plusieurs portes logiques pour réaliser des opérations plus complexes. Sa sortie dépend uniquement des valeurs présentes sur ses entrées.

- Une table de vérité permet de présenter le résultat d'un circuit pour toutes les combinaisons possibles de ses entrées.

Ces circuits sont notamment utilisés dans l'UAL du processeur pour réaliser les opérations logiques et participer à la réalisation des opérations arithmétiques.