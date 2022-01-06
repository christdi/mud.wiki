# Introduction

This page describes some of the architectural decisions for the MUD engine.

# High Level

Generally speaking the high level concept I've got is basically that of a limited simulated world.  The world continues to turn even when no-one is actively playing.  It's limited in the sense that any aspect of simulation that provides a negative game play experience will be omitted or modified such that it does not.  

For example,

* Food/drink will give buffs when consumed but there are no negatives to not consuming food
* Shops will not require the proprietor to be present to purchase goods or services
* Characters controlled by players will be immune to harm while they are offline

# Players

As compared to a traditional MUD, I wanted to decouple the player from a one to one relationship with their character.  A player interacts with the world with commands and receives feedback from the world from narration.  The idea is to be able to shift what the player is controlling and the perspective of the player via entities they are observing.  So, for instance, a player who captains a ship will essentially become the ship with access to commands provided by said ship and their narration focus moved to that of the ship.

## Commands

A player will have a set of basic commands available to all players (i.e. quit) but otherwise commands will be provided by a collection of entities they are associated with.  For a traditional experience, the command providers would be their character, the room they're in and any items their character is holding.  

## Narration

Events (discussed later) are basically things that have happened in the game world.  For instance, someone has said something, someone has moved, someone has picked up an item.  The narrator sees each of these events.  If a player is observing an entity and that entity is the origin or recipient of the event then the narrator may describe it to the player.