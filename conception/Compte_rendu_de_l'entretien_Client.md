# Compte rendu de l'entretien Client

## 1. Objet du produit

L'application Cré'Acteurs doit faciliter la gestion des activités, des bénéActivitees, des missions, des salles, du matériel et des inscriptions pour l'association.

Les principaux besoins exprimés sont :

- rendre les activités visibles et permettre leur consultation
- permettre l'inscription des participants
- organiser les missions des bénéActivitees
- réserver des salles et du matériel
- gérer les rôles utilisateurs
- centraliser les informations dans une interface d'administration

## 2. Utilisateurs et rôles

### 2.1 Utilisateur

L'utilisateur est le statut attribué par défaut lors d'une inscription classique.

Il peut notamment :

- consulter les activités
- s'inscrire à une activité
- effectuer une demande (réservation de salle, réservation de matériel, demande pour devenir bénéActivitee, etc.)

### 2.2 BénéActivitee

Le bénéActivitee dispose des droits de l'utilisateur et peut en plus :

- créer une activité
- devenir référent de l'activité qu'il crée ou en affecter un référent
- s'affecter lui-même à une mission
- attribuer le rôle de bénéActivitee à un autre utilisateur
- créer un compte invité pour une personne tierce
- gérer l'organisation opérationnelle des activités auxquelles il participe

Le bénéActivitee ne peut pas :

- affecter un autre bénéActivitee ou un ancien à une mission
- attribuer le rôle d'ancien
- retirer le rôle de bénéActivitee à un autre bénéActivitee
- valider une réservation de salle ou de matériel
- gérer l'administration des espaces et du matériel

### 2.3 Ancien

L'ancien dispose des droits les plus étendus.

Il peut notamment :

- attribuer le rôle d'ancien à un autre utilisateur
- attribuer le rôle de bénéActivitee à un autre utilisateur
- supprimer un rôle d'un autre utilisateur
- affecter un ancien ou un bénéActivitee à une mission
- valider les réservations (espaces, matériel)
- administrer les espaces et le matériel
- consulter et exploiter les informations nécessaires à la gestion de l'association

## 3. Inscription des utilisateurs

### 3.1 Inscription avec compte

Toute personne peut remplir un formulaire d'inscription classique.

Après inscription, la personne dispose d'un compte avec le rôle **utilisateur**.

Les informations obligatoires sont :

- nom
- prénom
- adresse e-mail
- adresse postale
- numéro de téléphone

Une personne peut ensuite obtenir un rôle de bénéActivitee ou d'ancien selon les modalités décrites précédemment.

### 3.2 Inscription sans compte

Une personne peut être inscrite sans avoir accès à un compte applicatif.

Dans ce cas :

- le bénéActivitee ou l'ancien crée un compte invité
- l'inscription est effectuée par téléphone ou directement sur place
- le compte est créé au nom de la personne tierce
- la personne tierce ne possède pas de mot de passe ni d'accès à ce compte
- le compte invité sert principalement à inscrire la personne à une activité ou à la rattacher à une réservation

## 4. Organisation des missions

Les missions ne font pas l'objet d'un roulement automatique. Elles sont organisées en fonction des besoins des activités.

Les règles d'affectation sont :

- un ancien peut affecter un ancien ou un bénéActivitee à une mission
- un bénéActivitee peut uniquement s'affecter lui-même à une mission
- un bénéActivitee peut consulter les missions disponibles et choisir celles auxquelles il souhaite participer
- la personne désignée comme référent d'une activité est responsable de la détermination des missions nécessaires à son organisation

Les missions découlant des assemblées générales ou des pratiques associatives actuelles peuvent continuer à être organisées manuellement dans l'application.

## 5. Activités

### 5.1 Création

La création d'une activité est réservée aux bénéActivitees et aux anciens.

Lorsqu'un bénéActivitee ou un ancien crée une activité :

- il devient automatiquement le référent de cette activité s'il n'en a pas désigné un
- il peut déterminer les missions nécessaires
- il peut sélectionner les espaces nécessaires
- il peut établir la date, l'heure et les places disponibles

### 5.2 Fiche d'une activité

Une fiche d'activité doit contenir les informations suivantes :

- nom de l'activité
- description
- espace demandé
- date
- heure de début
- heure de fin
- nombre de places disponibles
- nombre de personnes inscrites
- nombre de places restantes
- nom du référent
- liste des participants
- liste des missions associées (visibles par les bénéActivitees)
- état de l'activité

La capacité disponible doit être recalculée à chaque inscription ou désinscription.

### 5.3 Inscription à une activité

L'inscription à une activité est accessible :

- aux personnes disposant d'un compte
- aux utilisateurs
- aux personnes inscrites via un compte invité créé par un bénéActivitee ou un ancien

Les inscriptions peuvent être réalisées :

- directement depuis l'application
- par téléphone, avec création d'un compte invité
- sur place, par un bénéActivitee ou un ancien

Lorsque toutes les places sont occupées, l'activité ne doit plus accepter de nouvelles inscriptions.

### 5.4 Différence entre activité et réservation

Une activité est un événement organisé par l'association. Elle comprend généralement :

- un référent
- une date et une heure
- une capacité
- des participants
- des missions
- une ou plusieurs réservations nécessaires

Une réservation est une affectation d'une ressource dans le temps. Elle peut concerner :

- une salle utilisée pour une activité
- une salle utilisée pour une réunion ou une répétition
- du matériel utilisé pour une activité ou un autre besoin

Une réservation peut donc exister sans être directement liée à une activité.

## 6. Réservation de salles

Toute personne inscrite avec un compte peut demander une réservation de salle.

Une demande comprend :

- la salle demandée
- la date
- l'heure de début
- l'heure de fin
- la durée
- la capacité nécessaire
- la liste des participants
- le motif de la réservation
- l'activité concernée, lorsque la réservation est liée à une activité
- le demandeur
- l'état de la demande

Les demandes passent par un processus de validation :

1. l'utilisateur, bénéActivitee ou ancien crée une demande
2. la demande apparaît dans l'interface de validation
3. un ancien vérifie les informations
4. l'ancien accepte ou refuse la demande
5. une notification est envoyée par e-mail au demandeur
6. le résultat et l'historique sont visibles sur une page de suivi dans l'application

Les salles sont réservées pour une durée déterminée. Toute demande ne doit pas être mise en conflit avec une réservation déjà validée.

## 7. Réservation de matériel

Le prêt de matériel peut être demandé par toute personne inscrite disposant d'un compte.

Une demande comprend :

- le matériel demandé
- l'espace auquel appartient le matériel
- la date de début
- la date de fin
- la durée
- la quantité
- la capacité ou les caractéristiques utiles selon le matériel
- la liste des participants, lorsqu'elle est pertinente
- le motif du prêt
- l'activité concernée, lorsqu'elle est connue
- le demandeur
- l'état de la demande

La demande suit la même logique de validation qu'une réservation de salle :

1. création de la demande
2. vérification par un ancien
3. acceptation ou refus
4. notification par e-mail
5. consultation du résultat sur une page de suivi dans l'application

Le rôle de bénéActivitee n'est pas nécessaire pour emprunter du matériel. La personne demandant le prêt doit cependant être identifiée et disposer des informations obligatoires du compte.

## 8. Gestion du matériel

Le matériel est géré depuis une page d'administration.

Cette page est réservée aux anciens.

Elle permet notamment :

- d'ajouter du matériel
- de modifier les informations d'un équipement
- d'associer un matériel à un espace
- de consulter les quantités disponibles
- de consulter les demandes de prêt
- de suivre les réservations
- d'identifier les matériels indisponibles

L'ajout de matériel est lié à un espace et constitue une priorité faible.

## 9. Gestion des espaces

Les espaces sont gérés depuis la même page d'administration ou depuis une section dédiée accessible aux anciens.

Les anciens peuvent :

- ajouter un nouvel espace
- modifier un espace existant
- consulter les informations liées à l'espace
- associer du matériel à cet espace
- consulter les salles disponibles
- suivre les réservations réalisées dans l'espace

L'ajout de nouveaux espaces est une fonctionnalité nécessaire à moyen terme, mais non prioritaire dans la première version.

## 10. Notifications

Les notifications doivent être envoyées dans deux espaces :

1. par e-mail
2. dans une page récapitulative de l'application.

Les principales notifications concernent :

- la création d'une activité
- l'inscription à une activité
- l'affectation ou l'auto-affectation à une mission
- la création d'une demande de réservation
- la validation ou le refus d'une réservation
- la validation ou le refus d'une demande de prêt
- toute modification affectant une activité ou une réservation

La page récapitulative doit permettre à l'utilisateur de consulter :

- les activités auxquelles il est inscrit
- les missions qui lui sont attribuées
- les missions auxquelles il s'est affecté
- ses demandes de réservation
- ses demandes de matériel
- les décisions prises par les anciens

## 12. Priorisation des fonctionnalités

### Priorité haute

- consulter la liste des activités
- consulter le détail d'une activité
- s'inscrire à une activité
- réserver une salle.

### Priorité intermédiaire

- inscription et connexion
- gestion des rôles
- création d'une activité
- création d'un compte invité
- gestion des missions

### Priorité faible

- ajouter des espaces
- ajouter du matériel
- gérer les réservations de matériel.

## 13. Périmètre de la première version

La première version doit au minimum permettre :

1. de consulter les activités
2. de consulter une fiche d'activité
3. de s'inscrire à une activité
4. de réserver une salle
5. de gérer les validations effectuées par les anciens
6. de recevoir les notifications nécessaires
7. de consulter les résultats via la page de suivi

La réservation de salle doit être disponible à l'issue du projet.

La gestion complète des espaces, du matériel et des prêts constitue une extension importante du système et doit être intégrée selon les disponibilités du projet.

## 14. Synthèse des règles fonctionnelles

| Domaine | Règle retenue |
| --- | --- |
| Profil par défaut | Utilisateur |
| Rôle bénéActivitee | Attribué par un ancien ou un bénéActivitee |
| Rôle ancien | Attribué uniquement par un ancien |
| Affectation ancienne | Un ancien peut affecter un ancien ou un bénéActivitee |
| Affectation bénéActivitee | Un bénéActivitee peut uniquement s'affecter lui-même |
| Inscription obligatoire | Nom, prénom, e-mail, adresse, téléphone |
| Compte invité | Créé par un bénéActivitee ou un ancien, sans accès pour la tierce personne |
| Créateur d'activité | Référent à désigner, sinon désignation automatique |
| Création d'activité | Ancien ou bénéActivitee |
| Inscription activité | Comptes utilisateurs et comptes invités |
| Réservation salle | Demande accessible aux personnes inscrites ; validation par un ancien |
| Réservation matériel | Demande accessible aux personnes inscrites ; validation par un ancien |
| Durée et capacité | Obligatoires dans une réservation |
| Liste des participants | À prévoir dans les réservations concernées |
| Notifications | E-mail et récapitulatif dans l'application |
| Administration | Gestion des espaces et du matériel via une page d'administration réservée aux anciens |

## 15. Conclusion

La solution retenue repose sur trois profils principaux : utilisateur, bénéActivitee et ancien. Les anciens disposent de capacités de gouvernance et de validation, les bénéActivitees prennent en charge les actions opérationnelles, et les utilisateurs peuvent consulter les activités et effectuer des demandes.

Le modèle distingue nettement les activités, les missions, les réservations de salles et les réservations de matériel. Les demandes sensibles sont validées par un ancien. Les utilisateurs sont informés par e-mail ainsi que depuis une page de suivi dans l'application.
