## Creating entities
Entity in ECS is number that hold reference to a set of components. Therefore, an entity is defined by its combination of components.
There are two ways (overloading) to create an entity
### Using array of component or object of components
<u>Parameter:</u>
* components `Array` | `Object`
* initCB `Function`
* opt `CreateOption`

<u>Return:</u> `Number`

```Javascript
    //Transform and Velocity are extended from ecs.Component
    this.admin.createEntity([Transform, Velocity],      //component classes are used to create this entity
        ([transform, velocity]) => {                    //a callback with created instances argument to let you initiate them
            transform.name = 'example';
            velocity.name = 'example';
        };
```
If an entity contain too many component, using an object to store return instances may be more convenient:
```Javascript
    let entityComponents = {
         transform: Transform,
         velocity: Velocity
    }
 
    this.admin.createEntity(entityComponents,
         (instances) => {
             instances.transform.name = 'example';
             instances.velocity.name = 'example';
         };
```
### Using BluePrint
<u>Parameter:</u>
* blueprint `BluePrint`
* override `BluePrintOverrideOption<T, CreateOption>`

<u>Return:</u> `Number`
```Javascript
    //create a BluePrint that store an entity creation config
    let bp = new ecs.BluePrint([Transform, Velocity],
        ([transform, velocity]) => {
            transform.name = 'example';
            velocity.name = 'example';
        };

    //use the blueprint to instantiate the entity
    this.admin.createEntity(dp);

    //you can override initial value from the blueprint
    this.admin.createEntity(dp, {
        overrideComponent: (transform, velocity) => {
            velocity.name = 'overrided example';
        }
    );
```