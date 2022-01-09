# Entity Component System API

```
component.has_inventory = mud.register_component()

entity = mud.new_entity()

mud.add_component(entity, component.has_inventory, {capacity: 20})

if mud.has_component(entity, component.has_inventory) then
  has_inventory_data = mud.get_component(entity, component.has_inventory)
end
```

# register_component

`register_component` causes the engine to allocate a slot in an array of hash tables to store data for this particular component and returns the index of the slot.  This is then used by Lua to reference that collection of components.

# new_entity

`new_entity` causes the engine to create a new `entity_t` with a generate ID.