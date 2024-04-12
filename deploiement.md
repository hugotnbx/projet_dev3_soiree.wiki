# Résumé coaching 6.a
```diff
+ Le groupe a pu mettre en ligne l'application développée dans son état actuel.
+ Le groupe peut expliquer ce qu'il a dû faire pour héberger et déployer, et justifier les choix. 

+ Le groupe présente sur le wiki le choix qui a été posé pour héberger l'application web : fournisseur, configuration matérielle, prix, garantie, plateforme logicielle, …
+ Le groupe présente sur le wiki la configuration du serveur utilisée et la justifie. 
+ Les étudiants présentent sur le wiki la manière dont le code est déployé en production : moment, étapes, outils et protocoles utilisés, …  
+ Le groupe explique dans le wiki l'automatisation (CI/CD) qui aurait été mis en place.
```

## 1. Choix du serveur d'hébergement
Backend:

lors du déploiement de notre projet nous avons utiliser pour le backend en Nestjs un vps , il va permettre de deployer le backend en ayant un controle total sur le deploiement , pour ceci nous avons utiliser docker qui va permettre de cree un container pour nest js et mysql ,

[Présentation et justification du serveur choisi : configuration matérielle, prix, garanties fournies par le fournisseur, ...]

## 2. Choix du serveur d'hébergement
Frontend :

Pour Ionic il faut généré un APK pour que les utilisateurs puissent l'utiliser sous le format mobile. Grace a Ionic il est facile d'en généré un grâce a la commande "ionic cap add android/ios". Cette commande permet de crée l'application sous le format souhaité. Par après il faut ouvrir l'application Andoid Studio ou Xcode en fonction de ios ou android. Grâce a ces application il est possible de générer un APK en cliquant sur génération de APK.

Il faut avoir un APK car notre programme informatique sera une application mobile et la seul solution est d'avoir un APK.

[Présentation et justification du serveur choisi : configuration matérielle, prix, garanties fournies par le fournisseur, ...]

## 3. Technique de déploiement
[Schéma + explication de la méthodologie de déploiement du code sur le serveur. Quand le code est-il déployé/mis à jour? Quelles sont les étapes? Les outils utilisés? Avez-vous mis de l'automatisation en place? ]

## 4. Automatisation (CI/CD)
Comme automatisation nous avons choisi un outils open source très utiliser qui s'appel PM2 . PM2 est un outil de gestion de processus Nodejs (compatible avec Nestjs) utilisé pour déployer et gérer des applications en production. Il simplifie la gestion des processus en fournissant des commandes pour démarrer, arrêter, redémarrer et surveiller les applications Nodejs. PM2 possèdes des fonctionnalités avancées telles que l'équilibrage de charge, le redémarrage automatique en cas d'échec, la surveillance des performances et la gestion des journaux.