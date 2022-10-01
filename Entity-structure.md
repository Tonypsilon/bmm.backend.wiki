```mermaid
classDiagram
direction BT
class Season
Season : Long 🆔
Season : String name
Season : SeasonStage stage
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
class Organization
Organization : Long 🆔
Organization : Long seasonId 🔑
Organization : String name
Organization : Set<OrganizationMember> organizationMembers
Organization --|> Season
class OrganizationMember
OrganizationMember: Long 🆔
OrganizationMember: Long clubId 🔑
OrganizationMember: Organization organization
OrganizationMember --|> Organization
OrganizationMember --|> Club
class Team
Team : Long 🆔
Team : Long seasonId 🔑
Team : Long organizationId 🔑
Team : Integer number
Team --|> Season
Team --|> Organization
class TeamCaptain
TeamCaptain : Long 🆔
TeamCaptain : Long teamId 🔑
TeamCaptain : String emailAddress
TeamCaptain : String phoneNumber
TeamCaptain : String forename
TeamCaptain : String surname
TeamCaptain --|> Team
class ParticipationEligibility
ParticipationEligibility : Long 🆔 
ParticipationEligibility : Long seasonId 🔑 
ParticipationEligibility : Long clubId 🔑 
ParticipationEligibility : String forename
ParticipationEligibility : String surname
ParticipationEligibility : Integer pkz
ParticipationEligibility : Optional<Integer> dwz
ParticipationEligibility --|> Season
ParticipationEligibility --|> Club
class Participant
Participant : Long 🆔
Participant : Long teamId 🔑
Participant : Long participationEligibilityId 🔑
Participant : Integer number
Participant --|> ParticipationEligibility
Participant --|> Team
```

The root entity of this application is the season. It is a container for all other entities that hold information relevant to a season. Those might be kind of masterdata-style entities like Club, but also entities that contain result data like Match or Game.