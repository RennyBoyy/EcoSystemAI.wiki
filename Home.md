# EcoSystemAI: Evolution of Predator–Prey dynamics with Genetic Algorithms.
## Project description :
### Introduction
This project, "EcoSystemAI", was developed to be an interactive simulation framework that models predator–prey dynamics in a virtual environment, leveraging genetic algorithms to iteratively refine agent behaviors whilst serving as my first hands-on introduction to AI development and fundamental learning algorithms. At its core, the two designed agents, whether the herbivore or carnivore agent, were characterized by a simple genome of behavioral weights. Namely, aggression, caution, curiosity, socialization, and laziness. Which dictate the agents' decision making priorities. Over a series of simulation runs, agents are expected to compete for resources, pursue or evade one another, and accumulate performance metrics that serve as fitness scores to evaluate the progression of the simulation and the development of their evolution.

Using a sort of tournament selection style, along with crossover, mutation, and elite system, EcoSystemAI’s genetic algorithm (GA) refines behavioral genomes across generations. Carnivores evolve every run with a strong incentive for successful kills and efficient decision making, while herbivores adapt at intervals based on survival time and resource refills. A decision‐penalty mechanism was also implemented to further encourage agents to make more impactful choices. By tuning key parameter mutation rates, reward weights, tournament size, and evolutionary frequency, Analysts can observe emergent hunting strategies, evolving risk aversion behaviors, and dynamic "predator–prey" arms races.

The logging and analysis tools help capture the detailed event streams and performance summaries, enabling analysts to visualize trends in scores, kill rates, chase successes, decision counts, survival times, and energy usage across any number of runs at their disposal. The data exports will help support any deeper statistical or machine-learning exploration that the user deems necessary. EcoSystemAI, in essence, provides both an engaging demonstration of evolutionary computation that was refined through multiple previous versions and a platform for experimenting and teaching myself adaptive multi-agent systems.

### Real‐Time Simulation in Unity
Using Unity’s physics and component system, agents are implemented as modular MonoBehaviour scripts that handle sensing, decision‐making, movement, and lifecycle events.

### Genetic Algorithm for Behavior Evolution
Each agent’s “genome” is a simple vector of behavioral weights. A SimulationManager component orchestrated tournament selection, crossover, mutation, and elitism to iteratively refine weights based on fitness metrics like kills, chases, and survival time.

### Data Logging & Analysis Pipeline
Detailed event logs and CSV exports feed into producing data sheets that guide parameter tuning and highlight emergent strategies.

## Research
Driven by my desire to understand AI concepts at a deeper level, this project began as an exploration of how evolutionary principles can give rise to complex, adaptive behaviors in a simulated ecosystem setting. With Unity’s rich environment and physics engine, I was provided with the perfect sandbox for implementing and visualizing predator–prey dynamics, while a genetic algorithm that was implemented allowed me to iterate on agent “genomes” and observe emergent hunting and evasion strategies. Along the way, I deepened my understanding of core AI building blocks, fitness evaluation structures, elite selection, crossover, mutation, and essentially seeing their effects unfold in real time, which all contributed to an improvement in my skills regarding C# scripting, data logging, and deep data analysis.

## References
Unity Technologies. (2025). MonoBehaviour. https://docs.unity3d.com/ScriptReference/MonoBehaviour.html

Lague, S. (2020, April 14). Genetic Algorithms, YouTube. https://www.youtube.com/watch?v=dlN4HwAcgmo

Brackeys. (2017, January 17). Introduction to AI in Unity, YouTube. https://www.youtube.com/watch?v=vzm2prKBuMM

Code Monkey. (2022, July 15). Genetic Algorithms in Unity, YouTube. https://www.youtube.com/watch?v=NZCCnzX3vEA

## Architecture
### Simulation
For the simulations I ran, each run was 60 seconds, during which all agents, resources, and obstacles were spawned in. Herbivore and Carnivore agents move freely and interact with each other within the environment to accumulate scores through their respective behaviors. At startup, the world is seeded with 25 food sources, 5 water sources, and 5 obstacles. With regards to the seeded values of the agents, they were set to the values of 15 Herbivores and 5 Carnivores per run, to ensure a stable capture of the nature of the genetic algorithm. I executed 100 simulation runs, providing a good dataset from which to draw meaningful conclusions about agent performance and their emergent dynamics. Here you see my simulation manager tool showcasing the settings I set for the basis of my analysis (meaning anyone using this tool can change and swap values to accurate research of actual animal behaviours in the real world and see emergent evolution and interaction patterns).

<div align="center">
  <img src="https://github.com/user-attachments/assets/b77dd559-1113-4a88-87e1-29eeaa04d600" alt="DocImg1" />
</div>

## Simulation Assets
A breakdown of the key GameObjects used in EcoSystemAI and their roles in the simulation.

### Carnivores
* Prefab: CarnivoreAgent
* Role: Predator agents that hunt herbivores.
* Behavior: Seek out prey based on aggression weight, receive fitness rewards for successful chases and kills, and evolve via the GA each run.

### Herbivores
* Prefab: HerbivoreAgent
* Role: Prey agents that forage and evade predators.
* Behavior: Balances curiosity "foraging" and caution "fleeing", refilling energy by consuming Food and Water, and evolve every N amount of runs to improve survival rates.

### Food
* Prefab: Food
* Role: Consumable resource for herbivores.
* Behavior: Restores a fixed amount of energy on consumption, spawns at random positions each run.

### Water
* Prefab: Water
* Role: Secondary resource for both herbivores and carnivores.
* Behavior: Refills energy when consumed, also used by herbivores to sustain longer survival.

### Obstacles
* Prefab: Obstacle
* Role: Static environment features that block movement and line of sight.
* Behavior: Agents navigate around them using separation logic, which adds spatial complexity to hunting and foraging.

### Ground
* GameObject: Ground plane at y=0
* Role: Defines the simulation’s walkable area, agents and environment objects spawn above this surface.

### Migration Zones
* Gameobject: invisible cube uses MigrationZone.cs script
* Role: Two designated areas in the specified simulation zone/spawn area that trigger energy boosts, using MigrationZone.cs script.
* Behavior: When agents enter a zone’s bounds, the agent is provided energy.

## Data Logging

### Event Logging
EcoSystemAI’s event logger captures every in‐simulation occurrence in real time, writing out a chronological stream of actions to the simulations.csv file. Logged events include decision ticks, where each call marks when an agent reevaluates its behavior. State transitions follow when entries like “Hunt,” “Ambush,” “Flee,” and “Refill” occur whenever an agent switches "modes". Chase successes are recorded when a carnivore closes within the chaseSuccessThreshold of prey. Resource interactions, as we will see in “AteFood” and “DrankWater”, log agents' consumable events. Death events are annotated with causes (“Starved” and “RunEnd”) at the moment an agent is removed.

### Each event row:

* Run number and timestamp (implicit via sequence)

* Agent identifier (type and unique name)

* Current energy level and world-space position

* Behavioral weight vector (aggression, caution, curiosity, socialization, laziness)

### Performance Logging
At the end of a carnivore agent’s life (or at simulation end), the performance logger writes a summary to performance.csv containing the run index, agent type and name, a computed fitness score (based on kills or survival), raw performance counters (total kills, chase successes, resource refills) and aggregate metrics (survival time, remaining energy, total decisions, and hunt count). By combining these counters with the GA’s reward structure, each summary entry directly feeds into selection, crossover, and mutation steps for the next generation. This later can also be used to track herbivore performance as the architecture has been set up this way, but for this first analysis iteration, I want to focus solely on carnivore performance

### CSV Outputs & Analysis
* Simulations.csv -
A detailed timeline of Carnivore agent action and state, ideal for tracing individual decision paths, potential future heat-mapping movement patterns, and analyzing event distributions.

* Performance.csv -
A concise table of fitness and high-level performance metrics per agent, ready for run-by-run averaging, correlation analysis, and trend visualization.

## Analysis




