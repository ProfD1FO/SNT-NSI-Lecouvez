# Cours 1 : Les flottants et leur représentation

Depuis le début de l'année, nous parlons d'un type en Python appelé « flottant » et vous savez qu'il représente les nombres à virgule.

Cependant, nous n'avons encore jamais vu pourquoi ce type était appelé ainsi. Cela interroge car, en mathématiques, les nombres à virgule sont généralement appelés « nombres décimaux » et l'ensemble des nombres auquel ils appartiennent est celui des « nombres réels ».

Le plus simple aurait donc été de trouver une représentation binaire fonctionnelle pour tous les réels qui existent. Mais cela n'est pas possible pour une raison précise : la mémoire d'une machine est finie alors que l'ensemble des nombres réels est infini.

On a donc décidé de représenter un sous-ensemble des nombres réels à l'aide d'une représentation appelée « flottants ». Cependant, cette représentation comporte des limites importantes.

!!! example "À tester"

    Dans la console Python, écrivez le calcul suivant :

    ```python
    >>> 0.1 + 0.2
    ```

    Que constatez-vous ?

Cette erreur est un cas d'école des problèmes liés à la représentation des flottants. Vous serez normalement en mesure de la comprendre à la fin de ce cours.

## Les flottants en binaire

En binaire, il est assez facile de représenter un nombre à virgule en le découpant en deux parties :

- La partie entière, à gauche de la virgule, avec les puissances positives ou nulles de 2.

- La partie décimale, à droite de la virgule, avec les puissances négatives de 2.

Par exemple : $110,0101_2$ est un nombre à virgule écrit en binaire.

## Passer de la base 2 à la base 10 pour les flottants

Entrons maintenant dans le vif du sujet : comment passer de la base 2 à la base 10 pour les nombres à virgule ?

Nous allons nous resservir de la même méthode que vous avez vue dans le chapitre 2 : la décomposition en puissances.

### Exemple

En base 10, le nombre $24,135_{10}$ se décompose de la façon suivante :

$$
\begin{aligned}
24,135_{10} ={}& 2 \times 10^1 + 4 \times 10^0 \\
&+ 1 \times 10^{-1} + 3 \times 10^{-2} + 5 \times 10^{-3}
\end{aligned}
$$

En base 2, c'est la même chose. Si on prend le nombre $110,0101_2$ de la partie précédente, on a :

$$
\begin{aligned}
110,0101_2 ={}& 1 \times 2^2 + 1 \times 2^1 + 0 \times 2^0 \\
&+ 0 \times 2^{-1} + 1 \times 2^{-2} \\
&+ 0 \times 2^{-3} + 1 \times 2^{-4}
\end{aligned}
$$

$$
110,0101_2 = 4 + 2 + 0,25 + 0,0625
$$

$$
110,0101_2 = 6,3125_{10}
$$

!!! example "À tester"

    Quelle est la valeur en base 10 du nombre suivant : $10110,10011_2$ ?

## Passer de la base 10 à la base 2 pour les flottants

Maintenant, place à la partie difficile : passer d'un nombre à virgule en base 10 à un nombre en binaire.

Comme pour les entiers, deux méthodes s'offrent à nous.

### Décomposition en puissances de 2

Vous la connaissez bien maintenant : lorsque l'on maîtrise les puissances de 2, il est possible de décomposer facilement un nombre à l'aide de celles-ci.

Cependant, nous devons maintenant ajouter une difficulté : les puissances de 2 négatives sont bien plus difficiles à manipuler dans des calculs sans faire d'erreurs.

Essayons néanmoins cette méthode sur un exemple.

### Exemple

Cherchons la représentation binaire du nombre $17,625_{10}$.

#### Étape 1 : partie entière

La première partie est facile : on convertit la partie à gauche de la virgule, qui est un nombre entier. Vous savez déjà comment convertir un entier en binaire, donc pas de problème :

$$
17_{10} = 16 + 1
$$

$$
17_{10} = 2^4 + 2^0
$$

$$
17_{10} = 10001_2
$$

#### Étape 2 : partie décimale

Maintenant, pour la partie décimale, il faut décomposer $0,625$ en puissances de 2. C'est déjà un peu plus difficile.

Ici, on a :

$$
0,625 = 0,5 + 0,125
$$

$$
0,625 = 2^{-1} + 2^{-3}
$$

$$
0,625_{10} = 0,101_2
$$

Mais cette étape a nécessité deux choses : savoir que $0,5 = 2^{-1}$ et que $0,125 = 2^{-3}$. En plus de cela, il faut bien maîtriser les calculs avec les puissances pour ne pas se tromper.

#### Étape 3 : fusionner

Une fois les deux parties terminées, il suffit de fusionner les deux résultats trouvés : la partie entière et la partie décimale.

On obtient :

$$
17,625_{10} = 10001,101_2
$$

Mais encore une fois, manipuler des puissances de 2 négatives peut vite devenir difficile (par exemple, $2^{-5} = 0,03125$). Imaginez des calculs avec des valeurs pareilles à manipuler de tête !

On a donc besoin d'une autre méthode pour réaliser l'étape 2.

### Multiplications par 2 successives

Essayons avec une autre méthode appelée « multiplications par 2 successives », qui va permettre de convertir la partie décimale sans avoir à manipuler directement les puissances négatives de 2.

Le principe est simple :

1. On multiplie la partie décimale par 2.
2. La partie entière du résultat correspond au prochain chiffre binaire.
3. On conserve uniquement la nouvelle partie décimale du résultat pour recommencer.
4. On répète l'opération jusqu'à obtenir une partie décimale égale à 0 ou jusqu'à atteindre le nombre de bits souhaité.

### Exemple

Cherchons la représentation binaire du nombre $23,5625_{10}$.

#### Étape 1 : partie entière

La première partie est la même qu'avant : on convertit la partie à gauche de la virgule, qui est un nombre entier.

$$
23_{10} = 16 + 4 + 2 + 1
$$

$$
23_{10} = 2^4 + 2^2 + 2^1 + 2^0
$$

$$
23_{10} = 10111_2
$$

D'ailleurs, vous pouvez décider d'utiliser la méthode des divisions par 2 successives du chapitre 2 pour cette étape si vous le souhaitez.

#### Étape 2 : partie décimale

Il faut maintenant convertir $0,5625$ en binaire.

On applique la méthode des multiplications par 2 successives :

| Calcul | Chiffre binaire obtenu | Nouvelle partie décimale |
|---|---|---|
| $0,5625 \times 2 = 1,125$ | 1 | 0,125 |
| $0,125 \times 2 = 0,25$ | 0 | 0,25 |
| $0,25 \times 2 = 0,5$ | 0 | 0,5 |
| $0,5 \times 2 = 1,0$ | 1 | 0 |

À chaque ligne, on récupère la partie entière du résultat comme prochain chiffre binaire, puis on recommence avec la partie décimale restante.

On obtient donc les chiffres binaires suivants : $1001_2$.

Ainsi :

$$
0,5625_{10} = 0,1001_2
$$

#### Étape 3 : fusionner

Il suffit maintenant de fusionner les deux parties :

$$
23,5625_{10} = 10111,1001_2
$$

### Attention : une méthode qui ne s'arrête pas toujours !

Il existe cependant un problème : contrairement à notre exemple précédent, certaines conversions ne donnent jamais une partie décimale égale à 0.

Prenons par exemple le nombre $0,1_{10}$ :

| Calcul | Chiffre binaire obtenu | Nouvelle partie décimale |
|---|---|---|
| $0,1 \times 2 = 0,2$ | 0 | 0,2 |
| $0,2 \times 2 = 0,4$ | 0 | 0,4 |
| $0,4 \times 2 = 0,8$ | 0 | 0,8 |
| $0,8 \times 2 = 1,6$ | 1 | 0,6 |
| $0,6 \times 2 = 1,2$ | 1 | 0,2 |
| $0,2 \times 2 = 0,4$ | 0 | 0,4 |
| $0,4 \times 2 = 0,8$ | 0 | 0,8 |

On constate que les mêmes calculs recommencent : la suite des chiffres binaires va donc se répéter indéfiniment !

Dans ce cas, la méthode ne permet pas d'obtenir une représentation binaire finie.

**Que faire alors ?**

On décide à l'avance du nombre de bits que l'on souhaite obtenir pour la partie décimale (après la virgule).

Par exemple, si on décide de conserver uniquement 8 bits après la virgule, on arrête les multiplications après avoir obtenu ces 8 chiffres, même si la partie décimale n'est pas égale à 0. en revanche si elle est égale à 0 après par exemple 5 multiplications, on complète avec trois 0 à la fin (tout à droite).

On obtient alors une représentation approchée du nombre initial. C'est ce qui explique les erreurs dans les calculs liés aux flottants : 0,1 + 0,2 est différent de 0,3 en Python car on ne peut pas représenter précisément ces deux valeurs en machine. On s'en rapproche donc le plus possible mais on reste forcément imprécis.

**À retenir :**

- Si la partie décimale devient égale à 0, la conversion est terminée : on a obtenu une représentation exacte.
- Si la partie décimale ne devient jamais égale à 0, on arrête après avoir obtenu le nombre de bits décidé à l'avance.
- Dans ce deuxième cas, la représentation obtenue est une approximation du nombre initial et peut engendrer des erreurs dans les calculs en programmation.

## Conclusion

Nous avons vu qu'il était possible de représenter des nombres à virgule en binaire, mais que cette représentation pouvait parfois être approximative.

En effet, certains nombres décimaux ne possèdent pas de représentation binaire finie. Il faut alors limiter le nombre de bits utilisés pour les représenter, ce qui entraîne une perte de précision.

C'est notamment ce qui explique le résultat surprenant observé au début du cours avec le calcul `0.1 + 0.2` : les nombres `0.1` et `0.2` ne sont pas représentés exactement en mémoire, et leur addition produit donc un résultat légèrement différent de `0.3`.



