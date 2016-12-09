# TODO List

## Image Fetcher (Scala)

* Connexion entre API Python et Scala Actors
* Mettre en place Elastic Search indexant le systeme de fichier
* Recherche des images déjà existantes dans Elastic Search avant de lancer une requête

## Spotlight

* Compléter notre ontologies avec les types de catastrophes (et leurs synonymes) ainsi que les algos
* Comment récupère-t-on les dates ?
* Quand il n'y a qu'une date ? Avant, Après ?
* Quand il n'y a pas de date ? Proposer ?
* Extraction des termes avec notre ontologie + les Places de DBPedia

## Traitement

* Établir un threshold sur les niveaux de gris sur les images renvoyées par l'API afin de déterminer la catastrophe
* (Pour aller plus loin) Croiser des algorithmes d'urbanisation (détection thermique) avec la déforestation (détection photo-synthèse) pour indique fournir une explication de la déforestation

## SparQL

* (Scala) Déterminer les requêtes SparQL à partir de la région et le type de la catastrophe 
* Ajout des catastrophes dans notre ontologie liées à leur type, leur region, leur date, leur événements (si trouvé)

## Communication Scala / Client

* Servir les catastrophes de l'ontologie au client par un appel de route ou une réponse a sa query du départ
