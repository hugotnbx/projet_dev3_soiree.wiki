# Résumé coaching 2b 
```diff
+ Les utilisateurs de l'application sont identifiés et présentés dans le Wiki dans le backlog, éventuellement en utilisant des personas. 
+ Les EPIC(regroupement logique de fonctionnalités) sont définies et décrites pour le projet, un EPIC par étudiant. 
+ Les User stories des EPIC sont listées (pas encore le détail). 
+ Les EPICS s'accompagnent de maquettes pour comprendre l'application visée.
+ Le groupe a défini où il rédigera son Backlog, soit la liste des user stories. Si c'est dans un outil en dehors du wiki, il donne le lien.
```

# 1. Liste des utilisateurs

* Administrateur d'un évènement : Rôle de la personne qui a créé un évènement et qui possède les droits pour le modifier et le gérer.

* Participant à un évènement : Rôle de la personne qui a été invitée à un évènement et qui peut uniquement consulter les informations qui y sont associées.

# 2. EPICs

## EPIC 1 - Gestion du menu profil

L'objectif principal de toutes ces fonctionnalités de cet EPIC est de donner la possibilité à l'utilisateur de gérer ses données personnelles de manière simple et efficace. Cela permettra à l'utilisateur d'avoir une vue d'ensemble claire de ses données personnelles et une gestion facile de celles-ci.

## EPIC 2 - Gestion des évènements

Cet Epic comprend des fonctionnalités permettant aux utilisateurs la création, la modification et la gestion d'évènements. L'administrateur d'un évènement doit aussi pouvoir inviter d'autre utilisateurs pour lesquels les informations générales relatives à l'évènement doivent être facilement accessibles. 

##  EPIC 3 - Social

L'objectif principal de cet Epic est la gestion du social sur l'application, la gestion des amis, il permet aux utilisateurs de se chercher et de se trouver entre eux ainsi que de discuter. Il comprend aussi la gestion des notifications. 

##  EPIC 4 - Gestion de contributions

L'objectif principal de cette Epic est de pouvoir intéragir avec tout les invités pour organiser au mieux l'évènement pour éviter des conflits entre tous et éviter des surplus de nourriture ou une insuffisance. (gestion de toute les contributions).

##  EPIC 5 - API 

L’ajout d’API offre un confort supplémentaire aux utilisateurs grâce à des applications externes. Nous souhaitons offrir des fonctionnalités avancées qui permettent de compléter l’expérience qu’offre notre application en la rendant plus ludique.

## EPIC 6 - Sécurité

Garantir la sécurité et l'intégrité de l'application en mettant en place des mesures robustes pour prévenir les attaques, assurer l'authentification sécurisée des utilisateurs et permettre un signalement efficace des problèmes.

## Maquettes

![2](https://github.com/hugotnbx/projet_dev3_soiree/assets/145661967/8c13466c-8109-4b5e-b2d1-f655acfe8456)
![3](https://github.com/hugotnbx/projet_dev3_soiree/assets/145661967/1a688f6e-2e7f-4e93-9ad9-58c241dc805d)
![4](https://github.com/hugotnbx/projet_dev3_soiree/assets/145661967/7862e417-ef23-4dd7-8a8b-a90ffa0facfa)
![5](https://github.com/hugotnbx/projet_dev3_soiree/assets/145661967/e2c47e70-0c8f-4c24-9797-d8a4b5d22541)
![6](https://github.com/hugotnbx/projet_dev3_soiree/assets/145661967/4b949593-ec7d-45d2-bfb1-6bacbf56b14f)
![7](https://github.com/hugotnbx/projet_dev3_soiree/assets/145661967/9afbb509-b0d7-4f10-ad37-3f0d45039578)
![creation_event](https://github.com/hugotnbx/projet_dev3_soiree/assets/145661967/06239184-0cae-4ddb-9f53-0fa68eefd0b8)

# 3. User Stories

* US 1.1 - Création d'un profil (informations obligatoires)
> En tant qu'utilisateur, je veux pouvoir créer un profil afin d'organiser mes données personnelles.

* US 1.2 - Modifier les données obligatoires d'un profil
> En tant qu'utilisateur, je veux pouvoir modifier mon profil afin de changer mes données personnelles.

* US 1.3 - Supprimer un profil
> En tant qu'utilisateur, je veux pouvoir supprimer mon profil afin d'enlever mes données personnelles.

* US 1.4 - infos supplémentaires (carte bancaire, photo, etc)
> En tant qu'utilisateur, je veux pouvoir ajouter des informations en plus non-obligatoires afin d'ajouter plus d'inforamtion à propos de moi et de faciliter l'utiliser l'utilisation de mon application.

* US 1.5 - Changer de compte facilement
> En tant qu'utilisateur, je veux pouvoir changer de compte afin d'accéder à mon compte sur d'autres objets connectés.

* US 1.6 - Pseudo unique
> En tant qu'utilisateur je veux avoir un pseudo unique afin de pouvoir me distinguer des autres utilisateurs et d'être facilement trouvable sur l'application.

* US 1.7 - Recherche de profil
> En tant qu'utilisateur, je veux pouvoir rechercher un autre utilisateur afin de le contacter.

* US 1.8 - Connexion à un profil
> En tant qu'utilisateur, je veux pouvoir me connecter à mon compte Iziplan afin de pouvoir accéder à l'application.

* US 1.9 - Déconnexion d'un profil
> En tant qu'utilisateur, je veux pouvoir me déconnecter de mon compte Iziplan afin de pouvoir revenir à la page connexion.

* US 2.1 - Création d'un évènement
> En tant qu'utilisateur, je veux pouvoir créer un évènement afin de m'organiser pour la gestion de celui-ci.

* US 2.2 - Supprimer un évènement
> En tant qu'utilisateur et administrateur de l'évènement, je veux pouvoir supprimer un évènement que j'ai préalablement crée afin d'annuler l'occurrence de celui-ci.

* US 2.3 - Consulter les évènements auxquels je participe 
> En tant qu'utilisateur, je veux pouvoir visualiser tous les évènements auxquels je participe sur une page afin de les retrouver facilement et rapidement.

* US 2.4 - Ouvrir la page vers un évènement en particulier
> En tant qu'utilisateur, je veux pouvoir cliquer sur un évènement afin d'accéder à sa page dédiée.

* US 2.5 - Ajout des informations générales sur l'évènement
> En tant qu'utilisateur et administrateur de l'évènement, je veux pouvoir ajouter des informations générales à propos de l'évènement afin de communiquer les détails aux invités.

* US 2.6 - Modifier les informations générales de l'évènement
> En tant qu'utilisateur, je veux pouvoir modifier les informations générales à propos de l'évènement afin de mettre à jour certains détails pour les invités.

* US 2.7 - Partager des invitations à l'évènement
> En tant qu'utilisateur et administrateur de l'évènement, je veux pouvoir envoyer des invitations à d'autres utilisateurs afin qu'ils puissent rejoindre mon évènement.

* US 2.8 - Consulter les informations générales relatives à l'évènement
> En tant qu'utilisateur, je veux pouvoir consulter les informations générales relatives à l'évènement afin de prendre connaissance des détails de l'évènement.

* US 2.9 - Dresser une liste des besoins de l'évènement
> En tant qu'utilisateur et administrateur de l'évènement, je veux pouvoir dresser une liste des besoins de l'évènement afin que les invités sachent ce qu'ils doivent apporter.

* US 2.10 - Consulter une liste des participants de l'événement
> En tant qu'utilisateur et organisateur, je veux avoir la possibilité de consulter une liste des participants à un événement spécifique afin de connaître les personnes présentes.

* US 2.11 - Consulter une liste des BOBS (pop-up demande)
> En tant qu'utilisateur et organisateur, je souhaite pouvoir consulter une liste des BOBS (conducteurs sobres) disponibles, avec un pop-up qui demande si une personne accepte d'être bob afin d'offrir aux participants de s'arranger entre eux.

* US 2.12 - Album photos
> En tant qu'utilisateur, je veux pouvoir consulter un album photos de la soirée, afin de me remémorer les moments forts capturés pendant l'événement.

* US 2.13 - Notifications
> En tant qu'utilisateur, je veux recevoir des notifications en temps réel concernant les invitations et les changements d'informations à la soirée afin d'être tenu à jour des dernières nouvelles.

* US 2.14 - Rôles participants
> En tant que participant, je souhaite pouvoir choisir un rôle afin de participer activement à l’évènement.

* US 2.15 - Gestion des lits
> En tant qu'organisateur, je souhaite avoir la possibilité de gérer les disponibilités des lits pour les participants qui souhaitent rester loger après la soirée.

* US 2.16 - Log des soirées
> En tant qu'utilisateur, je veux pouvoir consulter un log des soirées passées, avec des informations telles que la date, le lieu et les participants afin de suivre les événements passés et d'avoir une trace.

* US 2.17 - Confirmations pour l'hôte
> En tant qu'organisateur, je souhaite recevoir des confirmations de participation des invités afin de permettre une meilleure planification et organisation de la soirée.

* US 2.18 - Rejoindre un événement
> En tant qu'utilisateur, je souhaite pouvoir accéder à une page me permettant de rejoindre un événement auquel j'ai été invité afin d'être officiellement repris parmi les participants de celui-ci.

* US 3.1 - Ajouter un utilisateur en ami
> En tant qu'utilisateur, je veux pouvoir ajouter un autre utilisateur à ma liste d'amis afin d’interagir avec lui.

* US 3.2 - Supprimer un utilisateur de sa liste d'amis
> En tant qu'utilisateur, je veux pouvoir supprimer un utilisateur de ma liste d'amis afin de ne plus l’avoir dans la liste des amis.

* US 3.3 - Consulter sa liste d'amis
> En tant qu'utilisateur, je veux pouvoir consulter ma liste d'amis afin de voir mes amis.

* US 3.4 - Faire une recherche pour trouver un utilisateur
> En tant qu'utilisateur, je veux pouvoir effectuer une recherche afin de trouver un autre utilisateur.

* US 3.5 - Notifications
> En tant qu'utilisateur, je veux recevoir des notifications liées aux autres utilisateurs et aux soirées qui m'intéresses afin de rester aux courants des dernières informations.

* US 3.6 - Bloquer un user 
> En tant qu'utilisateur, je veux pouvoir bloquer un autre utilisateur pour restreindre son accès à mon profil afin de protéger ma vie privée.

* US 3.7 - Chat
> En tant qu'utilisateur, je veux pouvoir discuter avec d'autres utilisateurs via un système de chat.

* US 3.8 - Log des discussions
> En tant qu'utilisateur, je veux pouvoir consulter un journal des discussions pour retrouver mes conversations passées.

* US 3.9 - Photos en différée
> En tant qu'utilisateur, je veux pouvoir partager des photos en différé sur la plateforme afin de garder les bons souvenirs avec mes amis.

* US 3.10 - Notifications
> En tant qu'utilisateur, je veux recevoir des notifications pour les interactions et les activités importantes sur la plateforme.

* US 4.1 - Ajout à la liste de contributions (nourritures ,argent)
> En tant que utilisateur, je souhaite pouvoir ajouter des éléments à la liste de contributions afin de pouvoir organiser l'événement avec tout les invités.

* US 4.2 - Répartition (tricount)
> En tant qu'utilisateur, je souhaite pouvoir repartir des personnes pour chaque objets dans la liste affin que tout le monde paie ou s'investissent de la même manière dans l'événement.

* US 4.3 - Modification de la liste de contribution
> En tant qu'utilisateur et administrateur de la soirée, je souhaite pouvoir modifier la liste de contribution afin de pouvoir y ajouter ou supprimer des éléments.

* US 4.4 - Covoiturage
> En tant qu'utilisateur, je souhaite pouvoir collaborer avec les invités pour faire du covoiturage afin de ne pas venir avec plein de voiture. 

* US 4.5 - Log des contributions 
> En tant qu'utilisateur, je souhaite apercevoir pour chaque événement les différentes contributions que j'ai afin de ne pas oublier de contribuer a l'événement.

* US 4.6 - Notifications
> En tant qu'utilisateur, je souhaite recevoir une notification pour me rappeler de ramener une chose pour l'événement afin de ne pas l'oublier.

* US 5.1 – Spotify
> En tant qu'utilisateur, je veux pouvoir intégrer la fonctionnalité Spotify afin de créer des playlists personnalisées et collaboratives pour mes soirées, offrant ainsi une expérience musicale immersive et adaptée à l'ambiance souhaitée.

* US 5.2 - Google Maps
> En tant qu'utilisateur, je veux pouvoir utiliser Google Maps afin de localiser facilement les événements et les lieux de soirées, améliorant la facilité de navigation et permettant une planification efficace des déplacements.

* US 5.3 - Google Drive [photos]
> En tant qu'utilisateur, je veux pouvoir utiliser Google Drive pour stocker et partager des photos liées aux soirées, afin de créer un album visuel collaboratif et de conserver des souvenirs partagés avec les participants.

* US 5.4 – Instagram
> En tant qu'utilisateur, je veux pouvoir intégrer Instagram afin de partager des moments visuels instantanés de mes soirées, facilitant le partage social et offrant une plateforme visuelle pour promouvoir les événements.

* US 5.5 - Fonctionnalité de création de compte SSO (via Google, Facebook, ...)
> En tant qu'utilisateur, je veux pouvoir créer un compte de manière simplifiée via des plateformes comme Google et Facebook, afin de faciliter l'inscription, d'améliorer la sécurité des comptes et de favoriser une intégration sociale avec mes contacts existants.

* US 5.6 - Redirection sur une banque pour le paiement
> En tant qu'utilisateur, je souhaite être redirigé vers ma banque afin de faire des paiement et des virements grâce à l'application et de manière sécurisé.

* US 6.1 - Pas de surcharge d’user (DDOS)
> En tant qu'utilisateur, je veux que l'application soit protégée contre les attaques de type DDOS afin d'assurer une disponibilité constante et d'éviter toute surcharge nuisible.

* US 6.2 - Authentification 2 facteurs
> En tant qu'utilisateur, je veux avoir la possibilité d'activer l'authentification à deux facteurs afin de renforcer la sécurité de mon compte et prévenir l'accès non autorisé.

* US 6.3 - Pseudo et compte lié au numéro de téléphone
> En tant qu'utilisateur, je veux que mon compte soit lié à mon numéro de téléphone afin de renforcer la sécurité et permettre l'identification précise des utilisateurs, tout en utilisant des pseudonymes pour protéger ma vie privée.

* US 6.4 - Report de bug
> En tant qu'utilisateur, je veux avoir la possibilité de signaler efficacement les bugs et les problèmes rencontrés dans l'application afin d'améliorer la stabilité et la qualité du service.

* US 6.5 - Signalement d'un utilisateur
> En tant qu'utilisateur, je veux pouvoir signaler des comportements inappropriés ou des utilisateurs en violation des règles communautaires afin de maintenir un environnement sécurisé et respectueux au sein de l'application.