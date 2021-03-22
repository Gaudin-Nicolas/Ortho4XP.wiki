# Liste des Path exploitables

Une tuile est un chemin d'accès à la discrétion de l'utilisateur. Les path sont des chemins d'accès relativement à la tuile.

## Métadonnées

### Tile.json

En principe, seul le module init.py dispose ce Path dans son Provides, et la plupart des modules devraient le positionner dans leurs Requires : le chargement du fichier est automatique lorsque le développeur d'un module instancie un objet de la classe Tile.

Contient les métadonnées de la tuile:
* latitude _int_
* longitude _int_

## Data elevation model

### DEM-gdal/*.asc

Les fichiers .asc tels que fournis par l'[IGN](https://geoservices.ign.fr/documentation/diffusion/telechargement-donnees-libres.html#les-modeles-num%C3%A9riques-3d) à minima, exploitable par [Gdal](https://gdal.org), couvrant au moins la tuile.

### DEM-gdal/*.tif

Des fichiers Geotiff valides dont la couverture sur la tuile n'est pas garantie.

### DEM-geo.tif

Un fichier Geotiff dans le système géographique doit être "EPSG:4326" couvrant exactement la tuile.