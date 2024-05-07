# Résumé coaching 5.a
```diff
+ Les choix de conception de l'API sont expliqués sur le Wiki : Ressources exposées, choix de nommage, technologie utilisée… Les noms et conventions utilisés sont cohérents.
+ La documentation de l'API est accessible depuis le Wiki.  Elle est claire et bien organisée. 
"Pour chaque ressource, une section détaille au moins : 
* la description de la ressource
* les endpoints associés et les méthodes pour y accéder
* les éventuels paramètres disponibles
* un exemple de requête
* un exemple de réponse"
+ L'API respecte globalement les principes REST
+ Le groupe peut présenter un exemple fonctionnel de endpoint de l'API (par ex. avec curl).  Tous les étudiants peuvent en expliquer le fonctionnement.  
+ Le groupe utilise un outil adéquat dédié pour tester son API lors du développement

```
## 1. Choix de conception pour l'API

### Objectif de l'API

L'objectif principal de l'API est de permettre la gestion des événements d'un utilisateur, ainsi que la gestion de son compte et de son profil en fournissant les informations nécessaires.

### Types de requêtes prises en charge

Gestion des événements : 
- Création d'un événement : permet aux utilisateurs de créer un événement.
- Accès aux données de l'événement : permet aux utilisateurs de consulter les informations d'un événement en particulier.
- Modification des données de l'événement : permet aux utilisateurs de modifier les informations de leur événement.

Gestion du compte utilisateur :
- Création de compte : permet aux utilisateurs de créer un compte.
- Connexion : permet aux utilisateurs de se connecter.
- Accès aux données du profil : permet aux utilisateurs de consulter les informations de leur profil.
- Modification des données du profil : permet aux utilisateurs de modifier les informations de leur profil.

### Types de données manipulées

Les données manipulées par l'API incluent les informations des événements (nom, date, lieu, liste des invités, etc) ainsi que les informations du compte utilisateur (nom d'utilisateur, nom, e-mail, etc). Les données peuvent être de type nombre, chaîne de caractères, date, fichier, etc.

### Sécurité

L'API utilise JSON Web Token (JWT) pour l'authentification, permettant ainsi aux utilisateurs d'accéder à leurs données en toute sécurité après une connexion réussie.

### Méthodes HTTP prises en charge

Les requêtes peuvent être de type GET, POST, PUT ou DELETE, ce qui permet aux utilisateurs d'obtenir une manipulation complète des ressources.

### Format de données

Les données sont renvoyées au format JSON pour leur simplicité et leur compatibilité avec la plupart des langages de programmation et des frameworks.

### Documentation

L'API est documentée à l'aide de Swagger, ce qui permet de fournir une référence complète des endpoints disponibles, des paramètres acceptés et des réponses potentielles.

### Framework et ORM

L'API a été réalisée en utilisant le framework Nest JS. Elle utilise également TypeORM comme ORM pour faciliter la manipulation des données de la base de données.

### Codes d'erreurs

Les codes d'erreurs mis en place sont les suivants :

- 200 ou 201 en cas de réussite de la requête.
- 404 en cas d'erreur, ce qui indique que la ressource qui a été demandée n'a pas été trouvée.

## 2. Documentation de l'API

[Lien vers la documentation de l'API](https://iziplan.l2-1.ephec-ti.be:64000/api)

## 3. Outils utilisés pour développer et tester l'API 

Pour développer l'api nous avons tout d'abord utiliser mysql grâce a docker compose et par après le lier a nestjs pour que dans nestjs nous puissons décrire et établir toutes les tables et type de requête.

Pour tester l'API nous avons utiliser "Thunder Client", une extension VSCode , elle permet de tester chaque type de requête que ce soit get,post,put ou delete. 