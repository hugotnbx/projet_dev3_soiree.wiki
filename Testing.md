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

[Méthodologie globale, liste des types de test (unitaire, intégration, ...), et pour chacun, quelle technologie de test a été utilisée + justification]

# 2. Tests effectués

## 2.1 Tests unitaires : Outils et Bilan

[A indiquer : 
- l'outil de test
- le nombre de test, 
- le code coverage
- la méthodologie pour le choix des valeurs d'input, 
- les tableaux input/output utilisés pour construire les tests 
- si possible la couverture des tests concernés.  
- Le lien vers le code des tests en question
- si cela est relevant, l'étudiant qui a mis en place le système permettant d'effectuer les tests.
]

## 2.2 Tests d'intégration et Tests d'API : Outils et Bilan 

[Idem]


## 2.3 Tests end-to-end : Bilan 

Outil de test : Protractor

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

_[Bilan personnel de la réalisation des tests, ce que l'étudiant a testé.]_

_[Lien vers le code de test produit par l'étudiant]_

_[Nombre de tests réalisés, avec des Tableaux de valeurs input/output utilisés pour comprendre la philosophie des tests]_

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
