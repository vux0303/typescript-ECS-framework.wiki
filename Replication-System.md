## Usage
web-based games, nodejs server, simulation run on both client and server
## Idea
ECS allow our game code break into to separate and clean chunk of two chunk of code: data and systems. The idea behind this replication system is synchronize data between client and server.

<p align="center">
<img src="https://user-images.githubusercontent.com/68641363/176211677-b09cefd8-b03f-459b-9fd6-c21c6f04bdae.png" width="800"/>
</p>

>A typical multiplayer is where all clients and server share a level, so level's data should be identical on all sides. Major different in data on character states and control on each clients which is not implemented to sync them. Overall, this system is just an experiment on the idea.

## Workflow
Test

<p align="center">
<img src="https://user-images.githubusercontent.com/68641363/176211793-f2f3aa07-cc6e-4d80-bfd8-56778d10d33f.png" width="800"/>
</p>
<p align="center">
<img src="https://user-images.githubusercontent.com/68641363/176212028-659870c6-51f5-4889-9e8b-f3fac1e16501.png" width="800"/>
</p>