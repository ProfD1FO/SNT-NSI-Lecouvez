# Exercices 2 : Les caractères

## Exercice 1 – Encoder un message en ASCII

**1.** Choisissez un mot de votre choix (sans accent ni caractère spécial).

**2.** À l'aide de la table ASCII fournie, retrouvez le code décimal de chacun de ses caractères.

![](images/ascii.png)

**3.** Convertissez chaque code décimal en binaire sur **8 bits**.

**4.** Donnez donc le message complet en binaire

## Exercice 2 – Décoder un texte en ISO-8859-1

On a enregistré le message suivant en utilisant l'encodage ISO-8859-1.

**Message à décoder :**

```text
01001100 01100101 00100000 01100011 01100001 01100110 11101001
00100000 01100101 01110011 01110100 00100000 01100100 11101001
01101010 11100000 00100000 01100110 01100101 01110010 01101101
11101001 00101110
```

**1.** Combien de caractères contient le message ?

**2.** Décodez le message en utilisant la table ISO-8859-1 fournie.

![](images/iso.png)

**3.** Quels caractères du message ne peuvent pas être représentés en ASCII ?

## Exercice 3 – Choisir un encodage

Un développeur souhaite créer une application de messagerie. Les utilisateurs doivent pouvoir échanger des messages contenant des caractères variés.

Il hésite entre trois encodages : ASCII, ISO-8859-1 et UTF-8.

Pour l'aider, on lui fournit les informations suivantes :

- Le message `Bonjour` nécessite 7 octets avec les trois encodages.

- Le message `Café` ne peut pas être représenté en ASCII. Il nécessite 4 octets en ISO-8859-1 et 5 octets en UTF-8.

- Le message `Bonjour €` ne peut pas être entièrement représenté en ASCII ni en ISO-8859-1. Il nécessite 10 octets en UTF-8.

**1.** Le développeur souhaite d'abord proposer une version très simple de son application, destinée uniquement à échanger des messages sans accents ni caractères particuliers. Quel encodage pourrait-il choisir ?

**2.** Il souhaite ensuite permettre aux utilisateurs d'écrire des messages en français, avec des accents. Quel encodage pourrait alors convenir ? Justifiez.

**3.** Enfin, il souhaite permettre l'utilisation de n'importe quel symbole possible. Quel encodage doit-il privilégier ?

**4.** En observant les exemples, expliquez pourquoi UTF-8 n'utilise pas toujours le même nombre d'octets pour représenter un caractère.


## Exercice 4 – Manipuler les caractères en Python

En Python, la fonction `ord()` permet d'obtenir le code numérique associé à un caractère. À l'inverse, la fonction `chr()` permet de retrouver un caractère à partir de son code.

```python
>>> ord("A")
65

>>> chr(65)
'A'
```

**1.** Tester les instructions suivantes et noter les résultats obtenus :

```python
ord("B")
ord("a")
ord("Z")
chr(66)
chr(233)
```

**2.** Écrire une fonction `codes_ascii(mot)` qui prend en paramètre un mot composé uniquement de caractères ASCII et renvoie la liste des codes numériques de ses caractères.

Exemple :

```python
>>> codes_ascii("BONJOUR")
[66, 79, 78, 74, 79, 85, 82]
```

**3.** Écrire une fonction `texte(codes)` qui prend en paramètre une liste de codes numériques et reconstitue le texte correspondant à l'aide de `chr()`.

Exemple :

```python
>>> texte([66, 79, 78, 74, 79, 85, 82])
'BONJOUR'
```

**4.** Tester les instructions `ord("é")` et `ord("😀")`. Que remarque-t-on ? Que peut-on en déduire sur le nombre de bits nécessaires pour les représenter ?
