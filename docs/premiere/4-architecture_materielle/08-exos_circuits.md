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

## Exercices bonus – Pour aller plus loin

Ces peuvent être réalisés à l'aide du simulateur CircuitVerse.

### Exercice 4 – Un système d'alarme

Une maison possède trois détecteurs : A, B et C. Chacun vaut 1 lorsqu'il détecte une intrusion et 0 sinon.

L'alarme doit se déclencher dans les situations suivantes :

- Le détecteur A et le détecteur B détectent simultanément une intrusion.

- Le détecteur C détecte une intrusion, à condition que le détecteur A ne détecte rien.

**1.** Écrire une expression booléenne correspondant au fonctionnement de l'alarme.

**2.** Construire la table de vérité de cette expression.

**3.** Réaliser le circuit correspondant dans le simulateur et vérifier son fonctionnement.

**4.** Une modification est apportée : l'alarme doit désormais se déclencher uniquement si exactement deux détecteurs sur trois détectent une intrusion. Modifier le circuit pour répondre à cette nouvelle consigne.

### Exercice 5 – Concevoir un système de contrôle d'accès

Un local possède trois conditions d'accès :

- A : l'utilisateur possède un badge valide.

- B : l'utilisateur connaît le code d'accès.

- C : un responsable autorise l'accès.

La porte doit s'ouvrir dans les situations suivantes :

- L'utilisateur possède un badge valide et connaît le code d'accès.

- Ou bien un responsable autorise l'accès, mais uniquement si le badge n'est pas invalide (on considère ici que NON A signifie que le badge n'est pas valide).

**1.** Écrire une expression booléenne correspondant à cette règle.

**2.** Construire la table de vérité.

**3.** Réaliser le circuit dans le simulateur et vérifier son fonctionnement.

**4.** On souhaite modifier le système : si le responsable autorise l'accès, la porte doit toujours s'ouvrir, quelles que soient les autres conditions. Modifier l'expression et le circuit.