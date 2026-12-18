# Diagrammes de Quentin

## Diagramme de cas d'utilisation

```plantuml
@startuml
left to right direction

:Utilisateur: as U
:Bénévole: as B
:Ancien: as A

A -left-|> B
B -left-|> U

rectangle Cré'Acteurs {
    usecase "S'inscrire à une activité" as Inscrire
    usecase "Inscrire des amis à une activité" as Amis
    
}

U ..> Inscrire
Inscrire <.left. Amis : <<extend>>
@enduml
```
![Diagramme de cas d'utilisation Quentin.png](asset/Diagramme%20de%20cas%20d%27utilisation%20Quentin.png)

## Diagramme de sequence

```plantuml
@startuml
title Inscription à une activité
actor Utilisateur
participant Ordinateur
participant Écran
participant Interface
participant Contrôleur
participant Service
participant Activite
participant Participant
participant Réservation

Utilisateur -> Ordinateur: connexion(email, mot_de_passe)
Ordinateur -> Interface: afficherActivitesAVenir()
activate Interface
Interface -> Contrôleur
activate Contrôleur
Contrôleur -> Service: afficherActivitesAVenir()
activate Service
Service -> Activite: afficherActivitesAVenir()
activate Activite
Activite --> Service: List<Activite>
deactivate Activite
Service --> Contrôleur: listeActivites
deactivate Service
Contrôleur --> Interface
deactivate Contrôleur
Interface --> Écran: affichage
Écran --> Utilisateur: affichage

Utilisateur -> Ordinateur: selectionActivite()
Ordinateur -> Interface: selectionActivite()
Interface -> Contrôleur
activate Contrôleur
Contrôleur -> Service: selectionActivite(Activite)
activate Service
Service -> Contrôleur: demandeInfos()
deactivate Service
Contrôleur -> Interface: demandeInfos()
deactivate Contrôleur
Interface --> Écran: affichage demande d'infos
Écran --> Utilisateur: affichage demande d'infos

Utilisateur -> Ordinateur: remplissageFormulaire(nombre_participants)
Ordinateur -> Interface: formulaire()
Interface -> Contrôleur
activate Contrôleur
Contrôleur -> Service: envoiInfos(nom, prenom, nombre_participants)
activate Service
Service -> Participant: creerParticipants(nom, prenom)
activate Participant
Participant --> Service: Participant
deactivate Participant
Service -> Réservation: reservationActivite(Activite,List<Participant>)
activate Réservation
Réservation --> Service: true
deactivate Réservation
Service --> Contrôleur: true
deactivate Service
Contrôleur --> Interface: true
deactivate Contrôleur
Interface --> Écran: affichage réservation en attente
deactivate Interface
Écran --> Utilisateur: affichage réservation en attente
@enduml
```
![Diagramme de sequence Quentin.png](asset/Diagramme%20de%20sequence%20Quentin.png)