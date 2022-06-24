## Concepts
If you are not familiar with ECS, please take a read:
* [Introduction](https://dev.to/yos/entity-component-systems-in-elixir--2cph?fbclid=IwAR0-nqMWvdAfBv6t-dxzGxtaInV4dCYTTP4RSEUBnMDmFEDxvbVn-X0Bpi8)
* [Wikipedia](https://en.wikipedia.org/wiki/Entity_component_system)

This framework follow the classic definition of ECS:
* Entity: is a unique integer identifier
* Component: data container
* System: execute logic matched with entities based on their components

## Admin
`Admin` is an object contain exposed API of the framework and work as a creator of game world. It functionalities: 

* [`createEntity`](https://github.com/vux0303/typescript-ECS-framework/wiki/Manipulate-Entities#create-entities) Create entity using a group of components or a blueprint.
* [`deleteEntity`](https://github.com/vux0303/typescript-ECS-framework/wiki/Manipulate-Entities#delete-entities) Delete an entity using its id.
* [`recycle`](https://github.com/vux0303/typescript-ECS-framework/wiki/Manipulate-Entities#recycle-entities) Put an entity back to entity pool.
* [`queryAll`]() Access to all component instances with a particular filter.
* [`queryActive`]() Access to all active component instances with a particular filter.
* [`addSingleton`]() Define component as global singleton.
* [`getSingleton`]() Access to a singleton instance.
* [`addComponent`]() Add one or many component to an entity.
* [`removeComponent`]() Remove one or many component to an entity.
* [`registerSystem`]() Register a system.
* [`update`]() Update game world created by an Admin.

<u>Create an Admin</u>
```javascript
    let admin = new ecs.Admin();
```
All classes and types are accessible under ecs 'namespace'. For example: `ecs.Admin`, `ecs.Component`,...\
Javascript or Typescript don't actually have namespace scope, so classes and types can be used directly without ecs namespace. Though it is better to do so to avoid naming colliding.

<u>Using Admin to initiate a game world</u>

You can store the admin object reference anywhere that suitable. A basic follow of create a game world is:
* Create and initiate all entities
* Register all systems
* Update the created game world

```javascript
    function createGame(): ecs.Admin {
        let admin = new ecs.Admin();
        
        //create entities
        ...

        //register systems
        ...

        return admin;
    }

    //e.g. in another module, create a game world and use returned admin to update that world
    this.admin = createGame();

    public update(dt) {
        this.admin.update(dt);
    }
```
## Component
Components are `ecs.Component` objects that should be used only to contain data and utilities function to access the data. There shouldn't be any behavior or calculation make by these objects.\
There are two inherit properties of a component that take effect on creation is `activeOnCreation` and activeByAll`. Those two are use for [communication] between system.
## System

