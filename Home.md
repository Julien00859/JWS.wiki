# Description du projet

Notre projet consistera en un serveur HTTP léger, implémenté depuis la RFC 2616 (nous n'en implémenterons qu'une petite partie, vu la taille de cette dernière). Le noyau du projet sera un simple "GET - Serve files" dans le sens où il sera uniquement capable de restituer des fichiers par requête GET.

Ce dernier aura l'avantage de disposer d'un chargeur de module. Ces modules implémenteront l'API mis à disposition et seront empaquetés en "JAR". Chaque module pourra intervenir à tout moment durant le processus du serveur afin de pouvoir en modifier son comportement.

La GUI sera un navigateur Web, permettant de tester directement le serveur HTTP.

La CLI sera un utilitaire permettant de contrôler le serveur via quelques commandes et d'en tester son bon fonctionnement.

# Plugins

Chaque plugin sera contenu dans un JAR. Un fichier `plugin.yml` décrira ce dernier. Exemple:

```yaml
name: "ExemplePlugin"
author: "Nicolas Surleraux & Julien Castiaux"
mainClass: "ephec.nsjc.example.plugin.Main"
version: "1.0"
```

# CLI

La CLI permettra d'observer les requêtes en direct, de décharger et charger un plugin et d'envoyer des requêtes au serveur.

# GUI

La GUI sera un navigateur web. Il permettra d'afficher les résultats du serveur de manière visuelle.