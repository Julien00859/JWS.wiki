## Composition du groupe:

* Julien Castiaux (Julien00859)
* Nicolas Surleraux (izanagi1995)

## Cahier des charges

### But du projet

Implémenter une partie de la RFC 2616 (Hypertext Transfer Protocol -- HTTP/1.1) en Java afin de faire tourner un serveur web minimaliste pilotable depuis différentes interfaces (une CLI, une GUI)
Chacune des interfaces permet de:

* Effectuer une des trois requêtes implémentées
* Récupérer le résultat
* Afficher les logs de l’application
* Gérer le serveur

### Parties implémentées, utilisées

Requêtes:

* GET (télécharger une ressource)
* POST (téléverser une ressource)
* DELETE (supprimer une ressource)

Codes de réponse:

* 200, ok
* 400, bad request
* 404, not found
* 500, internal error
* 501, not implemented

Les headers sont dynamiquement reconnus mais aucun n’est pris en compte.

## Diagramme UML du modèle

[UML Model](https://github.com/Julien00859/JWS/wiki/UML-Model)

## Mode d'emploie pour installer l'application

1) Télécharger la dernière version du projet au format **jar** depuis [la page des release](https://github.com/Julien00859/JWS/releases)

2) Placer le fichier téléchargé dans un dossier vide

3) Lancer l'application depuis la ligne de commande

```
cd dossier
java -jar Jacob-Walid-Sulivan.jar
```

4) L'application ainsi lancée devient pilotable depuis la CLI (pour avez accès à la commande `GET`) ou la GUI (depuis les différents menu proposés)

5) Vous pouvez ajouter votre site dans le dossier `www` qui aura été créé et y accéder depuis votre navigateur.

## Ressources additionnel

* [Rapport complet](https://docs.google.com/document/d/19KCZepUPdVtIyHjB0ZJq3IQ5YRf_0qR4NkudB6rUe3o/edit?usp=sharing)