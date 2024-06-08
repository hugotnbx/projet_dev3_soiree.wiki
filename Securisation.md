# Résumé coaching 9
```diff
ANALYSE DE SECURITE
+ Le groupe a effectué et documenté sur le wiki une analyse de sécurité correcte, en identifiant les biens à protéger et en estimant les menaces et les risques associés.
+ Le groupe a identifié des contre-mesures adéquates pour l'ensemble des menaces identifiées.  
+ Le groupe connait et documente les limites de son travail de sécurisation (risques résiduels, …)
+ Le groupe a réfléchi au suivi des aspects sécurité du projet tout au long du cycle de vie du projet
+ Un diagramme de flux de données est attendu
	
SECURISATION	
+ Le groupe a mis en place les éléments de sécurité demandés dans le cadre du cours. Le groupe justifie et implémente correctement les mesures de sécurité au niveau du serveur (Utilisation https, version à jour / patchée, réflexion sur le hardening du serveur -par ex : pas d’autre port ouvert-, gestion des connexions et sessions, disponibilité, …), au niveau logiciel ( Librairies / Framework utilisés à jour, XSS, SQLi,gestion/stockage des mots de passe, ... ) et de la DB ( Inaccessible de l’extérieur, permissions / rôles définis adéquatement, backup, …)
	
VALIDATION DE LA SECURITE
+ Les étudiants ont utilisé des outils extérieurs pour valider la sécurisation de leur site, et présentent les résultats sur le wiki
+ Les étudiants ont compris, interprété et pris en compte les retours donnés par les outils extérieurs et corrigé les failles de sécurité éventuellement identifiées
	
ASPECTS LEGAUX	
+ Le wiki présente les contraintes légales auquel est soumis le site web (notamment RGPD)
+ Le wiki présente ce qui a été mis en place, ou aurait dû être mis en place, pour respecter le prescrit légal (traitement des données, backup, …)

```
# 1. Analyse de la sécurité

## 1.1 Biens à protéger : 

- Code intégrité

> On doit veiller à la protection contre les modifications non autorisées du code. Sinon cela permettrait à certains utilisateurs non autorisés d’essayer des manipulations afin d’obtenir des privilèges plus élevés au sein de notre application.

- DB confidentialité et intégrité

> On peut parler de la protection des données sensibles et prévenir les modifications non autorisées sur ces dernières.

- Serveur disponibilité

> Dans un premier temps on va faire attention

## 1.2 Risques

Menaces


| Menace                           | Probabilité | Impact | Estimation du risque | Contre-mesure                                           |
|----------------------------------|-------------|--------|----------------------|---------------------------------------------------------|                                   
| Faille cryptographique           | Haute       | Moyen  | Elevé                | Mise à jour et sécurisation avec HTTPS                 |
| Cross site scripting (XSS)       | Faible      | Faible | Faible               | Mise à jour, surveillance et pare-feu adéquat           |
| SQL injection                    | Faible      | Elevé  | Moyen                | Principe du privilège moindre, restreindre les inputs   |
| Server Side Request Forgery      | Faible      | Elevé  | Moyen                | Mettre en place une DMZ, firewall                       |
| Insecure Direct Object Reference | Moyenne      | Moyen  | Moyen                | Firewall, sécurisation API                              |            

## Analyse des menaces et impact:

### Faille cryptographique

Selon l'OWASP, cette menace est responsable de l'exposition/la fuite de données sensibles à des personnes mal intentionnées. Elle compromet l'intégralité et l'authenticité des données si on suit le schéma CIA. 

Les vulnérabilités possibles sont dus à : 
* Un manque de mise à jour régulière des protocoles d'encryption(chiffrement) tel que TLS
* Un manque de vérification la présence du chiffrement bout en bout
* L'usage des clés cryptographiques faibles ou générées par défaut
* L'utilisation de fonctions de hashage dépassée tel que MD1 ou SHA1


### Mauvais contrôle d'accès  (code)
Selon l'OWASP le mauvais contrôle d'accès ou Broken Access Control permet à un attaquant d'avoir accès à des fonctionnalités sans en avoir les privilèges. Cette menace laisse une opportunité pour les attaquants d'escalader les privilèges du serveur.

Les vulnérabilités possibles sont dus à : 
* Au non respect du principe de privilèges moindres pour un utilisateur
* La modification de l'URL permet de bypass certaines restrictions
* La Manipulation des metadatas, comme la falsification d'un JSON Web Token (JWT), ou un cookie ou un champ caché manipulé pour élever les privilèges ou abuser de l'invalidation du JWT. (Selon l'OWASP)
* De mauvaises configurations CORS qui permet d'accéder à l'API même si les sources ne sont pas vérifiées.

### Cross Site Scripting (XSS) (code)

Le Cross-Site Scripting (XSS) est une vulnérabilité de sécurité qui permet à un attaquant d'exécuter des scripts du côté client. Selon l'OWASP, les attaquants exploitent souvent les XSS pour voler des informations sensibles, comme les cookies de session, ou pour effectuer des actions malveillantes au nom de l'utilisateur, comme le vol de sessions ou la redirection vers des sites malveillants.


Les vulnérabilités possibles sont dus à : 
* Manque de vérification des inputs de l'utilisateur


### SQL injection (DB)

Selon l'OWASP l'injection SQL consiste à insérer ou "injecter" du code SQL malveillant dans une entrée utilisateur non filtrée. L'injection SQL peut permettre à un attaquant de manipuler la base de données, d'accéder à des données sensibles, de modifier ou de supprimer des données, ou même d'exécuter des commandes système sur le serveur. Cette vulnérabilité est l'une des plus dangereuses, car elle peut entraîner des compromissions complètes de la sécurité des applications et des bases de données.

Les vulnérabilités possibles sont dus à : 

* Les données fournies par l'utilisateur ne sont pas validées, filtrées ou refusées par l'application.
* Des données malveillantes sont utilisées dans les paramètres de recherche de l'objet de mappage relationnel (ORM) pour extraire des enregistrements sensibles supplémentaires. (selon l'OWASP)
* Des données malveillantes sont utilisées directement ou concaténées. Le SQL ou la commande contient la structure et les données malveillantes dans des requêtes dynamiques, des commandes ou des procédures stockées. (selon l'OWASP)

### Server Side Request Forgery (SSRF)

Server Side Request Forgery (SSRF) est une vulnérabilité qui permet à un attaquant de forcer le serveur à effectuer des requêtes HTTP vers des ressources arbitraires, souvent à l'insu de l'utilisateur. Les attaquants exploitent généralement SSRF pour contourner les restrictions de réseau, accéder à des ressources internes, ou effectuer des attaques en utilisant l'identité du serveur vulnérable.

Les vulnérabilités possibles sont dus à : 
* Récupération d'une ressource distante sans valider l'URL utilisateur (selon l'OWASP)

# 2. Contres-mesures et sécurisation

### Faille cryptographique

Pour parer cette éventualité il est important de : 
* Ne pas utiliser de protocoles d'encryption obsolètes
* Chiffrer le contenu transitant par HTTP avec du TLS (HTTPS)

### Mauvais contrôle d'accès  

Pour parer cette éventualité il est important de : 
* Retirer les opérations CRUD des utilisateurs par défaut
* Bloquer l'accès aux routes (privatiser les routes) sauf celles des routes publiques
* Alerter les admins lorsqu'il y'a des tentatives suspectes dans les logs
* Invalider les identifiants de session côté serveur après la déconnexion.
* Utiliser des tokens JWT à durée de vie courte pour minimiser les risques.

### Cross Site Scripting (XSS)

Pour parer cette éventualité il est important de : 
* Vérifier les inputs des utilisateurs et ne pas accepter(filtrer) les balises HTML.


### SQL injection 

Pour parer cette éventualité il est important de : 
//* Retirer les opérations CRUD des utilisateurs par défaut
* L'utilisation des Object Relational Mapping Tools (ORMs)

### Server Side Request Forgery (SSRF)

Pour parer cette éventualité il est important de : 
* Vérifier et sanitiser les inputs des utilisateurs.
* Désactiver les redirections (nous avons une SPA, le problème est réglé)

### Insecure Direct Object Reference

* Sécuriser les routes en les rendant privées par défaut
* Mise en place des firewalls

# 3. Validation de la sécurité

Nous avons décider de tester nos mesures de sécurité en faisant faire un test de pénétration par un membre du groupe qui n'a pas participé/moins participé à la partie sécurisation afin de rendre le test plus objectif(black box). Sur le long terme, on le testera chacun en ayant connaissance des risques afin de cibler et d'améliorer les mesures déjà mise en place (white box).

#  4.Bilan et limites

Globalement nous avons fait attention aux bonnes pratiques de sécurité en programmation. Nous avons fait attention aux personnes n'aies seulement accès aux minimum de droits.  Comme dans tout projet, une application ne sera jamais sécurisée à 100%, il y'aura toujours des failles humaines. Cependant en tant que développeurs,  nous veillerons à ce qu'Iziplan soit au sécurisé au maximum et nous investirons dans la sécurité sur le long terme en réagissant au plus vite.

