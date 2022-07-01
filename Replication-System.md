## Usage
web-based games, nodejs server, simulation run on both client and server
## Idea
ECS allow our game code break into to separate and clean chunk of two chunk of code: data and systems. The idea behind this replication system is synchronize data between clients and server.

<p align="center">
<img src="https://user-images.githubusercontent.com/68641363/176873801-3235fd18-ec17-4107-8b82-07d60663880e.png" width="800"/>
</p>

>A typical multiplayer is where all clients and server share a level, so level's data should be identical on all sides. Major different in data on character states and control on each clients which is not implemented to sync them. Overall, this system is just an experiment on the idea.

## Workflow
This system provide:
* [Properties decorator](): decide which properties of a component will be sync.
* [MessageProcessSystem](): associate with each decorate, decide what process a data record go though before delivering.
* [RepAttachmentComponent]() component: decide which entity will be sync.
* [ReplicationSystem](): system to register by your admin.
* repConfig: system configuration.
### Decorator
Example using a decorator to have position interpolated when receiving message from server.
```Javascript
    class Position extends ecs.Component {
        @serverToClient({isBroadcast, processors:[]}, {processors:[Interpolate]})
        x: number = 0;
        @serverToClient({isBroadcast, processors:[]}, {processors:[Interpolate]})
        y: number = 0;
    }
```
There are two decorator for this system:
* @clientToServer: sent data on change, on client env, with client deliver options and server receive options
* @serverToclient: sent data on change, on server env, with server deliver options and client receive options

<p align="center">
<img src="https://user-images.githubusercontent.com/68641363/176814460-9e9fe456-1606-4208-aa7d-203bef072b70.png" width="800"/>
</p>

For now, deliver options and receive option are just processors. Except for deliverOption of @serverToclient allow you to chose to broadcast the message or not.

Some important notes that these two decorator can not use on a same properties, which will cause an infinite feedback loop. The system will throw error to prevent that happen.
>In real cases, client sent input and server return position, so there no reason to use them together. Also you can work around by using additional data.

Decorator don't work on reference types or getter/setter. There also no point in using getter and setter in ECS, all properties should be public.
## MessageProcessSystem
`MessageProcessSystem` allow you to define a processor that you can use in your properties decorator.
```Javascript
    class Interpolate extends MessageProcessSystem {
        process(content: any) {
            
        }
    }
```

<p align="center">
<img src="https://user-images.githubusercontent.com/68641363/176211793-f2f3aa07-cc6e-4d80-bfd8-56778d10d33f.png" width="800"/>
</p>