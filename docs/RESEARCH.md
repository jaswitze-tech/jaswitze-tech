# Automated level testing for a Unity 2D platformer
**Research Assistant · GRAIL Lab | University of Alberta**

## Problem

Platformer levels can look playable while containing unreachable areas or movement constraints that prevent a player from reaching the goal. Running and jumping depend on movement physics and player actions, so testing each route manually is difficult to repeat and can consume developer time.

## Project and contribution

I contributed to a research project exploring automated level testing with A* search. The approach evaluated candidate movement actions while searching for a route through a platformer level. A simple Unity platformer provided an environment for implementing and evaluating the approach.

The research considered a predefined movement interface so the approach could potentially be reused with compatible game movement systems. My work involved Unity, C#, A* pathfinding and an HTML interface, alongside explaining the research to technical and non-technical audiences.

## Outcome and limits

The project developed a pathfinding-based approach and a Unity test environment for investigating whether a route to the goal exists. The aim was to help identify possible level-design problems earlier and reduce reliance on manual playthroughs.

No measured testing-time reduction, number of tested levels or comparison accuracy is reported here because those figures were not available in the material reviewed. Finding a route under a movement model does not prove a level is enjoyable, accessible to every player or free of all bugs. This summary does not claim that a production Unity package was released.

## Skills demonstrated

- Framing a game-testing problem as a search and reachability problem.
- Working with movement constraints in a Unity/C# environment.
- Understanding how A* search evaluates candidate routes.
- Explaining technical decisions and research goals for different audiences.

This is a high-level project summary based on my research description and abstract. The abstract, lab code, implementation details and private research materials are not published here.
