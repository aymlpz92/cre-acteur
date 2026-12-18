# Cré'Acteurs

Cré'Acteurs est un projet fictif réalisé dans le cadre de la mise en pratique de la méthode Scrum, à partir d’un contexte associatif réaliste.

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

## Documents de conception

Les documents détaillés sont regroupés dans le dossier `conception/`. Le README en est le point d'entrée.

- [Diagrammes de Quentin](conception/diagrammes_Quentin.md)
