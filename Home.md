Le groupe est constiué de:

* Surleraux Nicolas 2TL2
* Castiaux Julien 2TL2

# Description du projet

Notre projet consistera en un serveur HTTP léger, implémenté depuis la RFC 2616 (nous n'en implémenterons qu'une petite partie, vu la taille de cette dernière). 

Le serveur pourra prendre en charge des requêtes GET, POST (via JSON et/ou des formulaires), l'upload de fichier via PUT et la gestion d'erreur en HTTP.

Au niveau des encodages, celui-ci prendra en charge le Chunked Encoding et les différents types de compressions définies en HTTP 1.1

# Modele MVC

## Model
Nos modèles serviront au parser HTTP afin de stocker les entêtes et les requêtes HTTP ainsi qu'au constructeur de réponses pour fabriquer ces dernières.

## Controller
Dans les contrôleurs, nous aurons le gestionnaire de requêtes qui lira les requêtes, les encapsulera dans nos modèles et passera le résultat aux différents composants qui permettent de construire une réponse comme le chargeur de fichier et le constructeur de réponses en lui-même.

## View 
### CLI

La CLI permettra d'observer les requêtes en direct via un access log comme Apache le fait. On pourra aussi écrire des requêtes HTTP en dur et observer le résultat de celles-ci.

Elle permettra aussi de démarrer, stopper et redémarrer le serveur via 3 boutons.

### GUI

La GUI sera un navigateur web. Il permettra d'afficher les résultats du serveur de manière visuelle.