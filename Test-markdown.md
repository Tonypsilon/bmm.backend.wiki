# Markdown tests

This page is used to test some markdown stuff before putting it to actual wiki pages.

```mermaid
%%{init: {'theme': 'default' } }%%
erDiagram
EXACTLYONE ||--o| ZEROORONE: test
ZEROORMANY }o--|{ ONEORMANY: test
```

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