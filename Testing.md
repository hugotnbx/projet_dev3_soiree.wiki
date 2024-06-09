# Résumé coaching 8
```diff
PAR GROUPE
+ Le groupe présente bien, sur le wiki, la stratégie de testing mise en place : Quels tests (unitaire, intégration, API, end2end, …) et pourquoi?  
+ Tous les étudiants comprennent les différences entre les types de tests utilisés

+ Les étudiants ont mis en place au moins des tests unitaires
+ Les étudiants indiquent s'ils ont mis d'autres types de tests en place : tests d'intégration, d'API, End2End et montre des exempes
+ Sur le wiki, le groupe présente le choix de l'outil pour chaque type de tests
+ Le groupe indique ce qu'ils ont utilisé comme DB pour leurs tests (autre que production?)

```

```diff
INDIVIDUEL
+ Chaque étudiant a mis des tests unitaires en oeuvre pour son US personnelle (ou une autre au besoin, en concertation avec le coach).   
+ Chaque étudiant a écrit sur le wiki un bilan des tests qu'il a réalisés, sur base d'un rapport de testing et de son interprétation, avec le code coverage.
+ Chaque étudiant a réfléchi aux valeurs d'input à utiliser pour les tests, et présente cette analyse dans la page "Tests" du wiki, notamment en fournissant un tableau valeurs d'input/résultat attendu
+ Les tests sont intéressants, couvrent bien l'US et passent.  L'étudiant est capable de les expliquer. 
```

# 1. Présentation globale des tests

Concernant notre méthodologie de test globale, nous avons tenté d'adopter une approche complète en utilisant une combinaison de différents types de tests, notamment les tests unitaires, les tests d'intégration et les tests end-to-end. Chaque type de test offre des avantages spécifiques pour garantir la qualité et la fiabilité de notre application. Voici les différents types de tests que nous avons réalisés, ainsi que les technologies utilisées pour chacun.

## Tests unitaires

Outil de test : Jasmine, Karma

Les tests unitaires sont réalisés pour chaque composant de notre application. En utilisant Jasmine avec Karma, nous écrivons des tests pour vérifier le comportement des unités de code individuelles, comme les fonctions ou les méthodes de classe. Cela nous permet de nous assurer que chaque morceau de code fonctionne correctement de manière isolée, ce qui facilite le débogage et la maintenance à long terme.

## Tests d'intégration

Outil de test : Jasmine, TestBed

Bien que moins nombreux que les tests unitaires, nous avons également réalisé des tests d'intégration pour certains composants clés de notre application. En utilisant Jasmine avec TestBed, nous évaluons comment les différentes parties de l'application interagissent entre elles. Cela nous permet de détecter et de résoudre les problèmes qui peuvent survenir lorsque plusieurs unités de code sont combinées, assurant ainsi la cohérence de l'ensemble du système.

## Tests end-to-end

Outil de test : Protractor, Selenium

Les tests E2E sont réalisés pour simuler le comportement réel des utilisateurs sur l'application. En utilisant Protractor avec Selenium, nous automatisons les interactions avec l'interface utilisateur, comme la navigation entre les pages et la saisie de données. Cela nous permet de vérifier que l'application fonctionne correctement dans son ensemble, du point de vue de l'utilisateur final.

# 2. Tests effectués

## 2.1 Tests unitaires : Outils et Bilan

Outil de test : Jasmine, Karma

Nous avons réalisé des tests unitaires pour chaque component de notre application lorsque ceux-ci étaient possibles. Ces tests évaluent chaque unité de code de manière isolée pour garantir son bon fonctionnement, indépendamment des autres parties de l'application. Cela nous permet de détecter rapidement et de corriger les éventuels problèmes.

## 2.2 Tests d'intégration et Tests d'API : Outils et Bilan 

Outil de test : Jasmine, TestBed

Nous avons effectué des tests d'intégration pour certains components clés de notre application. Bien que moins nombreux que les tests unitaires, ces tests nous permettent d'évaluer comment plusieurs unités de code interagissent ensemble. Cela nous permet de vérifier que les différentes parties de l'application fonctionnent correctement lorsqu'elles sont combinées.

## 2.3 Tests end-to-end : Bilan 

Outil de test : Protractor, Selenium

Nombre de tests : 41

Les tests end-to-end réalisés couvrent les différents aspects de l'application pour s'assurer que les fonctionnalités fonctionnent correctement. Chaque fonctionnalité est testé et permet de vérifier à la fois les résultats attendus, mais également les erreurs possibles dans l'application. Ils valident le bon fonctionnement des fonctionnalités implémentés telles que :

- la redirection vers la page de connexion au démarrage
- la navigation entre les différentes pages 
- la création d'un compte utilisateur
- la connexion/déconnexion à un compte utilisateur
- l'affichage du profil utilisateur
- la création/modification d'un événement
- l'affichage des événements de l'utilisateur
- l'affichage des informations d'un événement
- l'affichage de la liste des invités
- le contrôle d'accès à certaines ressources en fonction du status de l'utilisateur

[Lien vers le code des tests end-to-end](https://github.com/hugotnbx/projet_dev3_soiree/blob/main/mobile/src/protractor/spec.js)

# 3. Rapport de test et interprétation



# 4. Tests individuels (a priori pour US personnelles)

## 4.1 Etudiant 1

Tests liés à l'affichage des anciens événements.

Nombre de tests : 4

[Lien vers le code des tests](https://github.com/hugotnbx/projet_dev3_soiree/blob/main/mobile/src/app/tab5/tab5.page.spec.ts)

## 4.2 Etudiant 2

Tests liés à la gestion des différents rôles utilisateurs.

Nombre de tests : 8

[Lien vers le code des tests](https://github.com/hugotnbx/projet_dev3_soiree/blob/main/mobile/src/app/components/evenement/evenement.component.spec.ts)

## 4.3 Etudiant 3

Tests liés à l'action d'un utilisateur de rejoindre un événement. 

Nombre de tests : 8

[Lien vers le code des tests](https://github.com/hugotnbx/projet_dev3_soiree/blob/main/mobile/src/app/components/rejoindre-event/rejoindre-event.component.spec.ts)

## 4.4 Etudiant 4

Tests liés à l'affichage des informations générales relatives à un événement.

Nombre de tests : 14

[Lien vers le code des tests](https://github.com/hugotnbx/projet_dev3_soiree/blob/main/mobile/src/app/components/evenement/evenement.component.spec.ts)

## 4.5 Etudiant 5

Tests liés à la modification d'un événement.

Nombre de tests : 11

[Lien vers le code des tests](https://github.com/hugotnbx/projet_dev3_soiree/blob/main/mobile/src/app/components/update-event/update-event.component.spec.ts)

## 4.6 Etudiant 6

Tests liés à la création d'un événement.

Nombre de tests : 15

[Lien vers le code des tests](https://github.com/hugotnbx/projet_dev3_soiree/blob/main/mobile/src/app/tab2/tab2.page.spec.ts)
