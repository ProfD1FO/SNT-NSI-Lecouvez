# Cours - Les dictionnaires Python

Un dictionnaire est une structure de données assez particulière en programmation. Bien qu'il serve, comme les listes ou les tuples, à stocker des données de différents types, son organisation est nettement différente.

## Définition

Un dictionnaire est une structure dans laquelle chaque élément est une paire `(clé, valeur)`. La clé est un identifiant unique dans le dictionnaire et est toujours associée à une valeur. On accède à cette valeur grâce à sa clé.

Contrairement aux listes et aux tuples, les éléments d'un dictionnaire ne sont pas repérés par des indices numériques, mais par des clés. On utilise donc ces clés pour accéder aux valeurs.

En Python, les dictionnaires conservent l'ordre dans lequel les éléments ont été ajoutés. Cependant, cet ordre ne permet pas de les manipuler à l'aide d'indices.

**Quel est l'intérêt de cette structure ?**

Les dictionnaires sont particulièrement utiles lorsque l'on souhaite stocker plusieurs informations associées à des noms précis.

Par exemple, pour représenter les informations d'un élève, on pourrait utiliser une liste :

```python
eleve = ["Alice", "Martin", 15]
```

Mais il faut alors se souvenir que le prénom se trouve à l'indice 0, le nom à l'indice 1 et la note à l'indice 2.

Avec un dictionnaire, les informations sont directement associées à des clés explicites :

```python
eleve = {
    "prenom": "Alice",
    "nom": "Martin",
    "note": 15
}
```

Il devient alors beaucoup plus facile de retrouver une information sans avoir à mémoriser sa position.

## Création et manipulation d'un dictionnaire

### La création

Pour créer un dictionnaire, on utilise les accolades `{}` puis on place les couples `(clé, valeur)` séparés par des virgules.

Chaque couple est composé d'une clé et de la valeur correspondante, séparées par deux-points `:`.

Voici un exemple :

!!! example "A tester"
    Recopiez le code suivant dans Thonny :

    ```python
    notes = {"Flavien": 11, "Renaud": 13, "Nicolas": 18}

    print(type(notes))
    ```

    De combien d'éléments est composé ce dictionnaire ? Vérifiez avec la fonction `len()`.

On peut également créer un dictionnaire vide, que l'on pourra remplir par la suite :

```python
notes = {}
```

### L'accès aux éléments

Pour accéder aux éléments de cette structure, nous allons utiliser les crochets, comme avec les listes. Cependant, puisqu'il n'y a pas d'indices numériques, on utilise directement la clé à la place.

Voici un exemple :

!!! example "A tester"
    Recopiez le code suivant dans Thonny :

    ```python
    notes = {"Flavien": 9, "Renaud": 13, "Nicolas": 17}

    print(notes["Renaud"])
    ```

    Que va afficher le programme suivant ? Comment afficher la note de Nicolas ?

Attention : si la clé demandée n'existe pas dans le dictionnaire, Python renvoie une erreur (`KeyError`).

### Ajouter, modifier et supprimer des éléments

Les dictionnaires sont des structures modifiables : on peut ajouter de nouveaux éléments, modifier les valeurs existantes ou encore supprimer des éléments.

**Ajouter un élément**

Pour ajouter un élément, il suffit d'utiliser une nouvelle clé entre crochets et de lui affecter une valeur.

```python
notes = {"Flavien": 11, "Renaud": 13}

notes["Nicolas"] = 18
```

**Modifier une valeur**

Si la clé existe déjà, l'affectation remplace simplement l'ancienne valeur par la nouvelle.

```python
notes = {"Flavien": 11, "Renaud": 13}

notes["Flavien"] = 15
```

**Supprimer un élément**

Pour supprimer un élément, on utilise l'instruction `del` suivie de la clé de l'élément à supprimer.

```python
notes = {"Flavien": 11, "Renaud": 13, "Nicolas": 18}

del notes["Renaud"]
```

!!! example "A tester"
    Recopiez et exécutez le code suivant :

    ```python
    notes = {"Flavien": 11, "Renaud": 13, "Nicolas": 18}

    notes["Emma"] = 14
    notes["Flavien"] = 16
    del notes["Renaud"]

    print(notes)
    ```

    Combien d'éléments contient finalement le dictionnaire ? Quelles sont les modifications effectuées ?

## Parcourir les éléments d'un dictionnaire

Qui dit structure contenant plusieurs éléments dit également besoin de pouvoir tous les parcourir pour les manipuler.

Pour parcourir un dictionnaire, on utilise une **boucle `for`**. Cependant, comme les éléments des dictionnaires sont des paires `(clé, valeur)`, il faut choisir ce que l'on souhaite parcourir.

### Parcourir les clés du dictionnaire

Par défaut en Python, un parcours de dictionnaire se fait en parcourant les clés avec une boucle `for`.

Voici un exemple :

!!! example "A tester"
    Recopiez et exécutez le code suivant :

    ```python
    notes = {"Flavien": 11, "Renaud": 13, "Nicolas": 18}

    for nom in notes:
        print(nom)
    ```

    Qu'est-ce qui s'affiche ?

Un tel parcours est très utile car avoir la clé suffit à accéder à la valeur. On peut donc manipuler les clés et les valeurs avec ce seul parcours.

En voici un autre exemple :

!!! example "A tester"
    Recopiez et exécutez le code suivant :

    ```python
    notes = {"Flavien": 11, "Renaud": 13, "Nicolas": 18}

    for nom in notes:
        print(nom)
        print(notes[nom])
    ```

    Qu'est-ce qui est affiché ?

Ici, le fait d'afficher `notes[nom]` à chaque tour permet également d'afficher la valeur associée à la clé parcourue.

### Parcourir les valeurs du dictionnaire

Il est également possible de parcourir uniquement les valeurs du dictionnaire. Pour cela, on utilise la méthode `.values()`.

Cette méthode permet d'obtenir une vue contenant les valeurs du dictionnaire, que l'on peut ensuite parcourir avec une boucle `for`.

Voici un exemple :

!!! example "A tester"
    Recopiez et exécutez le code suivant :

    ```python
    notes = {"Flavien": 11, "Renaud": 13, "Nicolas": 18}

    for note in notes.values():
        print(note)
    ```

    Qu'est-ce qui est affiché ?

### Parcourir les clés et les valeurs en même temps

Enfin, il est possible de parcourir simultanément les clés et les valeurs du dictionnaire.

Pour cela, on utilise la méthode `.items()` qui permet d'obtenir une vue contenant les couples `(clé, valeur)`.

Voici un exemple :

!!! example "A tester"
    Recopiez et exécutez le code suivant :

    ```python
    notes = {"Flavien": 11, "Renaud": 13, "Nicolas": 18}

    for nom, note in notes.items():
        print(nom)
        print(note)
    ```

    Qu'est-ce qui est affiché ?

**Remarque :** c'est la première fois que vous voyez deux variables dans une boucle `for`. C'est tout à fait possible en Python lorsque la séquence parcourue contient des paires d'éléments. Chaque variable récupère alors l'un des deux éléments de la paire.

## Bilan : les principales instructions

Voici un tableau récapitulatif des principales instructions permettant de créer et manipuler un dictionnaire. Gardez le sous la main si jamais vous avez des doutes.

| Instruction | Rôle | Exemple en Python |
|---|---|---|
| `{}` | Créer un dictionnaire vide. | `d = {}` |
| `{cle: valeur}` | Créer un dictionnaire avec des éléments. | `d = {"A": 12, "B": 8}` |
| `dict()` | Créer un dictionnaire vide. | `d = dict()` |
| `len(d)` | Obtenir le nombre d'éléments du dictionnaire. | `len(d)` |
| `d[cle]` | Accéder à la valeur associée à une clé. | `d["A"]` |
| `d[cle] = valeur` | Ajouter un élément ou modifier sa valeur. | `d["C"] = 15` |
| `del d[cle]` | Supprimer un élément. | `del d["A"]` |
| `d.keys()` | Obtenir une vue contenant les clés. | `d.keys()` |
| `d.values()` | Obtenir une vue contenant les valeurs. | `d.values()` |
| `d.items()` | Obtenir une vue contenant les couples clé/valeur. | `d.items()` |
| `cle in d` | Vérifier si une clé existe dans le dictionnaire. | `"A" in d` |
| `valeur in d.values()` | Vérifier si une valeur existe dans le dictionnaire. | `12 in d.values()` |

**Remarque :** les méthodes `keys()`, `values()` et `items()` ne créent pas de nouvelles listes. Elles permettent d'accéder à différentes vues du dictionnaire, que l'on peut notamment parcourir avec une boucle `for`.

## Mini-exercice

Voici une fonction tout à fait mystérieuse :

```python
def mystere(dico):
    res = []
    for cle in dico:
        if dico[cle] >= 10:
            res.append(cle)
    return res
```

Devinez ce qu'elle renvoie **sans la tester** lors de l'appel à :

```python
mystere({"Verso": 14, "Maëlle": 8, "Lune": 10})
```

Testez-la après avoir noté votre résultat sur une feuille et comparez pour vérifier que vous avez bien compris le fonctionnement du parcours d'un dictionnaire.





