# Balkan Hustler

Balkan Hustler is a top-down isometric action game inspired by classic GTA titles. Set in an urban environment, the game allows players to explore the city, interact with NPCs, complete missions, and attract police attention by committing crimes.

The project focuses on gameplay programming and city simulation, featuring police AI, a wanted system, NPC interactions, and an autonomous traffic system.

## My Contributions

I was the sole programmer responsible for the game's gameplay systems and technical implementation.

### Police AI and Wanted System

- Developed a centralized wanted system with crime reporting, configurable wanted duration, and automatic wanted-state clearing.
- Implemented police AI using a five-state behavior system: **Patrol, Move to Crime, Chase, Shooting, and Search**.
- Developed police detection using configurable hearing radius, visual detection radius, field of view, and line-of-sight checks.
- Implemented police investigation of reported crime locations.
- Developed pursuit and combat behaviors, including ranged shooting and searching for the player's last known position.
- Implemented a police reinforcement system triggered by police kills, with a randomized chance of spawning additional officers near reported crime locations.

### Autonomous Traffic Simulation

One of the main technical features of the project is its configurable, node-based traffic simulation.

- Developed a road network system configurable directly in the Unity Editor.
- Implemented road connections with configurable speed limits, turn directions, curved paths, and optional traffic-light references.
- Developed curved vehicle navigation using control points and Catmull–Rom spline interpolation.
- Implemented autonomous vehicle movement, including route selection, acceleration, deceleration, and rotation.
- Developed a vehicle spawning system using configurable spawn nodes and distance checks.
- Implemented traffic-light coordination with alternating signal groups, configurable green and yellow durations, and all-red intervals.
- Developed intersection detection and vehicle priority handling, including left-turning vehicles yielding to vehicles going straight.
- Implemented obstacle detection using forward raycasts.
- Developed pedestrian-aware crosswalk behavior, making vehicles stop while pedestrians are crossing, even when the traffic light is green.
- Added vehicle presentation details, including functional brake lights and speed-dependent idle vibration.
- Implemented stuck-vehicle detection and automatic despawning.

### Pedestrian AI

- Developed a node-based pedestrian navigation system using Unity NavMesh Agents.
- Implemented configurable pedestrian routes with randomized next-node selection.
- Added waiting behavior at designated nodes and crosswalks.
- Implemented normal and panic behaviors, allowing pedestrians to flee when attacked.
- Integrated pedestrian crime reporting with the wanted system.
- Connected pedestrian movement states with character animations.

### Gameplay Systems

- Implemented NPC health, damage, death, and pickup-drop systems.
- Developed shooting mechanics and weapon interactions.
- Implemented mission and objective systems based on designs provided by my collaborator.
- Implemented NPC dialogue interactions using dialogue content written by my collaborator.
- Created and customized most of the game's UI using Unity's UI systems.

## Collaboration

My collaborator contributed to the project by:
- Designing the city map layout using purchased assets.
- Writing NPC dialogue.
- Designing missions and their objectives.

I was responsible for programming and implementing the gameplay systems, AI, traffic simulation, and most UI customization.

## Technologies

- **Engine:** Unity 6
- **Language:** C#
- **Tools:** Visual Studio, Git

## Platforms

- **Android:** Completed build; primary target platform.
- **PC:** Unfinished development build.

## Assets and Credits

Character models, vehicle models, animations, and other visual assets were sourced from purchased or publicly available third-party assets. These assets were integrated into the project and were not created by me.

## Project Status

**Prototype — core gameplay systems implemented.**

The project demonstrates the implementation of several interconnected gameplay systems, but it is not a finished or fully polished game.

## Media and Links

- [Gameplay Video](VIDEO_URL)
- [Source Code](REPOSITORY_URL)
- [Play the Game](ITCHIO_URL)

### 🎮 SurviveOrDie

A third-person single-player survival game set on a WW2 beach battlefield. Survive waves of zombies while managing limited ammunition, food, and water, and use collected wood to build temporary barricades.

**My work**

* Developed and integrated the core gameplay systems.
* Implemented zombie AI with patrol, chase, attack, and reset states.
* Implemented wave-based zombie spawning.
* Developed weapon systems with single-fire, burst-fire, and automatic fire modes.
* Implemented bullet spread and accuracy based on aiming and player movement.
* Implemented resource spawning and pickup systems for ammunition, food, water, and wood.
* Developed a wood inventory and destructible barricade system.
* Created and customized the game's UI using Unity's UI systems.
* Integrated character controllers, animations, gameplay systems, and third-party assets.

**Built with:** Unity · C#

**Assets:** Character models, animations, and other visual assets were sourced from publicly available third-party assets. Programming, gameplay systems, integration, and most UI customization were done by me.

[Source Code](REPOSITORY_URL) · [Play](ITCHIO_URL) · [Gameplay Video](VIDEO_URL)

---

