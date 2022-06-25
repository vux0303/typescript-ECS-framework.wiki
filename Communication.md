
## Query
How queryAll work?
>To do: I follow the Archetype approach of designing an ECS where Archetype is a group of entities share the same signature. Those query should be an object so it can cache the Archetype it iterate on. For now, a query iterate on all the archetypes causing negative impact on performance. 
## Signal
Signal is useful if use want a system to run conditionally, not by every frames.
>Internally, a signal detect changes using Javascript built-in [proxy]() which is quite slow in performance. This design it is simpler to implement and I don't have to worry about memory layout to run query concurrently in the first place (like Unity) since Javascript doesn't really support multi-threading for now.
