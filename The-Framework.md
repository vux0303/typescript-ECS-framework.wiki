## Entity, Component, System
If you are not familiar with ECS, please take a read:
* [Introduction](https://dev.to/yos/entity-component-systems-in-elixir--2cph?fbclid=IwAR0-nqMWvdAfBv6t-dxzGxtaInV4dCYTTP4RSEUBnMDmFEDxvbVn-X0Bpi8)
* [Wikipedia](https://en.wikipedia.org/wiki/Entity_component_system)

This framework follow the classic definition of ECS:
* Entity: is a unique integer identifier
* Component: data container
* System: execute logic matched with entities based on their components

## Admin
`Admin` is an object contain exposed API of the framework and work as a creator of game world. It functionalities: 

* [`createEntity`]() Create entity using a group of components or a blueprint.
* [`deleteEntity`]() Delete an entity using its id.
* [`recycle`]() Put an entity back to entity pool.
* [`queryAll`]() Access to all component instances with a particular filter.
* [`queryActive`]() Access to all active component instances with a particular filter.
* [`addSingleton`]() Define component as global singleton.
* [`getSingleton`]() Access to a singleton instance.
* [`addComponent`]() Add one or many component to an entity.
* [`removeComponent`]() Remove one or many component to an entity.
* [`registerSystem`]() Register a system.
* [`update`]() Update game world created by an Admin.

Create an Admin
```javascript
    let admin = new ecs.Admin();
```
All classes and types are accessible under ecs 'namespace'. For example: `ecs.Admin`, `ecs.Component`,...\
Javascript or Typescript don't actually have namespace scope, so classes and types can be used directly without ecs namespace. Though it is better to do so to avoid naming colliding.