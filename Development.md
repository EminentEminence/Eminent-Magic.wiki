# Development

This section documents the technical design, architecture, development workflow,
and extension points of Eminent Magic.

It is intended for:

- Contributors working on the existing mods
- Developers creating new content expansions
- MCreator users working with the Eminent Magic Development Plugin
- Anyone trying to understand how the Core runtime, content modules, and
  authoring tools fit together

> **Documentation status:** This page describes the current project structure
> where possible. Some sections describe planned or experimental systems and
> should be marked accordingly as they are expanded.

## Contents

- [Project Overview](#project-overview)
- [Repository Structure](#repository-structure)
- [System Architecture](#system-architecture)
- [Module Responsibilities](#module-responsibilities)
- [Core Runtime Design](#core-runtime-design)
- [Spell System](#spell-system)
- [Staff System](#staff-system)
- [Mana System](#mana-system)
- [Barrier System](#barrier-system)
- [Spell Casting Sequence](#spell-casting-sequence)
- [Client and Server Responsibilities](#client-and-server-responsibilities)
- [MCreator Integration](#mcreator-integration)
- [Creating New Content](#creating-new-content)
- [Testing](#testing)
- [Build and Release Workflow](#build-and-release-workflow)
- [Design Rules](#design-rules)
- [Planned Documentation](#planned-documentation)

## Project Overview

Eminent Magic is a Minecraft magic system for NeoForge 1.21.8.

The project is built with MCreator and extended with Java services, custom
MCreator elements, data-driven spell definitions, generated-code templates, and
automated Core GameTests.

The project is divided into several major areas:

| Area | Purpose |
| --- | --- |
| **Core** | Reusable runtime systems such as mana, spell casting, staffs, spell slots, barriers, networking, and client interfaces |
| **World of Magic** | World-specific spells, items, and other content that uses the Core API |
| **Development Plugin** | Custom MCreator elements, GUIs, Blockly procedures, variables, and NeoForge templates |
| **Source** | Future standalone design work and experimental mechanics |

The current supported development stack is:

- Minecraft 1.21.8
- NeoForge 21.8.31
- Java 21
- MCreator 2025.3
- Gradle 8.14.2 or a compatible Gradle installation

## Repository Structure

```text
.
├── VERSION
├── build.sh
├── scripts/
├── Eminent Magic: Core/
│   └── Workspace/
│       ├── eminent_magic.mcreator
│       ├── elements/
│       └── src/main/
├── Eminent Magic: Development Plugin/
│   ├── src/main/java/
│   ├── src/main/resources/
│   └── TestingWorkspace/
├── Eminent Magic: World of Magic/
│   └── workspace/
│       ├── eminent_magic_world.mcreator
│       ├── elements/
│       └── src/main/
├── Eminent Magic: Source/
│   └── Source and Resurrection Design.md
└── .build/
```

### Source-of-truth files

The following are source-of-truth project files:

- Java services and runtime classes
- MCreator workspace files
- MCreator element JSON
- Procedure JSON and Blockly definitions
- Data-driven spell and staff definitions
- Plugin templates
- Resource files and localization

Generated Java output and build products are not source-of-truth files.
Generated code may be regenerated from MCreator workspaces and plugin templates.

## System Architecture

The project follows a layered architecture.

```mermaid
flowchart TD
    Player[Player] --> Minecraft[Minecraft and NeoForge]

    Minecraft --> Core[Core Mod]
    Minecraft --> World[World of Magic]
    Minecraft --> Expansions[Future Content Expansions]

    Core --> Mana[Mana Systems]
    Core --> Spells[Spell Systems]
    Core --> Staffs[Staff and Slot Systems]
    Core --> Barriers[Barrier Systems]
    Core --> Networking[Networking and Client UI]

    World --> WorldSpells[World-specific Spells]
    World --> WorldItems[World-specific Items]
    World --> WorldStaffs[World-specific Staffs]

    MCreator[MCreator] --> Plugin[Development Plugin]
    Plugin --> Elements[Custom Spell and Staff Elements]
    Plugin --> Blockly[Blockly Procedures]
    Plugin --> Templates[NeoForge Templates]

    Elements --> Generated[Generated Workspace Source]
    Blockly --> Generated
    Templates --> Generated
    Generated --> Core
    Generated --> World

    GameTests[Core GameTests] --> Core
```

### Architectural goals

The architecture is intended to provide:

- A reusable Core runtime
- A clear separation between shared systems and world-specific content
- Data-driven spell and staff definitions
- Centralized mana and casting behavior
- Server-authoritative gameplay operations
- Continued MCreator editability
- Reusable authoring tools for future content expansions

## Module Responsibilities

### Core

Core owns shared runtime contracts and systems used by other modules.

Core is responsible for:

- Mana attributes and mana spending
- Spell catalogs and spell definitions
- Spell casting
- Spell and staff items
- Staff spell slots
- Barrier state and geometry
- Server/client networking
- Menus, overlays, and screens
- Shared procedures
- Runtime validation
- Core GameTests

Core should not contain rules that only apply to a specific world or content
expansion.

### World of Magic

World of Magic is a content module built on top of Core.

It is responsible for:

- World-specific spells
- World-specific staffs and items
- Content-specific procedures
- Content-specific resources
- World-specific gameplay effects

World of Magic should use Core services instead of duplicating mana, spell,
staff, or barrier logic.

### Development Plugin

The Development Plugin extends MCreator with Eminent Magic-specific authoring
support.

It provides:

- Spell mod elements
- Staff mod elements
- Spell and Staff configuration GUIs
- Blockly procedures
- Custom variables
- NeoForge Java templates
- Resource templates
- Mappings
- Localization
- Plugin registration and loading

The plugin exists to keep content creation available inside MCreator while
allowing the runtime to use proper Java services and reusable APIs.

### Source

The Source area contains future standalone design work.

Source-specific mechanics should not be moved into Core until they are
implemented, tested, and intentionally made part of the current runtime
contract.

## Core Runtime Design

Core behavior is organized around services and data objects.

```mermaid
classDiagram
    class SpellCatalog {
        +load()
        +reload()
        +find(id)
        +contains(id)
    }

    class SpellDefinition {
        +id
        +displayName
        +manaCost
        +castMode
        +properties
    }

    class SpellCastingService {
        +calculateCost()
        +canCast()
        +cast()
    }

    class SpellTriggerDispatcher {
        +dispatchCast()
        +dispatchChannelTick()
        +dispatchCharge()
    }

    class ManaSpendingService {
        +canSpend()
        +spend()
        +reject()
    }

    class StaffService {
        +findHeldStaff()
        +getSelectedSlot()
        +setSelectedSlot()
        +getSpell()
        +setSpell()
        +castSelectedSpell()
    }

    class SpellStaffItem {
        +getSpellSlots()
        +readSelectedSlot()
        +writeSelectedSlot()
    }

    class BarrierService {
        +create()
        +replace()
        +remove()
        +getInDimension()
    }

    class BarrierSavedData {
        +load()
        +save()
        +getBarriers()
    }

    SpellCatalog "1" --> "*" SpellDefinition
    SpellCastingService --> SpellCatalog
    SpellCastingService --> ManaSpendingService
    SpellCastingService --> SpellTriggerDispatcher
    StaffService --> SpellStaffItem
    StaffService --> SpellCatalog
    StaffService --> SpellCastingService
    BarrierService --> BarrierSavedData
```

### Service responsibilities

Services should own behavior that is shared across multiple procedures, items,
or content modules.

For example:

- `StaffService` should own staff lookup and spell-slot operations.
- `SpellCastingService` should own casting validation and cost handling.
- `ManaSpendingService` should own mana payment validation and consumption.
- `BarrierService` should own barrier lifecycle operations.
- `SpellCatalog` should own spell definition lookup and loading.

Generated procedures should call these services rather than duplicating their
internal logic.

## Spell System

The spell system separates spell data, spell lookup, casting validation, and
spell execution.

```mermaid
flowchart LR
    JSON[Spell Definition JSON] --> Catalog[SpellCatalog]
    Catalog --> Definition[SpellDefinition]

    Definition --> Lookup[Spell Lookup]
    Definition --> Cost[Mana Cost Calculation]
    Definition --> Validation[Cast Validation]
    Definition --> Dispatch[Cast Dispatch]

    Dispatch --> Procedure[MCreator Procedure]
    Dispatch --> Java[Java Spell Behavior]
    Dispatch --> Effects[Gameplay Effects]
```

### Spell definition

A spell definition may contain information such as:

- Spell identifier
- Display name
- Mana cost
- Casting mode
- Charge behavior
- Channeling behavior
- Control parameters
- Resource references
- Content-specific configuration

### Spell execution

Spell execution should follow this general process:

1. Resolve the spell identifier.
2. Load or retrieve the spell definition.
3. Validate the casting context.
4. Calculate the mana cost.
5. Attempt to spend mana.
6. Dispatch the spell trigger.
7. Execute the spell behavior.
8. Apply gameplay effects.
9. Synchronize client-visible results where necessary.

## Staff System

Staffs provide the player-facing mechanism for storing and selecting spells.

```mermaid
classDiagram
    class StaffService {
        +findHeldStaff(player)
        +getSelectedSlot(staff)
        +setSelectedSlot(staff, slot)
        +getSpell(staff, slot)
        +setSpell(staff, slot, spellId)
        +castSelectedSpell(player)
    }

    class SpellStaffItem {
        +slotCount
        +readSlot(item, slot)
        +writeSlot(item, slot, spellId)
        +readSelectedSlot(item)
        +writeSelectedSlot(item, slot)
    }

    class StaffDefinition {
        +id
        +displayName
        +slotCount
        +properties
    }

    class SpellDefinition {
        +id
        +displayName
        +manaCost
    }

    class StaffSlotsMenu {
        +open()
        +readState()
        +writeState()
    }

    class StaffSlotsScreen {
        +render()
        +handleInput()
    }

    StaffService --> SpellStaffItem
    StaffService --> StaffDefinition
    StaffService --> SpellDefinition
    StaffSlotsMenu --> StaffService
    StaffSlotsScreen --> StaffSlotsMenu
```

### Staff responsibilities

Staff logic should cover:

- Finding a staff held by the player
- Main-hand and off-hand priority
- Reading selected spell slots
- Writing selected spell slots
- Selecting the active slot
- Inserting and removing spell items
- Starting casts through the Core casting service

Staff-specific data should remain associated with the staff item or staff
definition rather than being duplicated in unrelated procedures.

## Mana System

Mana is a shared resource used by spell casting and other magical actions.

```mermaid
flowchart TD
    Request[Request Mana Payment] --> Validate[Validate Caller and Request]
    Validate --> Attributes[Read Mana Attributes]
    Attributes --> Cost[Calculate Final Cost]
    Cost --> Enough{Enough Mana?}

    Enough -->|No| Reject[Reject Payment]
    Reject --> Feedback[Send Failure Feedback]

    Enough -->|Yes| Spend[Consume Mana]
    Spend --> Update[Update Player State]
    Update --> Sync[Synchronize Client State]
```

### Mana responsibilities

The mana system should define:

- Current mana
- Maximum mana
- Mana reserves
- Mana strength
- Mana control
- Mana perception
- Cost calculation
- Payment validation
- Payment rejection
- Client synchronization

### Mana rules

- Gameplay-affecting mana changes must be server-authoritative.
- Spell procedures should not directly modify mana unless explicitly required
  by the API.
- Invalid callers and invalid payment requests should be rejected.
- Insufficient mana should produce a clear failure result.
- Shared cost calculations should be centralized.

## Barrier System

Barriers have persistent state, geometry, runtime behavior, and lifecycle
operations.

```mermaid
stateDiagram-v2
    [*] --> Created
    Created --> Active: Placement succeeds
    Created --> Removed: Placement fails

    Active --> Damaged: Damage received
    Damaged --> Active: Barrier remains valid
    Damaged --> Degraded: Durability threshold reached

    Active --> Replaced: Replacement requested
    Replaced --> Active: New barrier succeeds
    Replaced --> Removed: Replacement fails

    Active --> Removed: Cleared or destroyed
    Degraded --> Removed: Barrier expires

    Active --> Saved: World save
    Saved --> Active: World load

    Removed --> [*]
```

### Barrier responsibilities

The barrier system should document:

- Barrier creation
- Barrier geometry
- Runtime collision or interaction
- Damage and degradation
- Replacement behavior
- Mana refunds
- Persistence
- Dimension ownership
- Manual clearing
- Serialization and loading

Persistent barrier state should be handled separately from transient runtime
calculations.

## Spell Casting Sequence

This sequence describes the normal cast path from player input to spell
execution.

```mermaid
sequenceDiagram
    actor Player
    participant Client as Minecraft Client
    participant Input as Spell Input Handler
    participant Network as Network Message
    participant Server as Server
    participant Staff as StaffService
    participant Catalog as SpellCatalog
    participant Casting as SpellCastingService
    participant Mana as ManaSpendingService
    participant Dispatcher as SpellTriggerDispatcher
    participant Effect as Spell Procedure or Effect

    Player->>Client: Press cast key
    Client->>Input: Detect cast input
    Input->>Network: Create cast request
    Network->>Server: Send request

    Server->>Staff: Find held staff
    Staff->>Staff: Read selected slot
    Staff->>Catalog: Resolve selected spell
    Catalog-->>Staff: Return SpellDefinition

    Staff->>Casting: Request cast
    Casting->>Casting: Validate casting context
    Casting->>Mana: Calculate and spend mana

    alt Mana payment rejected
        Mana-->>Casting: Payment failed
        Casting-->>Server: Cast rejected
        Server-->>Client: Send failure feedback
    else Mana payment accepted
        Mana-->>Casting: Payment succeeded
        Casting->>Dispatcher: Dispatch cast trigger
        Dispatcher->>Effect: Execute spell behavior
        Effect-->>Server: Apply gameplay effects
        Server-->>Client: Synchronize visible results
    end
```

### Important guarantees

- The client requests a cast but does not authorize it.
- The server validates the held staff and selected spell.
- Mana is checked and spent before the spell effect executes.
- Spell behavior is dispatched through a shared mechanism.
- Client rendering is separate from server-side gameplay logic.

## Staff and Spell Slot Sequence

```mermaid
sequenceDiagram
    actor Player
    participant Client as Client Screen
    participant Menu as Staff Slots Menu
    participant Server as Server
    participant Staff as StaffService
    participant Item as SpellStaffItem

    Player->>Client: Open staff slots
    Client->>Menu: Request menu state
    Menu->>Server: Open menu request
    Server->>Staff: Find held staff
    Staff->>Item: Read spell slots
    Item-->>Staff: Return slot data
    Staff-->>Menu: Return staff state
    Menu-->>Client: Display slots

    Player->>Client: Insert or remove spell
    Client->>Menu: Submit slot change
    Menu->>Server: Send slot update
    Server->>Staff: Validate slot update
    Staff->>Item: Write slot data
    Item-->>Staff: Confirm update
    Staff-->>Menu: Return updated state
    Menu-->>Client: Refresh screen
```

The server must validate:

- That the player still holds the staff
- That the requested slot exists
- That the spell item is valid
- That the player is allowed to perform the operation
- That the submitted state has not been tampered with

## Client and Server Responsibilities

Minecraft gameplay should be divided between client presentation and server
authority.

```mermaid
flowchart LR
    subgraph Client
        Input[Input Handling]
        Screens[Menus and Screens]
        Overlays[HUD and Overlays]
        Particles[Visual Effects]
    end

    subgraph Network
        Messages[Network Messages]
    end

    subgraph Server
        Validation[Request Validation]
        Mana[Mana Spending]
        Casting[Spell Casting]
        Staffs[Staff State]
        Barriers[Barrier State]
        Effects[Gameplay Effects]
    end

    Input --> Messages
    Screens --> Messages
    Messages --> Validation

    Validation --> Mana
    Validation --> Casting
    Validation --> Staffs
    Validation --> Barriers

    Casting --> Effects
    Mana --> Effects
    Staffs --> Effects
    Barriers --> Effects

    Effects --> Messages
    Messages --> Screens
    Messages --> Overlays
    Messages --> Particles
```

### Client responsibilities

The client may handle:

- Input detection
- Menus and screens
- HUD overlays
- Local visual effects
- Client-side rendering
- Sending requests to the server

### Server responsibilities

The server must handle:

- Player and item validation
- Mana spending
- Spell casting decisions
- Staff state changes
- Barrier state changes
- Gameplay effects
- Persistent data
- Networked state synchronization

## MCreator Integration

The Development Plugin connects MCreator authoring tools to the runtime
architecture.

```mermaid
flowchart TD
    User[Content Author] --> GUI[MCreator GUI]

    GUI --> SpellElement[Spell Element]
    GUI --> StaffElement[Staff Element]

    SpellElement --> ElementJSON[Element JSON]
    StaffElement --> ElementJSON

    ElementJSON --> Plugin[Development Plugin]
    Plugin --> Blockly[Blockly Procedures]
    Plugin --> Templates[NeoForge Templates]
    Plugin --> Resources[Generated Resources]

    Blockly --> Generated[Generated Workspace Source]
    Templates --> Generated
    Resources --> Generated

    Generated --> Build[Gradle Build]
    Build --> Mod[Compiled Mod]
```

### Plugin components

The Development Plugin includes:

- Spell element registration
- Staff element registration
- Spell configuration GUI
- Staff configuration GUI
- Custom Blockly procedures
- Custom variables
- Java templates
- Resource templates
- Localization
- MCreator mappings

### Editable workflow requirement

Runtime changes must preserve MCreator editability.

When changing behavior, update all relevant layers:

1. Core Java services
2. MCreator element definitions
3. Procedure JSON or Blockly graphs
4. Plugin Blockly blocks
5. Generated Java and resource templates
6. Localization and mappings
7. Tests
8. Documentation

Generated Java should not be treated as the only place to fix behavior.

## Creating New Content

A new spell or staff should generally follow this workflow:

```mermaid
flowchart TD
    Start[Choose Content Scope] --> Scope{Core or Content Module?}

    Scope -->|Shared Runtime Feature| CoreAPI[Extend or use Core API]
    Scope -->|World-specific Content| ContentModule[Implement in Content Module]

    CoreAPI --> Define[Define Identifiers and Data]
    ContentModule --> Define

    Define --> MCreator[Create MCreator Elements]
    MCreator --> Procedures[Create or update Procedures]
    Procedures --> Resources[Add Resources and Localization]
    Resources --> Build[Build Module]
    Build --> Test[Run Automated and Manual Tests]
    Test --> Docs[Update Wiki Documentation]
```

### New spell checklist

- [ ] Decide whether the spell belongs in Core or a content module.
- [ ] Define a stable spell identifier.
- [ ] Create or update the spell data definition.
- [ ] Create the MCreator Spell element where appropriate.
- [ ] Add spell behavior through Core services.
- [ ] Add mana cost and casting configuration.
- [ ] Add resources and localization.
- [ ] Add or update procedures.
- [ ] Add tests for important behavior.
- [ ] Test in a development client.
- [ ] Update the relevant wiki page.

### New staff checklist

- [ ] Define the staff identifier.
- [ ] Decide the number of spell slots.
- [ ] Create the MCreator Staff element.
- [ ] Add staff data and item resources.
- [ ] Configure staff appearance.
- [ ] Test selected-slot behavior.
- [ ] Test spell insertion and removal.
- [ ] Test main-hand and off-hand behavior.
- [ ] Test casting through the staff.
- [ ] Document the staff for players and developers.

## Testing

The project uses automated Core GameTests alongside manual Minecraft and MCreator
testing.

```mermaid
flowchart LR
    Code[Runtime or Content Change] --> Unit[Build and Compile]
    Unit --> GameTest[Core GameTests]
    GameTest --> Manual[Manual Minecraft Test]
    Manual --> MCreatorTest[MCreator and Plugin Test]
    MCreatorTest --> Docs[Documentation Update]
```

### Current automated test areas

The Core test suite covers areas such as:

- Spell catalog loading and lookup
- Spell configuration merging
- Spell cost calculation
- Mana attribute registration
- Successful mana spending
- Invalid mana requests
- Non-player mana requests
- Spell item round-trips
- Staff item round-trips
- Staff casting
- Staff hand priority
- Staff slot operations
- Barrier geometry
- Barrier degradation
- Barrier replacement and refunds
- Barrier serialization

## Build and Release Workflow

The coordinated build is started from the repository root:

```bash
./build.sh
```

The build process:

1. Reads and validates the project version.
2. Builds the Core mod.
3. Copies the Core JAR to the World of Magic development runtime.
4. Builds World of Magic.
5. Builds the Development Plugin.
6. Installs the plugin into the configured MCreator plugin directory.
7. Verifies expected build artifacts.

### Versioning

The canonical version is stored in:

```text
VERSION
```

When changing the version:

1. Update `VERSION`.
2. Synchronize MCreator workspace metadata.
3. Build Core.
4. Build World of Magic.
5. Build the Development Plugin.
6. Verify generated metadata.
7. Verify artifact names and versions.

Example:

```bash
python3 scripts/sync_mcreator_version.py <version> \
  "Eminent Magic: Core/Workspace/eminent_magic.mcreator" \
  "Eminent Magic: World of Magic/workspace/eminent_magic_world.mcreator"
```

## Design Rules

### Keep shared behavior in Core

If multiple content modules need the same behavior, it should generally be
implemented in Core.

Examples:

- Mana spending
- Spell lookup
- Staff slot operations
- Casting validation
- Barrier persistence

### Keep content-specific behavior in content modules

World-specific spells, items, and effects should remain in World of Magic or
another expansion module.

### Use services instead of duplicating logic

Procedures and content code should call shared services instead of independently
implementing:

- Mana calculations
- Staff lookup
- Spell lookup
- Slot storage
- Casting validation
- Barrier state changes

### Preserve MCreator editability

A runtime fix is incomplete if the corresponding MCreator representation
becomes outdated or unusable.

When a behavior changes, inspect:

- Element JSON
- Procedure JSON
- Blockly definitions
- Plugin templates
- Generated-code integration
- MCreator GUI fields

### Keep gameplay server-authoritative

The client may request gameplay actions, but the server must validate and execute
them.

This applies especially to:

- Mana payments
- Spell casting
- Staff inventory changes
- Barrier creation and removal
- Player attributes
- Persistent world state

### Treat generated output as disposable

Generated output can be regenerated. Durable changes belong in:

- Source Java
- MCreator elements
- Plugin code
- Templates
- Data files
- Resource files
- Tests

### Document design changes

A significant architectural change should update:

- The relevant design diagram
- The affected API page
- MCreator/plugin documentation
- Tests
- Any player-facing content documentation

---

[Home](Home) | [Content](Content) | [Development](Development)
