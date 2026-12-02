# Exercices 4 – Circuits combinatoires

## Exercice 1 : Un premier circuit simple

On imagine un circuit combinatoire qui réalise l'opération suivante en fonction de deux entrées A et B : `S = A ET (NON A OU B)` . 

**1.** Si l'entrée A vaut 1 et que l'entrée B vaut 0, quel est le résultat de S ? Détaillez le calcul

**2.** Si l'entrée A vaut 1 et que l'entrée B vaut 1, quel est le résultat de S ? Détaillez le calcul

**3.** Complétez maintenant la table de vérité du circuit :

| A | B | S |
|:---:|:---:|:---:|
| 0 | 0 | ... |
| 0 | 1 | ... |
| 1 | 0 | ... |
| 1 | 1 | ... |

**4.** A l'aide des différents symboles des portes logiques et des circuits dans le cours, dessinez sur votre cahier le circuit de l'exercice.


## Exercice 2 : Un schéma plus complexe

Voici le schéma d'un circuit un peu plus complexe présent dans un processeur fictif.

![Circuit exercice](images/circuit_exo2.png)

**1.** En analysant les portes présentes dans le schéma, donnez **l'expression booléenne** du circuit ci-dessus.

**2.** Quel est le résultat de S si : A=1 , B=1 et C=0 ?

**3.** Complétez la table de vérité complète du circuit :

| A | B | C | S |
|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | ... |
| 0 | 0 | 1 | ... |
| 0 | 1 | 0 | ... |
| 0 | 1 | 1 | ... |
| 1 | 0 | 0 | ... |
| 1 | 0 | 1 | ... |
| 1 | 1 | 0 | ... |
| 1 | 1 | 1 | ... |


## Exercice 3 : Dresser des tables de vérité et les circuits

Pour les expressions suivantes, donnez la table de vérité complète du circuit ET le schéma de son circuit.

**1.** S = (A ET B) OU (NON A)

**2.** S = NON (A OU B)

**3.** S = A OU (NON (B ET C))