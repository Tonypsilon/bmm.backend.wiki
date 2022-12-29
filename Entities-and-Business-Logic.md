# Entities

## ER diagram
```mermaid
classDiagram
direction BT
class Season
Season : Long 🆔
Season : String name
Season : SeasonStage stage
class Organization
Organization : Long 🆔
Organization : Long seasonId 🔑
Organization : String name
Organization : Set<OrganizationMember> organizationMembers
Organization --|> Season
class Club
Club : Long 🆔
Club : String name
Club : Integer zps
Club : Boolean active
class Division
Division : Long 🆔
Division : String name
Division : Integer level
Division : Integer numberOfBoards
Division : Long seasonId 🔑
Division --|> Season
class OrganizationMember
OrganizationMember: Long 🆔
OrganizationMember: Long clubId 🔑
OrganizationMember: Organization organization
OrganizationMember --|> Organization
OrganizationMember --|> Club
class ParticipationEligibility
ParticipationEligibility : Long 🆔 
ParticipationEligibility : Long seasonId 🔑 
ParticipationEligibility : Long clubId 🔑 
ParticipationEligibility : String forename
ParticipationEligibility : String surname
ParticipationEligibility : Integer pkz
ParticipationEligibility : Optional Integer dwz
ParticipationEligibility --|> Season
ParticipationEligibility --|> Club
class Team
Team : Long 🆔
Team : Long organizationId 🔑
Team : Integer number
Team : Optional Long divisionId 🔑
Team --|> Organization
Team --|> Division
class TeamCaptain
TeamCaptain : Long 🆔
TeamCaptain : Long teamId 🔑
TeamCaptain : String emailAddress
TeamCaptain : String phoneNumber
TeamCaptain : String forename
TeamCaptain : String surname
TeamCaptain --|> Team
class Participant
Participant : Long 🆔
Participant : Long teamId 🔑
Participant : Long participationEligibilityId 🔑
Participant : Integer number
Participant --|> ParticipationEligibility
Participant --|> Team
class Matchday
Matchday : Long 🆔
Matchday : Long divisionId 🔑
Matchday : String date
Matchday : Integer round
Matchday --|> Division
class Referee
Referee : Long 🆔
Referee : Long seasonId 🔑
Referee : String forename
Referee : String surname
Referee : String emailAddress
Referee --|> Season
class Match
Match : Long 🆔
Match : Long matchdayId 🔑
Match : Long homeTeamId 🔑
Match : Long awayTeamId 🔑
Match : Optional String date
Match : Integer homeTeamPoints
Match : Integer awayTeamPoints
Match : Optional Integer  overruledHomeBoardHalfPoints
Match : Optional Integer  overruledAwayBoardHalfPoints
Match : Optional Long  refereeId 🔑
Match : Boolean editable
Match --|> Matchday
Match --|> Team
Match --|> Referee
class Game
Game : Long 🆔
Game : Long matchId 🔑
Game : Integer boardNumber
Game : Long homeParticipantId 🔑
Game : Long awayParticipantId 🔑
Game : Optional Result playedResultHome
Game : Optional Result playedResultAway
Game : Optional Result overruledResultHome
Game : Optional Result overruledResultAway
Game --|> Match
Game --|> Participant
```

For better readibility and association to the above diagram, entities are written in _italic style_ throughout this page.

The root entity of this application is the _Season_. It is a container for all other entities that hold information relevant to a _Season_. Other master-data style entities are _Club_ and _ParticipationEligibility_, those are imported and not created within the business logic of this application.

For all the entities, the goal is that the naming of the attribute is self explanatory.

## Season creation
When a new _Season_ is created, then at first, a new _Season_ entity is created, starting in the Registration stage. _Clubs_ are already there and don't change often. 

### Registration stage
_ParticipationEligibilites_ are imported from the DWZ database of the chess federation at the beginning of the registration phase. Now, _Clubs_ may form playing communities (mapped with the _Organization_ and _OrganizationMember_ entities) for a _Season_. When a single _Club_ or a community of _Clubs_ wants participate in a _Season_, respective _Organization_ entities are created. Afterwards, _Teams_ can be created for _Organizations_ and _Participants_ are created when adding eligible players (a.k.a. _ParticipationEligibilities_) to _Teams_. Also, _TeamCaptains_ are added now for teams.

### Preparation stage
Once the registration deadline arrives, the season is moved to stage Preparation by the SeasonAdmin. Now, the SeaonAdmin has an overview of the number of teams that applied for the season. Divisions are created in this stage and the Teams are allocated to them. With this information, additionally given the dates of the rounds, Matchdays are generated as well as their matches (either via "standard" pairing table or with "first round moved as last round"). 


# Business logic

This paragraph describes the necessary preconditions for creating business objects as well as the creation process on server side. Note that the entities / business objects are not necessarily mapped 1:1 to the API endpoints. For some usecases, entities will be aggregated to function as a resource.

## Club

### Create
* The name of the club must be given and it must not be blank.
* There must not exist a club with the same name yet.
* The ZPS of the club must be given.
* There must not exist a club with the same ZPS yet.

### Update
* Only the name and the active status of a club may change.

### Delete
* The service provides a deletion method. However, club deletion is not intended until a process is implemented that verifies that no inconsistent data is left over.

## Season

### Create
* The name of the season must be given and it must not be blank.
* There must not exist a season with the same name yet.

### Update
* Only the stage of the season may change.
* The stage transition must be valid.  
    `// Valid season stage changes:`  
    `//       ------------------------------------------------> ARCHIVED`  
    `//      /               /            /           /`  
    `// REGISTRATION <-> PREPARATION -> RUNNING -> COMPLETED -> ARCHIVED`  

### Delete
* Currently, the deletion of a season is not implemented and could only be done manually via DB manipulation.
* A season can always be moved to the `ARCHIVED` state however, which is sufficient.

## Division

### Create
* The name of the division must be given and it must not be blank.
* The ID of the related season must be given.
* A season with this ID must exist.
* The stage of this season must be `PREPARATION`.
* There must not exist a division with the same name and same related season yet.
* The number of boards must be given and it must be a positive integer.
* The level must be given and it must be a positive integer.

### Update
* Currently, there is no update use case for divisions.

### Delete
* Currently, deletion of divisions is not supported. On deletion, it must be checked that no depending data is left in an inconsistent state.

## Organization, OrganizationMember

### Create
* The name of the organization must be given and it must not be empty.
* The ID of the related season must be given.
* A season with this ID must exist.
* The stage of this season must be `REGISTRATION`
* A set of club ID's must be given, which must be non-empty.
* All of the given clubs must exist.
* None of the given clubs must already be part of an organization for the related season.

An organization member will be created for each given club id and it will be linked to the newly created organization.

### Update
There is no update use case in place.

### Delete
There is no deletion use case implemented yet. Deletion must be done manually via SQL. It must be ensured that no inconsistent related data is left over.

## ParticipationEligibility
* The ID of the related season must be given.
* A season with this ID must exist.
* The stage of this season must be `REGISTRATION`

### Create

### Update

### Delete

## Team

### Create

### Update

### Delete

## Participant

### Create

### Update

### Delete

## TeamCaptain

### Create

### Update

### Delete

## Referee

### Create

### Update

### Delete

## Matchday

### Create

### Update

### Delete

## Match

### Create

### Update

### Delete

## Game

### Create

### Update

### Delete