# Diagrammes de Theo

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
usecase "Réserver un espace" as Réserver
}
U ..> Réserver
@enduml
```
![Diagramme de cas d'utilisation Theo.png](asset/Diagramme%20de%20cas%20d%27utilisation%20Theo.png)
## Diagramme de sequence

```plantuml
@startuml
title Réservation d'un espace

actor Utilisateur
participant Ordinateur
participant Écran
participant Interface
participant Contrôleur
participant Service
participant Espace
participant Réservation


Utilisateur -> Ordinateur: connexion(email, mot_de_passe)
Ordinateur -> Interface: afficherEspacesDisponibles()
activate Interface

Interface -> Contrôleur: afficherEspacesDisponibles()
activate Contrôleur

Contrôleur -> Service: afficherEspacesDisponibles()
activate Service

Service -> Espace: rechercherEspacesDisponibles()
activate Espace
Espace --> Service: List<Espace>
deactivate Espace

Service --> Contrôleur: listeEspaces
deactivate Service

Contrôleur --> Interface: listeEspaces
deactivate Contrôleur

Interface --> Écran: affichage des espaces
Écran --> Utilisateur: affichage des espaces

Utilisateur -> Ordinateur: selectionEspace()
Ordinateur -> Interface: selectionEspace()

Interface -> Contrôleur: selectionEspace(Espace)
activate Contrôleur

Contrôleur -> Service: selectionEspace(Espace)
activate Service

Service --> Contrôleur: demandeInfosReservation()
deactivate Service

Contrôleur --> Interface: demandeInfosReservation()
deactivate Contrôleur

Interface --> Écran: affichage formulaire
Écran --> Utilisateur: demande date et horaires

Utilisateur -> Ordinateur: remplirFormulaire(date, heure_debut, heure_fin)
Ordinateur -> Interface: envoyerFormulaire()

Interface -> Contrôleur: reserverEspace(Espace, date, heure_debut, heure_fin)
activate Contrôleur

Contrôleur -> Service: verifierDisponibilite(Espace, date, heure_debut, heure_fin)
activate Service

Service -> Espace: estDisponible(date, heure_debut, heure_fin)
activate Espace

Espace --> Service: disponibilite
deactivate Espace

alt Espace disponible

    Service -> Réservation: creerReservation(Utilisateur, Espace, date, heure_debut, heure_fin)
    activate Réservation

    Réservation --> Service: Reservation
    deactivate Réservation

    Service --> Contrôleur: reservationConfirmee
    Contrôleur --> Interface: reservationConfirmee

    Interface --> Écran: affichage confirmation
    Écran --> Utilisateur: réservation confirmée

else Espace indisponible

    Service --> Contrôleur: espaceIndisponible
    Contrôleur --> Interface: espaceIndisponible

    Interface --> Écran: affichage erreur
    Écran --> Utilisateur: espace déjà réservé

end

deactivate Service
deactivate Contrôleur
deactivate Interface

@enduml
```
![Diagramme de sequence Theo.png](asset/Diagramme%20de%20sequence%20Theo.png)

