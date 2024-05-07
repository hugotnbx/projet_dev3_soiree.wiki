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

lors du déploiement de notre projet nous avons utiliser pour le backend en Nestjs un vps , il va permettre de deployer le backend en ayant un controle total sur le deploiement , pour ceci nous avons utiliser docker qui va permettre de cree un container pour nest js et mysql.

Utilisation de docker est un moyen facile pour exécuter tout un service avec le moins de ressource possible , de plus notre compétence grâce au cours d'Administration nous permet d'exploiter docker avec une grande  

[Présentation et justification du serveur choisi : configuration matérielle, prix, garanties fournies par le fournisseur, ...]

## 2. Choix du serveur d'hébergement
Frontend :

Le Frontend sera une application mobile , ce qui veut dire que le déploiement de l'application peut se faire sur deux systèmes d'exploitation mobile qui sont Android et IOS. Android a été créé par google est donc utilisable sur tout les mobile excepté la marque Apple qui eux utilisent IOS. 

Pour Android le déploiement est plus facile et moins couteux . Pour le déployer il y a deux moyen , nous pouvons utiliser un APK ou ABB.

Tout d'abord nous allons sur notre application Ionic pour générer l'application sous le format Android , il faut donc utiliser la commande "npx cap add android" pour la généré et après ouvrir le projet sur Android Studio avec la commande "npx cap open android" , Android Studio va nous permettre de générer un APK ou AAB selon le souhait.(Depuis août 2021 les AAB sont obligatoire)

APK est l'anciens moyen de déployer une application. chaque application avant l'apparition de AAB était un APK un format compressé pour les application mobile , n'était pas si optimal car téléchargeait toutes version et non l'essentiels pour le téléphone utiliser. Pax exemple si on télécharge un APK il va y avoir une version de l'app sous le format Samsung , Huwei , anglais , français. C'est un peu de trop et donc pas optimal. C'est donc pour ca que AAB est apparu pour que l'application ne soit téléchargé seulement sous le format du téléphone utilisé.


Après la génération de l'AAB qui est le meilleur , il faut créé un compte développeur sur google pour accéder a google play console , ce compte a un coûts de 25 dollars a vie. Après avoir complété tout les informations nécessaire nous pouvons déployer l'application grâce a l'interface de google play console. De plus Grâce a google play console nous pouvons vérifier les performance de l'application durant son déploiement , nous ferons un déploiement en interne pour l'instant (un déploiement plus concert sera d'application dans les semaines a venir en fonction des fonctions et test établis).

Nous n'allons pas déployer l'application sur IOS car le coûts de l'applications est de plus de 100 euro par mois.

[Présentation et justification du serveur choisi : configuration matérielle, prix, garanties fournies par le fournisseur, ...]

## 3. Technique de déploiement

### Shéma

<img width="514" alt="image" src="https://github.com/hugotnbx/projet_dev3_soiree/assets/147071100/f98e3667-13cd-44fe-b6d2-25a003ea97df">

### Mise a jour

les mise a jours se font lorsque les fonctionnalité ajouter son suffisante et accepter par le client. 
Pour les mise a jours en backend nous utilisons PM2 qui permet de déployer facilement.
en Frontend nous n'avons aucun moyen d'automatisation hors mis le fait que google play console le fait  


[Schéma + explication de la méthodologie de déploiement du code sur le serveur. Quand le code est-il déployé/mis à jour? Quelles sont les étapes? Les outils utilisés? Avez-vous mis de l'automatisation en place? ]


## 4. Automatisation (CI/CD)
Comme automatisation nous avons choisi un outils open source très utiliser qui s'appel PM2 . PM2 est un outil de gestion de processus Nodejs (compatible avec Nestjs) utilisé pour déployer et gérer des applications en production. Il simplifie la gestion des processus en fournissant des commandes pour démarrer, arrêter, redémarrer et surveiller les applications Nodejs. PM2 possèdes des fonctionnalités avancées telles que l'équilibrage de charge, le redémarrage automatique en cas d'échec, la surveillance des performances et la gestion des journaux.