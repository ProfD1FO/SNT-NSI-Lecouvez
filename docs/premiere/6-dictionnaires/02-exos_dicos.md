# Exercices – Les dictionnaires Python

# Partie 1 – Prise en main

## Exercice 1 – Coordonnées de points

On considère le dictionnaire suivant qui associe à chaque point du plan ses coordonnées sous forme de tuple :

```python
points = {
    "A": (1, 3),
    "B": (-5, 6),
    "C": (2, -8)
}
```

1. Ajouter le point D de coordonnées (-2, 5) au dictionnaire.

2. Quelle instruction permet d'afficher les coordonnées du point B ?

3. Quelle instruction permet d'afficher l'abscisse du point A ?

4. Quelle instruction permet d'afficher l'ordonnée du point D ?

5. Écrire une instruction permettant de modifier les coordonnées du point C pour lui donner les coordonnées (4, 3).

6. On souhaite calculer la distance entre les points A et B. Pour cela, on utilise la formule :

   \[
   AB = \sqrt{(x_B-x_A)^2+(y_B-y_A)^2}
   \]

   Écrire les instructions Python permettant de calculer cette distance à partir du dictionnaire `points`. On utilisera le fait que la racine carrée d'un nombre peut être calculée en l'élevant à la puissance `0.5`.

## Exercice 2 – Gestion d'un inventaire

Un commerçant souhaite gérer son stock de fruits. Pour cela, il utilise un dictionnaire dans lequel les clés sont les noms des fruits et les valeurs les quantités disponibles en kilogrammes.

1. Créer un dictionnaire nommé `inventaire` contenant les informations suivantes :
   - 5 kg de pommes ;
   - 3 kg de poires ;
   - 8 kg de bananes.
2. Le commerçant reçoit de nouveaux produits. Ajouter au dictionnaire :
   - 10 kg de tomates ;
   - 2,5 kg de cerises ;
   - 16 kg d'oranges.

3. Afficher la quantité de poires disponibles.

4. Le commerçant reçoit une nouvelle livraison de 4 kg de pommes. Modifier le dictionnaire pour prendre en compte cette livraison, sans remplacer la quantité déjà présente mais en l'ajoutant directement à celle-ci.

5. Le commerçant souhaite vérifier s'il possède des kiwis en stock. Écrire une instruction permettant de tester si la clé `"kiwis"` est présente dans le dictionnaire.

6. Le commerçant ne vend plus de bananes. Supprimer cette entrée du dictionnaire.

7. Écrire une boucle permettant d'afficher chaque fruit et la quantité correspondante sous la forme :

   ```text
   pommes : 9 kg
   poires : 3 kg
   ...
   ```

## Exercice 3 – Verbes irréguliers anglais

On souhaite créer un petit dictionnaire pour aider à apprendre les verbes irréguliers anglais.

Chaque entrée associera un verbe français à un tuple contenant les trois formes du verbe anglais : base verbale, prétérit et participe passé.

Par exemple :

```python
verbes = {
    "être": ("be", "was/were", "been"),
    "avoir": ("have", "had", "had")
}
```

1. Compléter le dictionnaire `verbes` en ajoutant les verbes suivants :
   - aller : go, went, gone ;
   - faire : do, did, done ;
   - voir : see, saw, seen.

2. Quelle instruction permet d'obtenir le prétérit du verbe « aller » ?

3. Quelle instruction permet d'obtenir le participe passé du verbe « voir » ?

4. Ajouter le verbe « prendre » avec ses trois formes que vous connaissez certainement.

5. Écrire une boucle permettant d'afficher chaque verbe français accompagné de ses trois formes anglaises.

   On souhaite obtenir un affichage de ce type :

   ```text
   être : be / was/were / been
   avoir : have / had / had
   ...
   ```

## Exercice 4 – Résultats d'une compétition

À l'issue d'une compétition sportive, on dispose des résultats suivants :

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

1. Écrire une boucle permettant d'afficher le nom de chaque participant et son score.

2. Écrire une boucle permettant d'afficher uniquement les scores des participants.

3. Écrire une boucle permettant d'afficher le nom des participants ayant obtenu **au moins 15 points**.

4. Écrire une fonction `meilleur_score(scores)` qui prend un dictionnaire en paramètre et renvoie le score le plus élevé.

   Exemple d'exécution :

   ```python
   >>> meilleur_score(scores)
   18
   ```

5. Écrire une fonction `admis(scores)` qui renvoie la liste des participants ayant obtenu au moins 10 points.

   Exemple d'exécution :

   ```python
   >>> admis(scores)
   ['Alice', 'Baptiste', 'Camille', 'Emma']
   ```

6. Écrire une fonction `moyenne(scores)` qui renvoie la moyenne des scores des participants.

   Exemple d'exécution :

   ```python
   >>> moyenne(scores)
   12.833333333333334
   ```

# Partie 2 – Approfondissement

## Exercice 5 – Chiffrement d'un message

En cryptographie, un codage simple consiste à remplacer chaque lettre d'un texte par une autre lettre, toujours la même. On utilise pour cela une table de chiffrement.

Par exemple, avec la table ci-dessous, la lettre A est remplacée par W, la lettre B par B, etc. Ainsi, le mot « RENARD » sera chiffré « UYSWUA ».

On dispose de la table de chiffrement suivante :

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
```

On considère également le message suivant :

```python
message = "BONJOUR SALUT"
```

### Partie A – Chiffrer un message

1. Compléter le programme suivant en remplaçant les pointillés pour obtenir le message chiffré.

   ```python
   message_code = ""
   for lettre in ... :
       if lettre == " ":
           message_code = message_code + " "
       else:
           message_code = message_code + ...
   print(...)
   ```

2. Écrire une fonction `chiffrage(texte, table)` qui prend en paramètres un texte écrit en majuscules et une table de chiffrement, puis renvoie le texte chiffré. On pourra réutiliser le code de la question précédente et l'adapter légèrement.

   Exemple d'exécution :

   ```python
   >>> chiffrage("BONJOUR SALUT", table)
   'BFSZFCU VWNCM'
   ```

3. Tester cette fonction avec un autre message de votre choix.

### Partie B – Déchiffrer un message

Pour déchiffrer un message, il faut construire une nouvelle table dans laquelle les clés et les valeurs sont inversées.

1. Écrire une fonction `inverser(dico)` qui prend en paramètre un dictionnaire et renvoie un nouveau dictionnaire dans lequel les anciennes valeurs deviennent les clés et les anciennes clés deviennent les valeurs.

   Exemple d'exécution :

   ```python
   >>> inverser({"A": "W", "B": "B", "C": "H"})
   {'W': 'A', 'B': 'B', 'H': 'C'}
   ```

2. Tester cette fonction avec la table de chiffrement. Vérifier que la nouvelle table permet bien de retrouver les lettres d'origine.

3. En utilisant les deux fonctions précédentes, déchiffrer le message suivant :

   ```python
   message_code = "HYHQ YVM CS HDQPPUY AY VCBVMQMCMQFS"
   ```

   Quel est le message obtenu ?

## Exercice 6 – Analyse de fréquentation d'un site Internet

Un site Internet enregistre le nombre de visites effectuées par ses utilisateurs au cours d'une journée.

Les données sont stockées dans un dictionnaire dont les clés sont les noms des utilisateurs et les valeurs leur nombre de visites.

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

1. Écrire une fonction `nombre_visites(dico)` qui renvoie le nombre total de visites effectuées par l'ensemble des utilisateurs.

   Exemple d'exécution :

   ```python
   >>> nombre_visites(visites)
   77
   ```

2. Écrire une fonction `utilisateurs_actifs(dico)` qui renvoie la liste des utilisateurs ayant effectué **au moins** 10 visites.

   Exemple d'exécution :

   ```python
   >>> utilisateurs_actifs(visites)
   ['Alice', 'Camille', 'Emma', 'Gabriel']
   ```

3. Écrire une fonction `rechercher(dico, n)` qui renvoie la liste des utilisateurs ayant effectué exactement `n` visites.

   Exemple d'exécution :

   ```python
   >>> rechercher(visites, 12)
   ['Alice', 'Emma']

   >>> rechercher(visites, 13)
   []
   ```

4. Écrire une fonction `utilisateur_max(dico)` qui renvoie le nom de l'utilisateur ayant effectué le plus grand nombre de visites.

   Exemple d'exécution :

   ```python
   >>> utilisateur_max(visites)
   'Camille'
   ```

# Partie 3 – Pour aller plus loin

## Exercice 7 – Construire une table de correspondance

Un établissement souhaite gérer les salles et les capacités d'accueil de ses différentes classes.

On dispose de deux dictionnaires :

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

Le premier associe à chaque salle sa capacité d'accueil. Le second associe à chaque classe la salle dans laquelle elle travaille.

1. Écrire une instruction permettant de connaître la capacité de la salle utilisée par la classe `"1B"`.

2. Écrire une fonction `capacites_classes(classes, salles)` qui construit et renvoie un nouveau dictionnaire associant à chaque classe la capacité d'accueil de sa salle.

   Exemple d'exécution :

   ```python
   >>> capacites_classes(classes, salles)
   {'1A': 24, '1B': 20, '1C': 30, '1D': 28}
   ```

3. Écrire une fonction `classes_salle(classes, salle)` qui renvoie la liste des classes travaillant dans une salle donnée.

   Exemple d'exécution :

   ```python
   >>> classes_salle(classes, "B102")
   ['1A']
   ```

4. Écrire une fonction `salle_max(salles)` qui renvoie le nom de la salle ayant la plus grande capacité d'accueil.

   Exemple d'exécution :

   ```python
   >>> salle_max(salles)
   'B101'
   ```

5. On souhaite désormais obtenir un dictionnaire associant à chaque salle la liste des classes qui y travaillent.

   Écrire une fonction `repartition(classes)` qui renvoie ce nouveau dictionnaire.

   Exemple d'exécution :

   ```python
   >>> repartition(classes)
   {'B102': ['1A'], 'B104': ['1B'], 'B101': ['1C'], 'B103': ['1D']}
   ```