# Révisions Python – Fonctions, boucles et listes

**Travail facultatif pendant les vacances – Première NSI**

Cette fiche a pour objectif de vous permettre de reprendre les bases de Python et de vous entraîner à écrire des programmes.

Il n'est pas nécessaire de tout réussir du premier coup. Prenez le temps de chercher, de tester vos programmes et de comprendre vos erreurs.

**Conseil :** essayez de réfléchir au résultat attendu avant d'exécuter votre programme.

---

## Quelques rappels

### Les fonctions

Une fonction permet de regrouper des instructions afin de réaliser une tâche précise.

```python
def carre(n):
    resultat = n * n
    return resultat
```

On peut ensuite appeler cette fonction :

```python
x = carre(5)
print(x)  # Affiche 25
```

**Attention :** une fonction doit renvoyer son résultat avec `return`. On évite d'utiliser `print()` à l'intérieur d'une fonction.

### Les boucles

Une boucle `for` permet de répéter des instructions un nombre déterminé de fois ou de parcourir une séquence.

```python
for i in range(5):
    print(i)
```

Une boucle `while` répète des instructions tant qu'une condition est vérifiée.

```python
n = 0
while n < 5:
    print(n)
    n = n + 1
```

### Les listes

Une liste permet de stocker plusieurs valeurs.

```python
notes = [12, 8, 15, 17]
```

Quelques opérations utiles :

```python
notes[0]       # Première valeur : 12
notes[2]       # Troisième valeur : 15
len(notes)     # Nombre d'éléments : 4
notes.append(14)  # Ajoute 14 à la fin
notes.pop()       # Supprime le dernier élément
```

---

## Exercice 1 – Premières fonctions

On souhaite écrire quelques fonctions permettant de réaliser des calculs simples.

**1.** Écrire une fonction `double(n)` qui prend un nombre en paramètre et renvoie son double.

Tester la fonction avec les valeurs 4, 12 et 25.

**2.** Écrire une fonction `est_pair(n)` qui renvoie `True` si le nombre donné est pair et `False` sinon.

Tester la fonction avec les valeurs 7, 12 et 0.

**3.** Écrire une fonction `prix_reduit(prix, reduction)` qui prend en paramètres un prix et un pourcentage de réduction, puis renvoie le prix après réduction.

Par exemple, une réduction de 20 % sur un article à 50 € doit donner un prix de 40 €.

**4.** On considère la fonction suivante :

```python
def mystere(a, b):
    resultat = a
    for i in range(b):
        resultat = resultat + a
    return resultat
```

- Que renvoie `mystere(3, 4)` ?
- Quel calcul cette fonction réalise-t-elle ?
- Pourquoi utilise-t-on ici une boucle ?

---

## Exercice 2 – Les boucles

On souhaite maintenant utiliser des boucles pour effectuer des calculs.

**1.** Écrire une fonction `somme_entiers(n)` qui renvoie la somme des entiers de 1 à `n`.

Par exemple, `somme_entiers(5)` doit renvoyer 15, car :

\(1+2+3+4+5=15\)

**2.** Écrire une fonction `compte_multiples(n)` qui compte et renvoie le nombre de multiples de 3 compris entre 1 et `n` (inclus).

Par exemple, `compte_multiples(10)` doit renvoyer 3, car les multiples de 3 sont 3, 6 et 9.

**3.** On considère le programme suivant :

```python
def mystere(n):
    resultat = 1
    while n > 0:
        resultat = resultat * 2
        n = n - 1
    return resultat
```

- Que renvoie `mystere(3)` ?
- Que renvoie `mystere(5)` ?
- Quel calcul cette fonction réalise-t-elle ?

**4.** Modifier cette fonction pour qu'elle renvoie le résultat obtenu en multipliant 2 par lui-même `n` fois, puis en ajoutant 1 au résultat.

Par exemple, pour `n = 3`, la fonction doit renvoyer 9.

---

## Exercice 3 – Manipuler des listes

On dispose d'une liste contenant les températures relevées pendant plusieurs jours :

```python
temperatures = [18, 21, 19, 23, 17, 20, 22]
```

**1.** Sans exécuter le programme, donner :

- La valeur de `temperatures[0]`.
- La valeur de `temperatures[3]`.
- Le résultat de `len(temperatures)`.

**2.** Écrire une fonction `somme(liste)` qui renvoie la somme de toutes les valeurs d'une liste.

On pourra utiliser une boucle `for`.

**3.** Écrire une fonction `moyenne(liste)` qui renvoie la moyenne des valeurs d'une liste.

On pourra réutiliser la fonction précédente.

**4.** Écrire une fonction `compte_superieur(liste, seuil)` qui renvoie le nombre de valeurs strictement supérieures au seuil donné.

Par exemple, avec la liste des températures et un seuil de 20, la fonction doit renvoyer 3.

**5.** On souhaite ajouter une nouvelle température de 24 °C à la liste.

- Quelle instruction permet de réaliser cette opération ?
- Quelle est alors la longueur de la liste ?

**6.** On souhaite supprimer la dernière température enregistrée.

- Quelle instruction permet de réaliser cette opération ?
- Quelle est alors la longueur de la liste ?

---

## Exercice 4 – Bilan des résultats d'une classe

On dispose d'une liste contenant les notes obtenues par plusieurs élèves lors d'une évaluation :

```python
notes = [12, 8, 15, 9, 17, 14, 6, 11, 13, 10]
```

On souhaite écrire plusieurs fonctions pour analyser ces résultats.

**1.** Écrire une fonction `nombre_eleves(notes)` qui renvoie le nombre d'élèves de la classe.

**2.** Écrire une fonction `nombre_admis(notes)` qui renvoie le nombre d'élèves ayant obtenu une note supérieure ou égale à 10.

**3.** Écrire une fonction `meilleure_note(notes)` qui renvoie la meilleure note de la liste.

*Attention : vous ne devez pas utiliser la fonction Python `max()`. Utilisez une boucle pour parcourir la liste.*

**4.** Écrire une fonction `moyenne_classe(notes)` qui renvoie la moyenne des notes de la classe.

Vous pouvez réutiliser une fonction écrite précédemment.

**5.** Un nouvel élève vient de passer l'évaluation et obtient la note de 16.

Ajouter cette note à la liste, puis appeler à nouveau les fonctions précédentes pour observer les changements.

**6.** On souhaite finalement créer une nouvelle liste contenant uniquement les notes supérieures ou égales à 10.

Écrire une fonction `liste_admis(notes)` qui prend la liste des notes en paramètre et renvoie une nouvelle liste contenant uniquement les notes des élèves admis.

*Indication : créez une liste vide, puis parcourez la liste initiale. Vous pourrez utiliser `append()` pour ajouter les notes qui conviennent.*

---

## Bonus – Une petite énigme

On considère la fonction suivante :

```python
def mystere(liste):
    resultat = []
    for valeur in liste:
        if valeur % 2 == 0:
            resultat.append(valeur)
    return resultat
```

**1.** Que renvoie `mystere([3, 8, 5, 12, 7, 6])` ?

**2.** Expliquer en quelques phrases le fonctionnement de cette fonction.

**3.** Modifier la fonction pour qu'elle renvoie uniquement les nombres impairs de la liste.

**4.** Modifier une nouvelle fois la fonction pour qu'elle renvoie les nombres strictement supérieurs à 10.

---

**À retenir :** l'objectif de ces exercices est de retrouver les automatismes. N'hésitez pas à reprendre vos anciens cours et à tester vos programmes plusieurs fois. L'important est de comprendre ce que vous écrivez :D !