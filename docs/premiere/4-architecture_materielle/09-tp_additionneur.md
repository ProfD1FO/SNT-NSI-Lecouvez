# TP bonus – Les additionneurs

Pour construire et simuler le fonctionnement de circuits logiques, nous utiliserons un simulateur appelé Logisim. Une version en ligne est disponible à l'adresse suivante : https://circuitverse.org/simulator.

## 1. Prise en main du logiciel

**1.** Pour prendre en main le logiciel, réaliser le circuit logique de l'exercice 2 et le tester avec différentes valeurs d'entrée.

## 2. Le demi-additionneur

**2.** Écrire la table de vérité de l'addition de deux bits A et B. Les sorties seront notées S1 pour le résultat et R1 pour la retenue.

**3.** En déduire le circuit logique correspondant et vérifier son fonctionnement avec le logiciel. (on pourra se renseigner sur le fonctionnement de la porte logique nommée "XOR" pour se faciliter la tâche)

Ce circuit s'appelle un **demi-additionneur**. Il permet d'additionner deux bits, mais ne tient pas compte d'une éventuelle retenue en entrée.

## 3. L'additionneur complet

Un additionneur complet possède trois entrées et deux sorties :

- Les deux bits à additionner A et B.

- La retenue en entrée C.

- La retenue en sortie R2 et le résultat S2.

**4.** Compléter la table de vérité de l'addition complète. On ajoutera deux colonnes intermédiaires correspondant aux résultats S1 et R1 du demi-additionneur, avant les colonnes de S2 et R2.

| A | B | C | (S1) | (R1) | S2 | R2 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | ... | ... | ... | ... |
| 0 | 0 | 1 | ... | ... | ... | ... |
| 0 | 1 | 0 | ... | ... | ... | ... |
| 0 | 1 | 1 | ... | ... | ... | ... |
| 1 | 0 | 0 | ... | ... | ... | ... |
| 1 | 0 | 1 | ... | ... | ... | ... |
| 1 | 1 | 0 | ... | ... | ... | ... |
| 1 | 1 | 1 | ... | ... | ... | ... |

**5.** Observer les colonnes S1, C et S2. Comment peut-on obtenir S2 à partir de S1 et C ? Écrire une expression booléenne utilisant uniquement les opérations ET, OU et NON.

*Indice : S2 vaut 1 lorsque les deux bits S1 et C sont différents.*

**6.** Ajouter cette partie du circuit logique au demi-additionneur et vérifier son fonctionnement avec le logiciel.

**7.** On souhaite maintenant obtenir la retenue R2. Observer les colonnes R1, S1, C et R2. Dans quels cas R2 vaut-il 1 ? En déduire une expression booléenne à partir de R1, S1 et C.

*Indice : la retenue R2 vaut 1 si R1 vaut déjà 1, ou si S1 et C valent tous les deux 1.*

**8.** Terminer le circuit logique de l'additionneur complet et vérifier son fonctionnement avec le logiciel.

## 4. Pour aller plus loin

Pour additionner des nombres de plusieurs bits, on peut associer plusieurs additionneurs complets en reliant la retenue de sortie d'un additionneur à la retenue d'entrée du suivant. On parle d'additionneur à propagation de retenue.

**9.** Quels sont les avantages et les inconvénients de cette technique ?

**10.** Construire un additionneur 2 bits en associant plusieurs additionneurs complets et tester son fonctionnement.

