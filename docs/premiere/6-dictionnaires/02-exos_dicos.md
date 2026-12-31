# Exercices – Les dictionnaires Python

## Partie 1 – Manipuler des dictionnaires

### Exercice 1 – Coordonnées de points

On utilise un dictionnaire pour associer à chaque point ses coordonnées :

```python
points = {
    "A": (1, 3),
    "B": (-5, 6),
    "C": (2, -8)
}
```

**1 ** Ajouter le point `"D"` de coordonnées `(-2, 5)`.

**2 ** Afficher les coordonnées du point `"B"`.

**3 ** Afficher l'abscisse du point `"A"`.

**4 ** Afficher l'ordonnée du point `"D"`.

**5 ** Modifier les coordonnées du point `"C"` pour lui attribuer les coordonnées `(4, 3)`.

**6 ** Calculer la distance entre les points A et B. On rappelle que :

\(AB = \sqrt{(x_B-x_A)^2+(y_B-y_A)^2}\)

On pourra utiliser l'opérateur `**0.5` pour calculer une racine carrée.

### Exercice 2 – Gestion d'un inventaire

On souhaite gérer les quantités de fruits disponibles dans un magasin à l'aide d'un dictionnaire.

**1 ** Créer un dictionnaire `inventaire` contenant les fruits suivants :

- 5 kg de pommes ;
- 3 kg de poires ;
- 8 kg de bananes.

**2 ** Ajouter les fruits suivants à l'inventaire :

- 10 kg de tomates ;
- 2,5 kg de cerises ;
- 16 kg d'oranges.

**3 ** Afficher la quantité de poires disponibles.

**4 ** Ajouter 4 kg de pommes à la quantité déjà présente dans l'inventaire.

**5 ** Vérifier si des kiwis sont présents dans l'inventaire.

**6 ** Supprimer les bananes de l'inventaire.

**7 ** Parcourir le dictionnaire pour afficher le nom de chaque fruit et sa quantité, sous la forme :

```text
pommes : 9 kg
poires : 3 kg
...
```

### Exercice 3 – Verbes irréguliers

On souhaite créer un dictionnaire permettant de retrouver les formes anglaises de quelques verbes irréguliers.

Chaque clé est un verbe français et chaque valeur est un tuple contenant les trois formes anglaises : infinitif, prétérit et participe passé.

```python
verbes = {
    "être": ("be", "was/were", "been"),
    "avoir": ("have", "had", "had")
}
```

**1 ** Ajouter les verbes suivants au dictionnaire :

- aller : `("go", "went", "gone")` ;
- faire : `("do", "did", "done")` ;
- voir : `("see", "saw", "seen")`.

**2 ** Afficher le prétérit du verbe `"aller"`.

**3 ** Afficher le participe passé du verbe `"voir"`.

**4 ** Ajouter le verbe `"prendre"` et ses trois formes anglaises : `("take", "took", "taken")`.

**5 ** Parcourir le dictionnaire pour afficher chaque verbe français suivi de ses trois formes anglaises.

### Exercice 4 – Résultats d'une compétition

On dispose d'un dictionnaire contenant les scores obtenus par plusieurs participants à une compétition :

```python
scores = {
    "Alice": 18,
    "Baptiste": 12,
    "Camille": 16,
    "David": 9,
    "Emma": 15,
    "Florian": 7
}
```

**1 ** Parcourir le dictionnaire pour afficher le nom de chaque participant et son score.

**2 ** Parcourir le dictionnaire pour afficher uniquement les scores.

**3 ** Afficher le nom des participants ayant obtenu un score supérieur ou égal à 15.

**4 ** Écrire une fonction `meilleur_score(scores)` qui prend un dictionnaire en paramètre et renvoie le meilleur score obtenu.

Exemple :

```python
>>> meilleur_score(scores)
18
```

**5 ** Écrire une fonction `admis(scores)` qui renvoie la liste des participants ayant obtenu un score supérieur ou égal à 10.

Exemple :

```python
>>> admis(scores)
['Alice', 'Baptiste', 'Camille', 'Emma']
```

**6 ** Écrire une fonction `moyenne(scores)` qui renvoie la moyenne des scores.

Exemple :

```python
>>> moyenne(scores)
12.833333333333334
```

## Partie 2 – Aller plus loin

### Exercice 5 – Chiffrement

On souhaite chiffrer un message en remplaçant chaque lettre par une autre lettre, à l'aide d'un dictionnaire de correspondance.

```python
table = {
    'A': 'W', 'B': 'B', 'C': 'H', 'D': 'A',
    'E': 'Y', 'F': 'P', 'G': 'O', 'H': 'D',
    'I': 'Q', 'J': 'Z', 'K': 'X', 'L': 'N',
    'M': 'T', 'N': 'S', 'O': 'F', 'P': 'L',
    'Q': 'R', 'R': 'U', 'S': 'V', 'T': 'M',
    'U': 'C', 'V': 'E', 'W': 'K', 'X': 'J',
    'Y': 'G', 'Z': 'I'
}

message = "BONJOUR SALUT"
```

**1 ** Compléter un programme permettant de chiffrer le message en remplaçant chaque lettre par sa correspondance dans le dictionnaire `table`. Les espaces doivent être conservés.

**2 ** Écrire une fonction `chiffrage(texte, table)` qui prend un texte et un dictionnaire de correspondance en paramètres et renvoie le texte chiffré.

Exemple :

```python
>>> chiffrage("BONJOUR SALUT", table)
'BFSZFCU VWNCM'
```

**3 ** Écrire une fonction `inverser(dico)` qui prend un dictionnaire en paramètre et renvoie un nouveau dictionnaire dans lequel les clés et les valeurs sont échangées.

Exemple :

```python
>>> inverser({'A': 'W', 'B': 'B', 'C': 'H'})
{'W': 'A', 'B': 'B', 'H': 'C'}
```

**4 ** Utiliser cette fonction pour créer le dictionnaire permettant de déchiffrer un message.

**5 ** Déchiffrer le message suivant à l'aide du dictionnaire obtenu :

```python
message_code = "HYHQ YVM CS HDQPPUY AY VCBVMQMCMQFS"
```

### Exercice 6 – Analyse de visites

Un site web conserve le nombre de visites effectuées par chacun de ses utilisateurs. On dispose du dictionnaire suivant :

```python
visites = {
    "Alice": 12,
    "Baptiste": 4,
    "Camille": 21,
    "David": 7,
    "Emma": 12,
    "Florian": 3,
    "Gabriel": 18
}
```

**1 ** Écrire une fonction `nombre_visites(dico)` qui renvoie le nombre total de visites effectuées par tous les utilisateurs.

Exemple :

```python
>>> nombre_visites(visites)
77
```

**2 ** Écrire une fonction `utilisateurs_actifs(dico)` qui renvoie la liste des utilisateurs ayant effectué au moins 10 visites.

Exemple :

```python
>>> utilisateurs_actifs(visites)
['Alice', 'Camille', 'Emma', 'Gabriel']
```

**3 ** Écrire une fonction `rechercher(dico, n)` qui renvoie la liste des utilisateurs ayant effectué exactement `n` visites.

Exemples :

```python
>>> rechercher(visites, 12)
['Alice', 'Emma']

>>> rechercher(visites, 13)
[]
```

**4 ** Écrire une fonction `utilisateur_max(dico)` qui renvoie le nom de l'utilisateur ayant effectué le plus de visites.

Exemple :

```python
>>> utilisateur_max(visites)
'Camille'
```

## Partie 3 – Pour aller encore plus loin

### Exercice 7 – Gestion des salles

Un établissement scolaire souhaite associer chaque salle à sa capacité d'accueil et chaque classe à sa salle.

On dispose des deux dictionnaires suivants :

```python
salles = {
    "B101": 30,
    "B102": 24,
    "B103": 28,
    "B104": 20
}

classes = {
    "1A": "B102",
    "1B": "B104",
    "1C": "B101",
    "1D": "B103"
}
```

**1 ** Afficher la capacité de la salle dans laquelle se trouve la classe `"1B"`.

**2 ** Écrire une fonction `capacites_classes(classes, salles)` qui renvoie un dictionnaire associant à chaque classe la capacité d'accueil de sa salle.

Exemple :

```python
>>> capacites_classes(classes, salles)
{'1A': 24, '1B': 20, '1C': 30, '1D': 28}
```

**3 ** Écrire une fonction `classes_salle(classes, salle)` qui renvoie la liste des classes se trouvant dans la salle indiquée.

Exemple :

```python
>>> classes_salle(classes, "B102")
['1A']
```

**4 ** Écrire une fonction `salle_max(salles)` qui renvoie le nom de la salle ayant la plus grande capacité d'accueil.

Exemple :

```python
>>> salle_max(salles)
'B101'
```

**5 ** Écrire une fonction `repartition(classes)` qui renvoie un dictionnaire associant à chaque salle la liste des classes qui s'y trouvent.

Exemple :

```python
>>> repartition(classes)
{'B102': ['1A'], 'B104': ['1B'], 'B101': ['1C'], 'B103': ['1D']}
```