# Content

This page documents the player-facing systems currently available in the Core
mod.

The current content focus is:

- Mana and its associated attributes
- Mana-related HUD information
- The Mana Skills Summary screen
- Active Perception
- Barriers

## Contents

- [Mana](#mana)
- [Mana Attributes](#mana-attributes)
- [Mana HUD](#mana-hud)
- [Mana Skills Summary](#mana-skills-summary)
- [Spell Selection and Control](#spell-selection-and-control)
- [Active Perception](#active-perception)
- [Barriers](#barriers)
- [Controls](#controls)
- [Current Content Scope](#current-content-scope)

## Mana

Mana is the resource used by the Core magic systems. It is represented through
player attributes and can be viewed through the in-game mana HUD and Mana Skills
Summary screen.

Mana-related values are persistent player attributes. They can be modified by
the systems that use them and are displayed to the player through the Core
interfaces.

### Mana spending

Mana payments are handled by the Core mana system.

The payment rules are:

- Mana can only be consumed by a valid, living player on the authoritative
  server.
- Invalid or negative costs are rejected.
- Creative-mode players do not lose mana from payments.
- A payment cannot exceed the player's available mana reserve.
- Current mana is consumed before any additional reserve or health-based cost.
- If a payment cannot be completed, the player receives an out-of-mana message.

When a payment requires more mana than the player's current amount, the
remaining cost can affect the player through the configured reserve and
health-cost behavior.

### Out-of-mana feedback

The Core mod provides feedback when a mana payment cannot be completed:

- A message informs the player that they are out of mana.
- A payment that exceeds the available reserve is rejected.
- The player's current mana cannot fall below zero.

## Mana Attributes

The Core mod currently exposes the following mana-related attributes:

| Attribute | Description |
| --- | --- |
| **Mana Current** | The player's currently available mana |
| **Mana Reserves** | The player's available reserve for mana-related costs |
| **Mana Strength** | A player attribute used to represent magical strength |
| **Mana Control** | A player attribute used to represent magical control |
| **Mana Perception** | A player attribute used by perception-related features |

The attribute values are shown in the Mana Skills Summary screen and are
available to the systems that use them.

## Mana HUD

The mana HUD displays a compact summary in the lower-right corner of the
screen.

It currently shows:

- The player's current mana
- The current suppression value shown by the HUD

The HUD is displayed during normal gameplay and updates from the player's
current mana value.

## Spell Selection and Control

When the player is holding a compatible staff, the Core HUD can display
information about the currently selected spell:

- Spell name
- Mana cost
- Spell control
- Spell strength

### Selecting a spell

The default key assigned to cycle through available spells is:

```text
V
```

The key mapping is present in the current Core configuration. The selection
action still requires the spell-slot and staff systems to be connected to the
input handler before it changes the selected spell in-game.

### Changing spell control and strength

The default controls are:

| Action | Default key |
| --- | --- |
| Adjust spell strength | Hold `Z` and scroll |
| Adjust spell control | Hold `X` and scroll |

Scrolling up or down sends an adjustment request in the corresponding
direction. The input bindings are present, but the current network handlers do
not yet apply the requested changes to the selected spell.

These controls can be changed through Minecraft's standard Controls menu.

## Mana Skills Summary

The Mana Skills Summary is an in-game screen that displays the player's mana
attributes in one place.

It contains values for:

- Mana Control
- Mana Perception
- Mana Reserves
- Mana Strength

The screen also includes the current mana skill override control exposed by the
Core interface.

### Opening the summary

The default key for opening the Mana Skills Summary is:

```text
Backslash (\)
```

The key can be changed through Minecraft's standard Controls menu.

## Active Perception

Active Perception is a toggleable client-side perception mode that highlights
nearby entities with a mana-related rendering effect.

### Behavior

When Active Perception is enabled:

- Nearby entities are rendered with the mana perception effect.
- The detection range is based on the player's Mana Perception attribute.
- The range is limited to the Core system's maximum detection distance.
- Active Perception consumes mana over time.
- Active Perception automatically disables when the required mana payment fails.

The feature is client-visible, but its active state and mana consumption are
managed through the server-authoritative gameplay flow.

### Toggle control

The default key for Active Perception is:

```text
C
```

Pressing the key toggles the feature on or off. The key can be changed through
Minecraft's standard Controls menu.

## Barriers

Barriers are persistent magical structures managed by the Core barrier system.
They have a position, geometry, durability, and world or dimension context.

### Barrier properties

A barrier may have:

- A unique identifier
- A world or dimension
- A position
- A geometry definition
- A durability value
- A degradation state
- Persistent saved data

### Barrier creation

The Core barrier system supports creating a simple barrier at a position in
front of an entity. A successfully created barrier is stored by the relevant
world or dimension and can be retrieved through its identifier.

### Barrier geometry

Barrier geometry determines the area occupied by a barrier. Geometry is kept
separate from the barrier's runtime state so that the barrier can be updated,
serialized, and restored consistently.

### Damage and degradation

Barriers can be damaged and may enter a degraded state as their durability
changes. A barrier is removed when it is cleared, destroyed, or expires.

### Replacement and refunds

The barrier system supports replacing an existing barrier. Replacement behavior
may return an appropriate resource refund when the previous barrier is removed.

### Persistence

Barrier state is saved with the world and restored when the world is loaded.
Barrier operations are scoped to the relevant world or dimension.

## Controls

The current Core controls are:

| Action | Default key | Description |
| --- | --- | --- |
| Open Mana Skills Summary | `\` | Opens the player's mana attribute summary |
| Toggle Active Perception | `C` | Enables or disables Active Perception |
| Cycle selected spell | `V` | Assigned to cycling through available spells |
| Adjust spell strength | Hold `Z` and scroll | Assigned to changing spell strength |
| Adjust spell control | Hold `X` and scroll | Assigned to changing spell control |

All listed keys can be changed through Minecraft's standard Controls menu.

## Current Content Scope

The current player-facing Core content documented here consists of:

- Mana attributes
- Mana spending and feedback
- Mana HUD information
- Mana Skills Summary
- Spell information HUD
- Active Perception
- Barriers

Update this page when a new player-facing Core system is introduced and made
available for normal gameplay.

---