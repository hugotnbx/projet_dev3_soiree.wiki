# Résumé coaching 4 
```diff
+ Le groupe peut expliquer et justifier son choix de workflow git.
+ Le groupe peut montrer que tout est en place et que tous les membres du groupes utilisent déjà git pour le projet.

```
## 1. Explication et justification du git workflow utilisé

Dans le cadre de ce projet, nous avons choisi d'utiliser le workflow Git flow.

### 1.1. Explication

Git flow impose l'utilisation de plusieurs branches comme "main", "develop". Une branche supplémentaire est créé à partir de la branche "develop" à chaque fois qu'on travaille sur une nouvelle fonctionnalité.
Une fois que l'implémentation de la fonctionnalité est terminée, on peut merge la branche créé spécialement pour l'implémentation de la fonctionnalité avec la branche "develop". La branche "develop" peut seulement être merge avec la branche "main" lorsque celle-ci possède une version fonctionnel et stable de l'application. La branche "main" sera celle qui sera en production constante.

Git flow est une manière de travailler en groupe pour implémenter au fur et a mesure chaque fonctionnalité. Son utilisation est très intéressante car elle permet au groupe de chacun travailler efficacement sur une fonctionnalité sur une branche unique. Il est important de bien maitriser des outils comme merge et rebase pour utiliser ce workflow.

### 1.2. Justification

Nous avons choisi d'utiliser ce workflow car il permet de collaborer facilement ensemble et de facilement savoir qui travaille sur quoi à tout moment. C'est important pour nous car nous sommes 6 dans le groupe et ce workflow nous permet donc de bien structurer la répartition de travail. Chacun peut travailler sur une fonctionnalité en y créant une branche associée. On peut également travailler sereinement sur notre branche, et donc sur notre fonctionnalité tout en étant sûr de ne pas gâcher le travail d'un autre. 