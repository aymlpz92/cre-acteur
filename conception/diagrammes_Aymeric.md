# Diagramme pour la consultation des détails d'une activité


## Diagramme de cas d'utilisation

![Diagramme_usecase_details-activites.png](asset/Diagramme_usecase_details-activites.png)

```plantuml
@startuml

left to right direction

:Utilisateur: as U
:Bénévole: as B
:Ancien: as A

A -left-|> B
B -left-|> U

rectangle Cré'Acteurs {
    usecase "Consulter la liste des activités" as CONSULTER
    usecase "Voir les détails d'une activité" as DETAILS
    
}

U ..> CONSULTER
CONSULTER <.. DETAILS : <<extend>>


@enduml
```


## Diagramme de séquence

![diagramme_sequence_details-activite.png](asset/diagramme_sequence_details-activite.png)

```plantuml
@startuml

title Consulter les détails d'une activité

actor Utilisateur as USER

participant Application as APP
participant ActiviteController as CONTROLLER
participant ActiviteService as SERVICE
participant ActiviteRepository as REPOSITORY

USER -> APP: souhaite consulter la liste des activités à venir
APP -> CONTROLLER: GET/api/activites
CONTROLLER -> SERVICE: recupererActivitesAVenir()
SERVICE -> REPOSITORY: recupererActivitesAVenir()
REPOSITORY -> SERVICE : activites en base
SERVICE -> CONTROLLER: List<Activites>
CONTROLLER -> APP : Liste d'activites
APP -> USER: affiche les activités à venir

USER -> APP: souhaite consulter les détails d'une activité
APP -> CONTROLLER: GET/api/activites/details/idActivite
CONTROLLER -> SERVICE: recupererDetailsActivite()
SERVICE -> REPOSITORY: recupererDetailsActivite()
REPOSITORY -> SERVICE : détails de l'activité en base
SERVICE -> CONTROLLER: ActiviteDetailsDTO
CONTROLLER -> APP : ActiviteDetailsDTO
APP -> USER: affiche les détails de l'activité

@enduml
```