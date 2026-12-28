# Cours 2 : Les caractères et leur représentation

Nous avons vu comment représenter en binaire les entiers, les flottants et les booléens. Il ne nous reste donc qu'un seul type de données à savoir représenter : les caractères.

Mais contrairement aux nombres, les caractères ne possèdent pas de valeur numérique naturelle. Il faut donc définir une convention permettant d'associer un nombre à chaque caractère.

## Le principe d'un encodage

Pour représenter des caractères en machine, nous devons leur associer une valeur numérique qui pourra ensuite être convertie en binaire.

Par exemple, on peut décider que le caractère `A` correspond au nombre 65.

$$
65_{10} = 01000001_2
$$

La lettre `A` pourra donc être représentée en mémoire par la suite de bits `01000001`.

Pour faire cela, il faut définir des règles communes : c'est ce qu'on appelle une **norme d'encodage**.

**Définition :** une norme d'encodage est une convention qui associe une valeur numérique à chaque caractère afin de permettre sa représentation en machine.

## Norme 1 - ASCII : les débuts de l'encodage

![](images/ascii.png)

Le premier encodage largement utilisé est appelé **ASCII** (*American Standard Code for Information Interchange*).

Il a été conçu pour représenter les caractères les plus courants de la langue anglaise.

Ses principales caractéristiques sont :

- Il utilise 7 bits, soit 128 valeurs possibles (de 0 à 127).

- Il permet de représenter les lettres majuscules et minuscules, les chiffres et les signes de ponctuation.

- Il contient également des caractères de contrôle utilisés notamment pour gérer les retours à la ligne et les communications.

Par exemple :

$$
A = 65_{10} = 01000001_2
$$

Attention, même si seulement 7 bits sont utilisés en ASCII, on écrit tout de même les caractères sur 8 bits par souci de compatibilité. En ASCII, on aura donc toujours le premier bit à 0.

**Mais cet encodage possède une limite importante :** il ne permet pas de représenter les caractères accentués français comme `é`, `è` ou `à`, ni les caractères de nombreuses autres langues.

Il a donc fallu trouver une solution pour représenter davantage de caractères.

## Norme 2 - ISO-8859-1 : une première amélioration

Pour répondre à ce problème, plusieurs encodages ont été développés. L'un d'entre eux est **ISO-8859-1**, également appelé *Norme Latin-1*.

![](images/iso.png)

Cet encodage reprend les mêmes 128 premières valeurs d'ASCII et ajoute de nouvelles possibilités.

Ses principales caractéristiques sont :

- Il utilise 8 bits, soit 256 valeurs possibles (de 0 à 255).

- Les 128 premières valeurs correspondent à celles d'ASCII.

- Les valeurs supplémentaires permettent notamment de représenter les caractères accentués utilisés dans plusieurs langues d'Europe occidentale.

Quelques exemples :

| Caractère | Valeur en base 10 |
|---|---:|
| A | 65 |
| é | 233 |
| à | 224 |
| ç | 231 |

ISO-8859-1 permet donc de représenter correctement deux fois plus de caractères qu'ASCII.

**Cependant, une nouvelle limite apparaît :** 256 valeurs restent insuffisantes pour représenter les caractères de toutes les langues du monde. Il existe également plusieurs encodages différents selon les régions et les langues.

Il devient donc nécessaire de créer un système plus universel.

## Norme 3 - Unicode et UTF-8 : vers un standard universel

### Le standard Unicode

**Unicode** est un standard qui vise à attribuer un numéro unique à chaque caractère, quel que soit le système d'écriture utilisé.

Il permet ainsi de représenter les caractères de très nombreuses langues, mais aussi les symboles et les emojis.

Chaque caractère possède un numéro appelé **point de code**.

Par exemple :

| Caractère | Point de code Unicode |
|---|---|
| A | U+0041 |
| é | U+00E9 |
| € | U+20AC |
| 😀 | U+1F600 |

Attention, Unicode ne définit pas directement la manière dont ces numéros sont stockés en binaire. Il définit avant tout une correspondance entre les caractères et leurs numéros.

### Norme UTF-8

Pour représenter les points de code Unicode en binaire, plusieurs méthodes existent. La plus répandue est appelée **UTF-8**.

Ses principales caractéristiques sont :

- Il utilise un nombre variable d'octets pour représenter un caractère : de 1 à 4 octets.

- Les caractères ASCII conservent exactement leur représentation d'origine.

- Il permet de représenter les caractères de l'ensemble Unicode.

Quelques exemples :

| Caractère | Point de code | Représentation UTF-8 (hexadécimal) |
|---|---|---|
| A | U+0041 | 41 |
| é | U+00E9 | C3 A9 |
| € | U+20AC | E2 82 AC |

On constate donc que tous les caractères ne prennent pas nécessairement la même place en mémoire. 

Nous ne verrons pas cette norme plus en détail ici car il peut-être assez long de comprendre le mécanisme de variation de la taille de la représentation.

**À retenir :** Unicode définit les caractères et leur attribue des numéros. UTF-8 est une méthode permettant de représenter ces numéros sous forme d'octets. Ce nombre d'octets est variable (entre 1 et 4) et dépend des caractères.

## Les problèmes d'encodage

Nous avons vu qu'il existait plusieurs encodages permettant de représenter les caractères.

Mais cela peut entraîner un problème : lorsqu'un fichier est enregistré avec un encodage, il faut utiliser le même encodage pour le décoder également.

Prenons l'exemple du mot `été`.

Si ce mot est enregistré en UTF-8, le caractère `é` est représenté par deux octets : `C3 A9` (en hexadécimal).

Si un logiciel essaie de lire ces mêmes octets en utilisant ISO-8859-1, il ne reconnaîtra pas le caractère `é` (car en ISO, `é` a une autre valeur) et affichera à la place `Ã©`.

On obtiendra alors :

- Texte attendu : `été`
- Texte obtenu : `Ã©tÃ©`

On appelle ce phénomène un **problème d'encodage**.

Pour éviter ce problème, il faut donc que le logiciel qui lit un fichier utilise le même encodage que celui qui a servi à l'enregistrer.

!!! warning "Attention"

    Un fichier texte ne contient pas nécessairement une indication permettant de connaître son encodage. Il est donc important de choisir et de conserver une convention commune lors de l'enregistrement et de la lecture des fichiers.

## Conclusion

Nous avons vu que les caractères doivent être associés à des valeurs numériques pour pouvoir être représentés en machine.

Plusieurs normes d'encodage ont été développées pour répondre à des besoins différents :

- **ASCII** : un encodage historique permettant de représenter principalement les caractères anglais.

- **ISO-8859-1** : une extension du ASCII permettant notamment de représenter les caractères accentués d'Europe occidentale.

- **Unicode** : un standard universel attribuant un numéro à chaque caractère.

- **UTF-8** : un encodage très répandu permettant de représenter les caractères Unicode avec un nombre variable d'octets.

Aujourd'hui, UTF-8 est devenu l'encodage de référence sur le Web et dans de nombreux systèmes informatiques.