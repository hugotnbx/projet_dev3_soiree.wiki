# Résumé coaching 2a

```diff
+ Dans le wiki, le contexte du projet est présenté : présentation du client, son domaine d'activité, son métier,…
+ Dans le wiki, le besoin du client est bien décrit
+ L'objectif / la valeur ajoutée du projet pour le client est correctement identifiée dans le wiki. L'intérêt de ce projet est mis en avant.
+ Il est expliqué également comment il se débrouille actuellement.
+ Les alternatives existantes sont présentées  et comparées. 
+ Les contraintes sont listées dans le wiki

+ Des contacts réguliers ont été pris avec le client.
+ Les contacts avec le client et les décisions discutées sont décrits dans le wiki.
+ Le client a testé le site et donné son feedback, qui a été pris en compte.
```

# 1. Description du Client

 
## 1.1 Présentation du client 

Guilhem Brancart est étudiant en 3ème année de Bachelier en Marketing à l'EPHEC. C'est un jeune homme de 21 ans, entreprenant et dévoué à une entreprise qui a pour objectif d'informer la jeunesse belge afin qu'elle puisse voter de manière informée.

## 1.2 Contacts avec le client

### 1.2.1 Organisation des interactions avec le client

Notre client étant toujours étudiant et engagé dans un programme erasmus en dehors du pays, il est assez compliqué d'interagir et d'organiser des réunions régulières avec celui-ci. Etant donné son indisponibilité, nous avons fait en sorte de nous organiser avec notre client pour qu'il puisse se libérer une fois par mois pour lui montrer les avancements du projet.

### 1.2.2 Compte-rendu de tous les contacts avec le client


| Date         | Eléments discutés     | Feedback du client |
|--------------|-----------------------|--------------------|
|  13/02/2024  | But principal de l'application, sécurisation des profils et des demandes d'invitations, organisation visuelle et fonctionnelle de l'application, conditions pour rentrer dans un évènement et modification de ces conditions une fois rentré dans l'évènement (ex : être bob pour une soirée ou non, la nourriture et les boisson que les invités apportent, ...), fonctionnalités avancées (ex : galerie photo de chaque évènement).  |  Positif, le client a confiance en nous.  |
|  15/03/2024  | Présentation des maquettes et de la vision globale imaginés par l'équipe pour les différentes pages de l'application. Validation des fonctionnalités à développés par page. | Notre équipe de développement et le client sommes sur la même longueur d'onde concernant les premières fonctionnalités à implémenter. Le client apprécie et valide les maquettes qui ont été réalisés, tout en demandant quelques retouches. |               
|  24/04/2024  | Présentation des fonctionnalités de base de l'application qui ont été implémentés. Recherches des potentielles pistes d'améliorations, ainsi que des nouvelles fonctionnalités à implémenter. | Le client est satisfait des fonctionnalités qui ont déjà été mise en place, ainsi que du rendu de la UI. Le client souhaiterait mettre en place un deuxième système d'inscription plus rapide via le compte Google de l'utilisateur. | 


# 2. Description du Projet

## 2.1 Contexte

## 2.2. Description du besoin 

A l'heure actuelle, la plupart des personnes qui veulent organiser un événement créer un groupe avec tout les invités sur un réseau social. Toute l'organisation est ensuite réalisée dans ce groupe entre les différents participants. Le problème de cette démarche réside dans le fait que l'organisateur de l'événement n'a pas de droits supplémentaires par rapport aux autres participant dans le groupe. N'importe qui peut donc changer les informations relatives à l'événement. 

L'organisateur est également limité par les fonctionnalités proposées par un simple chat de groupe. Il peut seulement envoyer des messages contenant les informations de l'événement et faire des sondages. Le but pour l'organisateur serait de se faciliter la vie en créant une application qui lui permettrait de créer facilement un événement et qui proposerait différentes fonctionnalités pour lui permettre de facilement gérer toutes les facettes de son événement via l'application.

Pour les participants, l'application serait utile pour obtenir les informations relatives à un événement plus simplement et rapidement. C'est également simplement un espace pratique pour l'utilisateur pour visualiser tous les événements auxquels il participe.


## 2.3. Solution imaginée avec le client 

Nous avons, en collaboration avec le client, imaginés une application qui permettrait de répondre à tous les besoins identifiés. La page principal qui est chargée lorsque l'utilisateur ouvre l'application contiendra tous les événements auxquels l'utilisateur participe. L'utilisateur pourra créer un événement via une autre page et y indiquer ses informations relatives tels que le nom, la date, le lieu, le nombre de lits disponibles et les contributions. 

Depuis la page principal, l'utilisateur pourra cliquer sur un des événements auxquels il participe pour consulter ses informations. Si l'utilisateur est l'organisateur de l'événement, il pourra également depuis cette page modifier les informations et/ou partager des invitations à l'événement. Il sera également possible de consulter une listes des invités ainsi que leurs status en dessous des informations générales de l'événement. En cliquant sur un profil, l'utilisateur accédera à une autre page reprenant les informations du profil. 

Lorsqu'un utilisateur cliquera sur une invitation lui ayant été envoyé par l'organisateur de l'événement, il sera redirigé sur une page de l'application où il devra spécifier si il souhaite être "Bob", si il souhaite occuper un lit, et quels contributions il souhaite apporter pour l'événement. 

## 2.4. Objectif / valeur ajoutée du projet pour le client 

Participant lui-même régulièrement à tout type d'événement, notre client pourra utiliser cette application afin de regrouper tous les événements auxquels il participe en un même endroit et pourra l'aider à gérer ses événements dans sa vie quotidienne. 

## 2.5. Contraintes 

Le client n'a pas posé beaucoup de contraintes. Celui-ci désire cependant que son projet sois réalisé sous forme d'application mobile et non sous forme de site web. Il souhaite également que, pour commencer, l'application soit destinée aux utilisateurs belges. 

## 2.6. Alternatives existantes

L'élément intéressant qu'apporte cette application est quel est assez unique dans ce qu'elle propose. Il existe d'autres services qui proposent des fonctionnalités similaires, mais il faudrait combiner l'utilisation de plusieurs applications différentes pour obtenir un résultat similaire à ce que cette application propose. 

Il y a donc une vraie valeur ajoutée pour l'utilisateur grâce à cette application. Cela lui permet de regrouper toutes les fonctionnalités qui lui permettent la gestion d'événements sur une et une seule interface à la place d'utiliser une application par fonctionnalité. 

## 2.7. Objectifs long terme de ce projet 

_[S'il y en a, quid du suivi, de la maintenance, du coût ?]_

L'objectif du client est de déployer cette application sur le Play Store et sur l'App store. L'application sera dans un premier temps seulement disponible en Belgique. Elle sera potentiellement adaptée plus tard pour être utilisable en France ou encore plus largement en Europe. 

## 2.8. Présentation des principes de conception UI et du Design

Le design de l'application est simple et épuré. Seules les informations nécessaires sont affichées à l'écran afin de faire en sorte de ne pas surcharger l'utilisateur. Les mêmes patterns ont été appliqués aux différents pages de l'application, afin d'assurer une certaine cohérence pour l'utilisateur lors de sa navigation dans l'application.

Les palettes de couleur, les polices, ainsi que les logos de l'application ont été repris du business plan que le client avait déjà réalisé. Ces 3 éléments sont donc des choix et des contraintes imposés par le client.