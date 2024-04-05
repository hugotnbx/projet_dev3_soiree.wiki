# Résumé coaching 2c 
```diff
+ Le langage ou le framework choisi pour le backend, puis pour le frontend est décrit. Il s'agit de technologies "intéressantes" dans le cadre du projet.
+ Les spécificités de la technologie choisie sont mises en avant : avantages / inconvénients et comparaison avec minimum deux technologies concurrentes.  
```

# 1. Backend

NestJS

## 1.1 Justification du choix 

Pour le backend, nous avons choisi de travailler avec le framework NestJS. C'est un framework qui utilise une structure similaire à celle d'Angular qui est la technologie que nous utilisons en frontend. Cela nous garantit une cohérence dans l'architecture de notre application.

En utilisant NestJS, nous pouvons créer une API RESTful qui nous sera utile pour pouvoir séparer les différentes ressources et les rendre accessible via leurs URI personnelles. Le framework dispose d'un système de routage intégré, ce qui facilite grandement la définition et la gestion de nos routes.

NestJS est également équipé de fonctions standardisées qui sont basées sur les méthodes HTTP basiques telles que GET, POST, PUT ou même DELETE qui permettent de facilement manipuler les ressources.

# 2. Backend : base de données

MySQL

## 2.1 Justification du choix 

Nous avons choisi d'utiliser une base de données relationnelle via le SGBD MySQL plutôt que de faire du NoSQL. Le choix de partir sur une base de données relationnelle repose sur le fait de pouvoir avoir une base de donnée structurée où l'on peut directement définir les types de données attendus et les potentielles contraintes. Ce choix nous garantit une forte cohérence des données.

Nous avons choisi d'utiliser le SGBD MySQL car il s'agit d'un SGBD simple à configurer et pour lequel il est facile de gérer la base de données via l'interface graphique ou via la ligne de commande. C'est un SGBD qui est puissant et bien adapté aux applications à haut trafics. 

MySQL est facile à intégrer car il est compatible avec beaucoup de langages de programmation et de frameworks. C'est également un SGBD qui permet de modifier facilement la base de données en fonction de la croissance de l'application. 

# 3. Frontend

Angular avec une couche d'Ionic

## 3.1 Justification du choix 

Pour le frontend, nous avons choisi de travailler avec les framework Angular et Ionic. Ionic est un framework qui est utilisable avec Angular ou avec d'autres technologies comme React ou Vue.js. Le client ayant demandé une application mobile et non un site web, nous travaillons avec le framework Ionic qui permet de développer des applications mobiles multiplateformes. 

Concernant le choix d'utiliser Angular, nous l'avons choisi plutôt que React ou Vue.js car c'est le framework qui est le mieux intégré pour travailler avec Ionic. L'interface en ligne de commande (Angular CLI) est également un atout majeur car elle permet de créer facilement et rapidement ses composants, services et modules. C'est un outil puissant qui est très utile pour accélérer le processus de développement. 

L'utilisation de TypeScript est également un avantage par rapport à des frameworks comme React et Vue.js. Cela nous permet de plus facilement détecter les potentielles erreurs de programmation durant la phase de développement.

# 4. Autres choix

