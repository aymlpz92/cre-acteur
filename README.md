# Cré'Acteurs

Cré'Acteurs est un projet fictif réalisé dans le cadre de la mise en pratique de la
méthode Scrum, à partir d’un contexte associatif réaliste.

L’application imaginée vise à faciliter la gestion des activités d’une association, des inscriptions et des demandes de réservation. Elle prévoit également la gestion des missions, des salles et du matériel, avec des fonctionnalités adaptées aux différents rôles.

La première version se concentrera sur la consultation des activités, l’inscription des participants et les demandes de réservation de salles.

## Périmètre du projet

Les principales fonctionnalités prévues sont :

- consulter les activités et leurs détails ;
- s'inscrire à une activité, avec ou sans compte personnel ;
- créer et organiser des activités et leurs missions ;
- demander une réservation de salle, soumise à validation ;
- à terme, gérer les espaces, le matériel et les demandes de prêt.

## Rôles

- **Utilisateur** : consulte les activités, s'y inscrit et peut effectuer des demandes.
- **Bénévole** : participe à l'organisation, crée des activités et gère les missions selon ses droits.
- **Ancien** : dispose de droits d'administration supplémentaires, notamment pour valider les demandes et gérer les espaces et le matériel.

## Organisation du projet

### Choix de la méthode Scrum

Nous avons privilégié la méthode Scrum afin de structurer notre projet autour de cycles de développement courts et itératifs. Cette organisation nous permet de définir des objectifs clairs pour chaque Sprint, de prioriser les fonctionnalités et de suivre régulièrement notre progression. Les différents événements Scrum favorisent également la communication, la collaboration et l'amélioration continue. Bien que Kanban soit une alternative intéressante pour gérer un flux de tâches continu, Scrum nous semble plus adapté à notre projet, car il offre un cadre permettant de planifier, développer et évaluer progressivement les fonctionnalités en ayant des livrables de manière régulière.

### Semaine type

Voici une semaine type que nous souhaitons mettre en place pour ce projet :

![semaine-type.svg](conception/asset/semaine-type.svg)

### Responsabilités des membres de l'équipe

- **Développeur** : Responsable de la réalisation technique du projet. Il participe à la planification des Sprints, développe les fonctionnalités, effectue les tests et veille à la qualité du code. Il collabore avec les autres membres de l'équipe pour atteindre les objectifs du Sprint.

- **Product Owner** : Responsable de la vision du produit et de la maximisation de sa valeur. Il recueille les besoins des utilisateurs, définit et priorise les fonctionnalités dans le Product Backlog et s'assure que le produit répond aux attentes des parties prenantes.

- **Scrum Master** : Responsable de la bonne compréhension et de l'application du cadre Scrum. Il facilite les événements Scrum, aide l'équipe à résoudre les obstacles rencontrés et favorise la communication ainsi que l'amélioration continue. Il veille à ce que l'équipe puisse travailler efficacement sans être son supérieur hiérarchique.

#### Distribution des responsabilités

Au cours des trois Sprints, les responsabilités de Product Owner et de Scrum Master seront redistribuées entre les membres de l'équipe afin que chacun puisse expérimenter ces différentes fonctions et mieux comprendre leur importance dans le déroulement du projet.

### Objectif du premier sprint

L'objectif du premier sprint est de développer les fonctionnalités prioritaires afin d'avoir une première version présentable au client. Ainsi, nous avons prévu de développer :

- une première version de la consultation des activités
- une première version de la consultation des détails d'une activité
- une première version de l'inscription à une activité
- une première version de la réservation d'espace

## Diagramme de cas d'utilisation

```plantuml
@startuml
left to right direction
:Visiteur: as V
:Utilisateur: as U
:Bénévole: as B
:Ancien: as A

A -left-|> B
B -left-|> U
U -left-|> V

rectangle Cre'Acteur {
    usecase "Consulter la liste d'activités" as CONSULTATION
    usecase "Consulter les détails d'une activité" as DETAILS
    usecase "S'inscrire à une activité" as INSCRIPTION
    usecase "Réserver un espace" as RESERVATION
    usecase "Créer un compte" as CREATION_COMPTE
    usecase "Se connecter" as CONNEXION
    usecase "Ajouter un utilisateur en Bénevole" as BENEVOLE
    usecase "Ajouter un Bénévole en Ancien" as ANCIEN
    usecase "Supprimer le rôle d'une personne" as SUPPRESSION
    usecase "Créer une activité" as CREATION_ACTIVITE
    usecase "Créer un compte invité" as INVITE
    usecase "Créer une mission" as CREATION_MISSION
    usecase "Administrer les espaces et le matériel" as ADMINISTRATION
    usecase "Créer une demande" as DEMANDE
    usecase "Gérer les demandes de matériel" as GESTION_DEMANDES
}

V --> CONSULTATION
V --> DETAILS
V --> CREATION_COMPTE

U --> INSCRIPTION
U --> RESERVATION
U --> CONNEXION
U --> DEMANDE

B --> BENEVOLE
B --> CREATION_ACTIVITE
B --> INVITE
B --> GESTION_DEMANDES

A --> ANCIEN
A --> SUPPRESSION
A --> ADMINISTRATION
@enduml
```
![Diagramme de cas d'utilisation.png](conception/asset/Diagramme%20de%20cas%20d%27utilisation.png)

## Diagramme d'architecture
```plantuml
@startuml
left to right direction

actor "Client" as Client

Component Cre'Acteur {
[Frontend] AS FRONT

}

Component Backend {
[Service Utilisateur] as USER
[Service Activite] as ACTIVITE
[Service Réservation] as RESERVATION
[Service Administration] as ADMIN
}

node "Bases de données"{
database "Base de données" as BDD
}


Client ..> FRONT : Requête HTTP

FRONT --> USER : Inscription/Connexion
FRONT --> ACTIVITE : Consulter les activités, voir les détails, s'y inscrire
FRONT --> RESERVATION : Réserver un espace, du matériel
FRONT --> ADMIN : Administration des espaces, du matériel, gestion des rôles


USER --> BDD
ACTIVITE --> BDD
RESERVATION --> BDD
ADMIN --> BDD


@enduml
```
![Diagramme d'architecture.png](conception/asset/Diagramme%20d%27architecture.png)

## MCD et MLD

### MCD
![MCD.png](conception/asset/MCD.png)

### MLD
![MLD.png](conception/asset/MLD.png)

## Documents de conception

Les documents détaillés sont regroupés dans le dossier `conception/`. Le README en est le point d'entrée.

- [Compte rendu de l'entretien client](conception/Compte_rendu_de_l'entretien_Client.md)
- [Diagrammes d'Aymeric](conception/diagrammes_Aymeric.md)
- [Diagrammes de Quentin](conception/diagrammes_Quentin.md)
- [Diagrammes de Théo](conception/diagrammes_Théo.md)


## Diagramme d'architecture

```plantuml
@startuml
left to right direction

actor "Client" as Client

Component Cre'Acteur {
	[Frontend] AS FRONT
        
}

Component Backend {
    [Service Utilisateur] as USER
    [Service Activite] as ACTIVITE
    [Service Réservation] as RESERVATION
    [Service Administration] as ADMIN
}

node "Bases de données"{
	database "Base de données" as BDD
}


Client ..> FRONT : Requête HTTP

FRONT --> USER : Inscription/Connexion
FRONT --> ACTIVITE : Consulter les activités, voir les détails, s'y inscrire
FRONT --> RESERVATION : Réserver un espace, du matériel
FRONT --> ADMIN : Administration des espaces, du matériel, gestion des rôles


USER --> BDD 
ACTIVITE --> BDD 
RESERVATION --> BDD 
ADMIN --> BDD 


@enduml
```
![Diagramme d'architecture.png](conception/asset/Diagramme%20d%27architecture.png)
