# Résumé coaching 6.b
```diff
ORGANISATION DU GROUPE [A COMPLETER CI-DESSOUS]
+ Le groupe présente sur le wiki la manière dont le groupe s'organise : planification des échanges et rencontres, déroulement et timing des réunions et séances de travail, outils de communication utilisés, …
+ Le groupe applique au quotidien l'organisation décrite dans le wiki
+ L'ambiance est bonne dans le groupe et chacun a l'occasion de s'exprimer et de s'investir.

WIKI ET COACHING [A VERIFIER]
+ Le wiki est correctement complété au fur et à mesure
+ Les coachings sont bien préparés à l'avance, pour rapidement présenter les points prioritaires du jour et poser les bonnes questions
+ Le fichier de suivi est bien complété par tous les membres du groupe avant chaque coaching
+ La bibliographie est bien présentée, présente des liens intéressants et montre que les étudiants se sont bien documentés. 
+ Les ressources sont directement référencées dans le texte lorsque cela fait sens. 
+ Le groupe n'attend pas : s'il a des questions techniques, il les pose d'abord directement sur le chat.

GIT [A VERIFIER]
+ Le groupe applique concrètement le workflow git prévu

GESTIONNAIRE DE TACHES [A COMPLETER CI-DESSOUS ET VERIFIER]
+ Les colonnes du gestionnaire de tâches sont appropriées (Backlog, todo, doing, to review, Done...)
+ Les tâches dans le gestionnaire sont appropriées et dans le bon état
+ Chacun s'assigne lui-même ses tâches et les place dans les bonnes colonnes.
+ Tout travail réalisé par un étudiant se trouve bien en tant que tâche dans le gestionnaire.
+ On peut facilement faire la différence entre les US et les tâches techniques ou autres.

TEMPS [A VERIFIER]
+ Pour ce projet il est possible de savoir combien de temps a été passé sur quelles parties du projet (backend, DB, API, frontend, test, analyse, + + + réunion, formation, rédaction, ...)
+ Il est possible de savoir combien de temps chaque membre a travaillé sur le projet.

OUTILS communication, développement, partage et autres [A COMPLETER CI-DESSOUS]
+ Le groupe présente les outils qu'il utilise pour communiquer, partager des fichiers, assurer les réunions, etc…
+ Le groupe présente les outils qu'il utilise pour développer
+ Le groupe présente éventuellement d'autres outils utilisés et présente leur utilisation

QUALITE DU CODE [A COMPLETER CI-DESSOUS]
+ Un linter est connu, utilisé et maitrisé
+ Une convention de codage a été définie et documentée sur le wiki
+ Le code respecte la convention de codage, le style est uniforme
+ Le code respecte les bonnes pratiques de programmation (nommage des variables, limitation du niveau d'imbrication, etc.)
+ Le code est adéquatement documenté, éventuellement selon la programmation par contrat (pré/post conditions)
+ Le code est lisible et facilement compréhensible par un développeur non impliqué dans le projet
+ Le groupe a mis en place des reviews de code systématiques et peut le démontrer
```

# 1. Organisation du groupe

Concernant l'organisation du groupe, nous avons essayé de faire au minimum 2 réunions par semaine, 1 en présentiel et 1 en distancielle. Les réunions en présentiels prennent place quelques heures avant le coaching pour que chacun puisse présenter aux autres membres du groupe le travail qu'il a accompli sur la semaine. Les réunions en distancielles se font elles 1 ou 2 jours après le coaching pour discuter et planifier quel membre du groupe va s'occuper de quelles tâches sur la semaine à venir. 

Nous faisons en sorte de répondre rapidement et de faire des appels supplémentaires si l'un des membres du groupe rencontre un problème lors du développement de sa tâche. 

# 2. Ambiance dans le groupe

On a eu des hauts et des bas. Ce qui était compliqué dans notre projet ne venait pas de la communication ni de l'organisation mais de la vision de chacun de la notion du travail (niveau quantité), du comment implémenter le projet. Comme tout le monde n'avait pas les mêmes facilités et familiarités avec l'apprentissage d'une nouvelle technologie, on avait parfois du mal à trouver un terrain d'entente pour que tout le monde avance au même stade. Globalement on a remédié à ce problème en s'entraidant et en compensant les difficultés de chacun. Au final on a bien aimé le projet, notre difficulté provenait plus du travail d'équipe mais concevoir était une riche expérience qu'on a adoré. 

# 3. Outils utilisés

## 3.1 Gestionnaire de tâches

Pour ce projet, nous avons avions à la base décidé le site web "Trello", mais nous avons changé en cours de route pour utiliser Github Project. Trello ne nous convenait pas car certains d'entre nous avaient du mal à utiliser correctement le programme et la plupart des membres du groupe ne pensaient tous simplement pas à aller consulter le gestionnaire de tâches. 

Réalisant que Trello ne nous convenait pas, nous avons décidé de choisir l'option qui nous permettrait de ne pas oublier d'aller consulter ce gestionnaire de tâches. Nous avons donc créé un Github Project (de type Kanban) lié au repository Github du projet. Nous y avons gardé les mêmes colonnes que nous avions déjà dans le Trello. Nous avons ensuite trié les User Stories, tâches techniques et autres tâches par EPIC, membre du groupe, priorité, et par nombre d'heures estimées et réalisés. 

## 3.2 Gestionnaire de temps

Nous n'avons pas utilisé des gestionnaire de temps dans le cadre de ce projet. Bien qu'étant un outil rapide à mettre en place, nous avons sous-estimé son importance et nous sommes rendus compte trop tard de son utilité pour optimiser notre organisation et notre productivité.

## 3.3 Outils de communication et de partage

Afin de communiquer et de partager des ressources de manière fluide et rapide, nous avons décidé d'utiliser un serveur Discord. C'est un service de communication pratique car utilisant un serveur, nous avons créé plusieurs canaux différents pour répartir les différentes sources d'informations. Un canal est dédié aux communications pures et dures entre les membres du groupe tandis qu'un autre est utilisé pour partager les ressources qui ont été trouvé et qui peuvent aider un autre membre.

## 3.4 Outils de développement

IDE : Visual Studio Code

Extensions : 
- Thunder Client -> permet de tester les requêtes vers l'API

Tests : 
- Jasmine -> framework qui permet de créer des tests
- Karma -> permet de run les tests
