# Exercices 1 : Les flottants

## Exercice 1 : base 2 -> base 10

Pour chacun des flottants en base 2 ci-dessous, donnez sa valeur en **base 10**.

1. $1011,0011_2$

2. $111011,11011_2$

3. $10,111_2$

4. $0,1001_2$

5. $100,1_2$


## Exercice 2 : base 10 -> base 2

**1** Pour chacun des nombres en base 10 ci-dessous, donnez sa valeur en **base 2** avec **8 bits pour la partie décimale** en utilisant la méthode de votre choix.

1. $30,75_{10}$

2. $12,1_{10}$

3. $104,3125_{10}$

4. $3,14_{10}$

5. $61,8125_{10}$


**2** Parmi vos résultats, lesquels correspondent à des représentations exactes ? Lesquels sont des approximations ? Expliquez le problème que peuvent avoir ces approximations en programmation.


## Exercice 3 : Programmer la méthode

Écrire la fonction `en_binaire` qui prend en paramètre un nombre flottant positif ou nul `valeur` et qui renvoie sa représentation binaire sous forme de chaîne de caractères, avec exactement 8 bits après la virgule.

Si la conversion de la partie décimale se termine avant d'avoir obtenu 8 bits, compléter avec des zéros.

Exemple :

```python
>>> en_binaire(17.625)
"10001,10100000"
```

Attention, il faudra découper le travail en deux parties :

- **La partie entière :** vous utiliserez la décomposition en puissances de deux comme dans le chapitre 2. Vous pouvez même vous resservir de la fonction que vous aviez programmée pour l'occasion.

- **La partie décimale :** vous utiliserez la méthode des multiplications par deux successives en veillant à ne pas dépasser 8 multiplications.