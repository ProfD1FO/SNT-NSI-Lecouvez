# TP – Enquête photographique : que cachent nos images ?

## 1. À la découverte d'une photographie

Une photographie numérique ne contient pas uniquement des pixels. Elle peut également contenir des informations enregistrées automatiquement par l'appareil photo : date de prise de vue, modèle de l'appareil, paramètres de prise de vue, coordonnées GPS…

Ces informations sont appelées **métadonnées EXIF** (*Exchangeable Image File Format*).

Voici une photographie prise avec un téléphone portable :

![Photographie mystère](images/photo.jpg)

On souhaite découvrir les informations qu'elle contient.

### 1.1. Récupérer les métadonnées

On utilise la bibliothèque `Pillow` pour ouvrir une image et récupérer ses métadonnées.

La fonction suivante vous est fournie :

```python
from PIL import Image

def convertir_coordonnees(valeurs, reference):
    if not valeurs or not reference:
        return None

    degres, minutes, secondes = valeurs
    resultat = float(degres) + float(minutes) / 60 + float(secondes) / 3600

    if reference in ("S", "W"):
        resultat = -resultat

    return resultat


def lire_exif(chemin):
    with Image.open(chemin) as image:
        exif = image.getexif()
        gps = exif.get_ifd(0x8825)

        return {
            "Marque": exif.get(0x010F, "Inconnue"),
            "Modele": exif.get(0x0110, "Inconnu"),
            "Date": exif.get(0x9003, "Inconnue"),
            "ISO": exif.get(0x8827, "Inconnu"),
            "Latitude": convertir_coordonnees(gps.get(2), gps.get(1)),
            "Longitude": convertir_coordonnees(gps.get(4), gps.get(3))
        }
```

Cette fonction renvoie un dictionnaire contenant quelques informations extraites de la photographie. Certaines informations peuvent être absentes : dans ce cas, une valeur par défaut est utilisée.

Télécharger la photo ci-dessus et mettez là dans le même dossier que votre fichier Python.

Ensuite, exécuter les instructions suivantes :

```python
photo = lire_exif("photo.jpg")
photo
```

**Questions**

1. Quel est le type de la variable `photo` ?
2. Combien d'informations sont présentes à l'intérieur ?
3. Quel est le fabricant du téléphone utilisé ?
4. Quel est son modèle ?
5. Certaines informations sont-elles absentes ? Lesquelles ?
6. Écrire une instruction permettant d'afficher la latitude de la photographie.

## 2. Enquête : où cette photographie a-t-elle été prise ?

Le dictionnaire contient deux informations particulièrement intéressantes : la latitude et la longitude.

Ces deux coordonnées permettent de localiser un endroit sur Terre :
- la **latitude** indique la position au nord ou au sud de l'équateur ;
- la **longitude** indique la position à l'est ou à l'ouest du méridien de Greenwich.

Les coordonnées sont ici exprimées en degrés décimaux.

**Travail à réaliser**

1. Afficher la latitude et la longitude de la photographie.
2. Ouvrir [OpenStreetMap](https://www.openstreetmap.org/).
3. Rechercher les coordonnées obtenues dans la barre de recherche, en séparant les deux valeurs par une virgule.
4. Identifier le lieu où la photographie a été prise.
5. Comparer le lieu retrouvé avec ce que montre la photographie.

**Question :** pourquoi les coordonnées GPS ne correspondent-elles pas nécessairement exactement à l'objet photographié ?

On souhaite maintenant conserver le résultat de notre enquête dans le dictionnaire.

6. Ajouter une entrée `"Lieu"` contenant le nom du lieu identifié.
7. Ajouter une entrée `"Pays"` contenant le pays correspondant.
8. Afficher l'ensemble des informations contenues dans le dictionnaire une par une, en parcourant ses éléments.

## 3. Exploiter les informations avec Python

On souhaite maintenant écrire quelques fonctions pour exploiter les informations contenues dans un dictionnaire représentant une photographie.

### 3.1. Vérifier la présence des coordonnées GPS

Écrire une fonction `possede_gps(photo)` qui reçoit un dictionnaire représentant une photographie et renvoie `True` si les deux coordonnées GPS sont renseignées, et `False` sinon.

On considère qu'une coordonnée est renseignée si sa valeur est différente de `None`.

Exemple :

```python
>>> possede_gps(photo)
True
```

### 3.2. Récupérer les coordonnées

Écrire une fonction `coordonnees(photo)` qui reçoit un dictionnaire représentant une photographie et renvoie un tuple contenant sa latitude et sa longitude.

Exemple :

```python
>>> coordonnees(photo)
(48.857221162222224, 2.2942042491666665)
```

Si les coordonnées ne sont pas disponibles, la fonction renverra `None`. On pensera donc à réutiliser la fonction précédente.

### 3.3. Rechercher une information

Écrire une fonction `rechercher_valeur(photo, cle)` qui reçoit un dictionnaire et une clé. Elle renvoie la valeur associée à cette clé si elle existe, et `None` sinon.

Exemples :

```python
>>> rechercher_valeur(photo, "Modele")
'SM-J320F'

>>> rechercher_valeur(photo, "Ouverture")
None
```

## 4. Pour aller plus loin : une collection de photographies

On souhaite maintenant analyser plusieurs photographies. Pour cela, on dispose d'une liste de dictionnaires : chaque dictionnaire représente une photographie.

Les trois dictionnaires suivants sont fournis pour réaliser les exercices. Les informations sont fictives, mais les coordonnées correspondent à des lieux réels.

```python
photo2 = {
    "Marque": "Canon",
    "Modele": "EOS 80D",
    "ISO": 200,
    "Latitude": 41.8902,
    "Longitude": 12.4922,
    "Lieu": "Colisée",
    "Pays": "Italie"
}

photo3 = {
    "Marque": "Nikon",
    "Modele": "D750",
    "ISO": 400,
    "Latitude": None,
    "Longitude": None,
    "Lieu": None,
    "Pays": None
}

photo4 = {
    "Marque": "Sony",
    "Modele": "A7 III",
    "ISO": 100,
    "Latitude": 51.5007,
    "Longitude": -0.1246,
    "Lieu": "Big Ben",
    "Pays": "Royaume-Uni"
}

photos = [photo, photo2, photo3, photo4]
```

### 4.1. Rechercher des photographies

Écrire une fonction `photos_avec_gps(photos)` qui reçoit une liste de dictionnaires et renvoie la liste des photographies possédant des coordonnées GPS.

Exemple :

```python
>>> len(photos_avec_gps(photos))
3
```

Écrire ensuite une fonction `photos_du_pays(photos, pays)` qui renvoie la liste des noms de modèles des appareils ayant pris une photographie dans le pays indiqué.

Exemple :

```python
>>> photos_du_pays(photos, "Italie")
['EOS 80D']
```

### 4.2. Faire un bilan des appareils utilisés

Écrire une fonction `modeles_utilises(photos)` qui renvoie un dictionnaire indiquant combien de photographies ont été prises avec chaque modèle d'appareil.

Avec la collection fournie, on doit obtenir :

```python
>>> modeles_utilises(photos)
{'SM-J320F': 1, 'EOS 80D': 1, 'D750': 1, 'A7 III': 1}
```

## 5. Défi : construire un petit outil d'analyse

On souhaite maintenant créer quelques fonctions supplémentaires pour analyser une collection de photographies.

### 5.1. Rechercher les photographies d'un appareil

Écrire une fonction `photos_modele(photos, modele)` qui renvoie la liste des photographies prises avec le modèle indiqué.

### 5.2. Compter les photographies géolocalisées

Écrire une fonction `proportion_geolocalisees(photos)` qui renvoie la proportion de photographies possédant des coordonnées GPS.

Le résultat sera un nombre compris entre 0 et 1.

Exemple :

```python
>>> proportion_geolocalisees(photos)
0.75
```

### 5.3. Construire un dictionnaire des pays

Écrire une fonction `repartition_pays(photos)` qui renvoie un dictionnaire indiquant le nombre de photographies prises dans chaque pays.

Exemple :

```python
>>> repartition_pays(photos)
{'France': 1, 'Italie': 1, 'Royaume-Uni': 1}
```

Les photographies dont le pays n'est pas connu ne doivent pas être prises en compte.

### 5.4. Une dernière enquête

On souhaite retrouver toutes les photographies prises dans un rayon de 1 km autour d'une position donnée.

Écrire une fonction `photographies_proches(photos, latitude, longitude)` qui renvoie la liste des photographies situées à moins de 1 km de la position indiquée.

Pour simplifier, on pourra utiliser la formule suivante pour calculer une distance approximative en kilomètres :

\[
d = 111 \times \sqrt{(\text{lat}_1-\text{lat}_2)^2 + ((\text{lon}_1-\text{lon}_2)\times\cos(\text{lat}_1\times\pi/180))^2}
\]

On pourra utiliser `from math import sqrt, cos, pi`.

Attention : seules les photographies disposant de coordonnées GPS doivent être prises en compte.

**Bonus :** modifier la fonction pour que la distance maximale soit un paramètre supplémentaire de la fonction.