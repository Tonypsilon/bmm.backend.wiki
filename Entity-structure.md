```mermaid
classDiagram
direction BT
class Season
Season : Long id
Season : String name
Season : SeasonStage stage
class Division
Division : Long id
Division : String name
Division : Integer level
Division : Integer numberOfBoards
Division : Long seasonId
Division --|> Season
class Club
Club : Long id
Club : String name
Club : Integer zps
Club : Boolean active
class Organization
Organization : Long id
Organization : Long seasonId
Organization : String name
Organization : Set<OrganizationMember> organizationMembers
Organization --|> Season
class OrganizationMember
OrganizationMember: Long id
OrganizationMember: Long clubId
OrganizationMember: Organization organization
OrganizationMember --|> Organization
OrganizationMember --|> Club
```

The root entity of this application is the season. It is a container for all other entities that hold information relevant to a season. Those might be kind of masterdata-style entities like Club, but also entities that contain result data like Match or Game.