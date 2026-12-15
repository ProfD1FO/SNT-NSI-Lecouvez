# Mini-TP – Le code secret de César

## 1. Découvrir le chiffrement

Jules César aurait utilisé un système de chiffrement dans lequel chaque lettre est remplacée par une autre, située quelques positions plus loin dans l'alphabet.

Avec un décalage de 3 :

| Lettre | A | B | C | D | E | F | ... | X | Y | Z |
|---|---|---|---|---|---|---|---|---|---|---|
| Lettre chiffrée | D | E | F | G | H | I | ... | A | B | C |

**1.** Déchiffrez le message suivant, sachant qu'il a été chiffré avec un décalage de 3 :

`OH FRGH HVW VHFK`

## 2. Programmer le chiffrement

On souhaite maintenant automatiser cette opération avec Python.

**2.** Écrire une fonction `chiffrer(texte, decalage)` qui prend en paramètres un texte composé uniquement de lettres majuscules et un décalage, puis renvoie le texte chiffré.

Exemple :

```python
>>> chiffrer("BONJOUR", 3)
'ERQMRXU'
```

*Indication :* on peut utiliser `ord()` et `chr()` pour obtenir le code d'une lettre et retrouver le caractère correspondant.

**3.** Que se passe-t-il lorsqu'on chiffre la lettre `Z` avec un décalage de 3 ? Modifier la fonction pour que le décalage recommence au début de l'alphabet.

*Indication :* l'opérateur mathématiques modulo (`%`) peut être utile.

## 3. Déchiffrer un message

**4.** Écrire une fonction `dechiffrer(texte, decalage)` qui permet de retrouver le texte original.

**5.** Déchiffrer le message suivant à l'aide de votre fonction en sachant qu'il a été décalé de 3 :

`YHULILHU OH FRGH`

## 4. Défi : casser le code !

Un message a été chiffré avec un décalage inconnu :

`WKH VHFUHW LV XQGHU WKH WDEOH`

**6.** Écrire un programme qui teste automatiquement les 26 décalages possibles et affiche les différents textes obtenus.

Quel est le message original ?
