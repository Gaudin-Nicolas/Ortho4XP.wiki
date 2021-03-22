# Liste des Path exploitables

## Métadonnées

### tile.pydp

En principe, seul le module `init.py` dispose ce `Path` dans son `Provides` et tous les modules devraient le positionner dans leurs `Requires`.

Le dump d'un dictionnaire python contenant les métadonnées de la tuile:
* latitude _int_
* longitude _int_
* path _str_  
Le répertoire dans lequel est contenu le fichier, c'est le répertoire de travail de la tuile.

## Data elevation model

### DEM-gdal/*.asc

Les fichiers `asc` tels que fournit par [l'IGN](https://geoservices.ign.fr/documentation/diffusion/telechargement-donnees-libres.html#les-modeles-num%C3%A9riques-3d) à minima, exploitable par [Gdal](https://gdal.org), couvrant au moins la tuile.

### DEM-geo.tif

Un fichier Geotif valide et couvrant exactement la tuile.