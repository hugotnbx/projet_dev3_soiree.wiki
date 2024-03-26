# Résumé coaching 3 
```diff
+ Le groupe montre en démo que backend et frontend choisis sont installés et fonctionnent (au moins les bases).
+ Idéalement le groupe peut également faire le lien pour accéder à la base de données choisie.

+ Le groupe explique dans le wiki quelle est l'architecture et comment le projet est mis en place.
+ Le groupe doit maintenir à jour cette partie au fur et à mesure de l'avancement du projet et des choix effectués, en prévenant le coach.
+ Le schéma DB, ainsi que les autres schémas utiles, seront placés ici (datés!) Et mis à jour au fur et à mesure des changements.
```

# 1. Backend

## 1.1 Organisation du code

Dossiers Principaux:

src/ : Ce dossier contient le code source de l'application NestJS.
Fichiers Principaux:
main.ts : Ce fichier est le point d'entrée de l'application. Il initialise l'application NestJS.
Dossiers Principaux dans src/:
app/ : Ce dossier contient le module principal de l'application.
Fichiers et Dossiers dans app/:
app.module.ts : Ce fichier définit le module principal de l'application. Il importe et configure les autres modules.
app.controller.ts : Ce fichier contient les contrôleurs de l'application.
app.service.ts : Ce fichier contient les services de l'application.
Autres Dossiers et Fichiers:
modules/ : Ce dossier contient les modules supplémentaires de l'application. Chaque module peut avoir sa propre structure interne similaire à celle du module principal.
controllers/ : Ce dossier contient les contrôleurs supplémentaires de l'application.
services/ : Ce dossier contient les services supplémentaires de l'application.
middlewares/ : Ce dossier contient les middlewares utilisés par l'application.
filters/ : Ce dossier contient les filtres d'exception utilisés par l'application.
interceptors/ : Ce dossier contient les intercepteurs utilisés par l'application.
decorators/ : Ce dossier contient les décorateurs personnalisés utilisés par l'application.
utils/ : Ce dossier contient les utilitaires ou fonctions utilitaires utilisés par l'application.


## 1.2 Diagramme de classes UML

[Diagramme de classes] 
[Explication textuelle du diagramme de classes]


# 2. Schémas, diagrammes et infos

## 2.1 Diagrammes liés à la base de données

[Schémas EA / Relationnel de la DB]
[Texte expliquant les diagrammes et justifiant les choix de conception]

## 2.2 Résumé du fonctionnement général de l'application (idéalement avec un schéma)

## 2.3 Autres diagrammes de fonctionnement et d'architecture (ou autres informations utiles)

# 3. Frontend

## 3.1 Organisation du code

[Présentation de la structure/hiérarchie des fichiers et dossiers du code source du frontend]

## 3.2 Apparence

[Quelques screenshots pour montrer le résultat + discussion sur l'évolution depuis les premières maquettes]

