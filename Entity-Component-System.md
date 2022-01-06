# Introduction

Just some scribbles on potential design and configuration of the entity component system.

# Use Cases

Some basic functionality to serve as our MVP requirements.

* A character can move from room to room.
* A character can take an item from a room and place it in their inventory.
* A character can take an item from their inventory and place it in the room.
* A character may provide a command to be executed by the player.
* A room may provide a command to be executed by the player.
* An item may provide a command to be executed by the player.

# Entities

To satisfy the use cases above, we likely require the following entities and attributes:

## Character
* Name - The name of the character, e.g. Harry Dresden, Thomas Anderson etc.
* Description - Text description of the character, e.g. "A male human with piercing blue eyes".
* Inventory - The items this character is carrying, e.g, "Potion of Healing".
* Commands - The commands this character provides to the player.

## Item
* Name - The name of the item, e.g. "Potion of Healing"
* Description - Text description of the item, "A vial of bubbling red liquid"
* Commands - The commands this item provides to the player.

## Room
* Name - The name of the room, e.g. "Temple of Artemis"
* Description - Text description of the room, "A temple carved into natural rock adorned with the symbolism of Artemis".
* Inventory - Items (and characters?) currently within this room.
* Commands - The commands this room provides to the player.

# Components

Some thoughts as to the components that may be required.

## Command Provider

This component would indicate that an entity is capable of providing commands to be executed by the player.  It would likely just be a linked list of command uuids.

## Inventory

This component indicates this entity can contain other entities.  For instance, a room may contain players or items.  A character may contain items.  Probably need some mechanism to control what can contain what.