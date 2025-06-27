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


![SimScreensht](https://github.com/user-attachments/assets/48c29c22-0a20-4d36-b830-2bee5d14e3ee)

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


# Carnivores Analysis

## Carnivore Aggression across 100 runs:

![CarnAggression (1)](https://github.com/user-attachments/assets/61e955cd-7750-438d-831a-58936d765234)

Carnivore aggression starts high (around 0.7–0.9 due to my preset trait values) but dips to near zero multiple times (example, runs 22, 64, 94). In runs 30–60, aggression values rebound into the 0.5–1.0 range before oscillating more broadly in the final quarter. High aggression early on may reflect the Gentic Algorith favoring bold hunters that seize prey at any cost, but the repeated zero spikes suggest that under certain parameter combinations, overly passive strategies, perhaps those avoiding costly fight tactics, momentarily outcompete the aggressive ones.

In summary, I have concluded based on these results, Aggression directly maps to hunt success risk and reward. Early runs reward high aggression because aggressive carnivores hog prey. However, as prey populations deplete or environmental risk increases, low aggression genotypes (which avoid injury or starvation from failed attacks) gain relative fitness. The Genetic Alorithm’s crossover then merges high and low end aggression types, producing mid-range aggression values. Late run fluctuations reveal the algorithm exploring around an optimal aggression “sweet spot”, that balances kill rate with survival risk.


## Carnivore Caution across 100 runs:

![CarnCaution (1)](https://github.com/user-attachments/assets/5ea5ee9e-798c-40ef-9ade-73a0b4f7df47)

Carnivore caution values swing widely but overall trend upward from the early runs, moving upward from a 0.2–0.8 range into more frequent 0.6–1.0 levels by simulation run 100. This suggests that over time, cautious carnivores, those avoiding dangerous encounters with rival predators, gain a survival edge. The Gentic Alorithm’s selection process incrementally amplifies caution once early aggressive/dominant genotypes hit fitness ceilings.

Leading to the hypothis that caution in carnivores reduces risk and energy wasted on failed hunts. While high aggression can secure quick kills, excessive risk-taking leads to mortality or wasted energy, especially as prey becomes scarcer. The GA identifies and amplifies cautious strategies via selection pressure, leading to the upward shift. Occasional dips below 0.2 represent mutation reintroductions of reckless variants, which are then outgrown by the cautious majority.

## Carnivore Curiosity across 100 runs:

![CarnCuriosity (1)](https://github.com/user-attachments/assets/dda87da3-b023-41ff-a562-f4c85e024857)

Curiosity for carnivores shows peaks in early runs with values spanning between 0.7–0.9, during the middle of the 100 sims it dips into near zero, then we see a recovery to mid-range values of 0.4–0.8 and late spikes back above 0.9. This pattern implies that exploratory hunting strategies (meaning the carnivores are actively patrolling new zones) first show signs of high fitness, then become less favored as the system capitalizes on known prey-rich territories, before curiosity resurfaces as prey landscapes shifts or mutates.

Leading me to believe that the GA toggles between exploration and exploitation. Initial curiosity finds rich hunting grounds, once these are discovered, low curiosity allows specialization. As competition between carnivore agents intensifies, stale strategies lose fitness, driving curiosity back up through mutation and crossover to rediscover new zones. The late run resurgence indicates the GA favors renewed exploration once again, after local prey are already fully exploited, reflecting classic genetic algorithm behavior of alternating exploration to exploitation cycles, being somewhat expected as mentioned to me in previous versions of the project by my guidance professor Yvens Rebouças Serpa.

## Carnivore Socialization across 100 runs:

![CarnSocial (1)](https://github.com/user-attachments/assets/39d323fb-94bd-4f27-8c2e-d2b2cce2faf8)

Carnivore socialization values generally remain moderate with a range of 0.3–0.7 but exhibit brief surges to near 1.0 in runs 28, 47, and 72. These spikes suggest that the "pack‐hunting" strategies occasionally emerge as highly advantageous, likely when herd sizes or prey defenses make cooperative attacks more successful. However, the rapid return to moderate socialization implies that the cost of sharing kills prevents a full takeover of highly social genotypes.

This conclusion suggests that the GA explores socialization to enable coordinated hunts, which in certain environmental parameters, outcompete solitary strategies. Peak socialization runs reflect the discovery of “pack advantage” niches, but crossover with low‐socialization tactics reintroduces solitary tactics when group costs outweigh the benefits. The oscillation indicates the GA has not yet converged on a single dominant social strategy meaning more runs need to be run to find a better balance, instead of currently maintaining clear diversity (which is the more expected return in real-world ecosystems).

## Carnivore Laziness across 100 runs:

![CarnLaziness (1)](https://github.com/user-attachments/assets/930eb125-9fe7-480b-93af-c57ea542e7e9)

Carnivore laziness fluctuates between 0 and 1 without a clear linear trend. This suggests an obvious balance where too much rest (high laziness) reduces hunting opportunities, while too little (low laziness) wastes energy. The GA appears to hover around this balanced zone, intermittently testing extremes via mutation. Laziness encodes the trade‐off between patrol effort and energy conservation. The GA identifies that intermediate laziness maximizes net energy gain over many hunts, hence the clustering that we see. Mutations generate occasional extremes, a very lazy carnivore that starves, or on the other hand, a hyper‐active one that exhausts itself, both yielding lower fitness and quickly being marginalized by selection. This steady oscillation around mid-range laziness values is expected of GA convergence toward an energy-saving ecosystem.

# Herbivore Analysis

## Herbivore Caution across 100 runs:

![HerbCaution (1)](https://github.com/user-attachments/assets/c33bfa89-6fff-464d-9889-53b4be2afece)

The herbivore’s caution trait fluctuates widely from near zero to almost one across the 100 simulations, with no obvious trend. Early runs show scattered peaks indicative of some cautious individuals gaining early advantage, but also deep dips where reckless herbivores perhaps overran resource zones. Runs 30–60, the caution values cluster more in the 0.3–0.9 range, suggesting selection favors moderate to high caution once predation pressure stabilizes. Toward the final third, we see frequent spikes back above 0.8, hinting at a population that globally converges on high caution after many generations.

In the context of a genetic algorithm embedded system, high‐caution agents likely favour survival advantages against greed for food sources and thus increasingly dominate via selection and crossover. Early variations allow low-caution individuals to persist briefly, but as predator–prey dynamics stabilize, the fitness landscape rewards cautious strategies in Herbivore agents.

## Herbivore Curiosity across 100 runs:

![HerbCuriosity (1)](https://github.com/user-attachments/assets/079d1bbb-5117-420d-8120-22f9a0d40aa9)

Curiosity values also roam the full 0-1 spectrum, though with a subtle upward trend, seeing that several late-run simulations (runs 65–75 and 90–100) cluster around the 0.8–1.0 range, whereas early runs frequently dip below 0.2. This suggests that exploratory behaviors become more widespread once the simulation “discovers” secure resource patches/paths. Progression in the 100 runs we can see both extremes, indicative of the GA balancing exploration (high curiosity) against exploitation (low curiosity) as fitness signals shift.

Concluding that the GA’s mutation and crossover operations seed a diversity of curiosity levels. Initially, low-curiosity herbivores thrive by sticking to safe foraging grounds. But as the GA explores more of the parameter space, high-curiosity strategies surface, enabling herbivores to find richer feeding sites (more food) and thus achieve higher fitness. The eventual clustering near 1.0 towards the end of the 100 runs suggests convergence on an “optimal” curiosity level where the benefits of discovery outweigh the risks of exposure to predators.

## Herbivore Curiosity across 100 runs:

![HerbSocial (1)](https://github.com/user-attachments/assets/0eec362b-cba0-4091-b3cc-c8953ea6b264)

Socialization starts moderately at a 0.5–0.7 range in the first 20 runs, plunges near zero around run 40, then recovers into a broad 0.4–1.0 band for the remainder of the 100 sim runs. In the middle of the 100 runs, we see a collapse to near-zero in socialization which could reflect scenarios where solitary foraging outperforms group behavior under certain resource distributions. The subsequent rebounds indicate that group defense becomes advantageous once the GA finds parameter combinations that reward cooperative "herding".

In the GA framework, social agents that boost group cohesion may initially be neutral or slightly favoured to lead (due to competition within the herd), resulting in their disappearance around run 40. However, as the algorithm explores combinations of socialization with other traits (ie: caution and curiosity), it uncovers fitness peaks where collective vigilance and alarm calls greatly reduce food seeking.

## Herbivore Laziness across 100 runs:

![HerbLaziness (1)](https://github.com/user-attachments/assets/8f8ce9df-48b0-4e06-a624-c34e7a370baa)

Laziness tends to fall into two main groups. Early runs show both very low and moderate values, mid-simulation runs lean toward moderate laziness of a 0.4–0.8 range, and later runs frequently spike to 0.9–1.0. This suggests that in the herbivore agent system, energy‐conservation strategies become more strongly favoured over time as the population fine tunes its foraging and rest balance. The low laziness outliers that still appear ever so often reflect the GA mutations that momentarily showcase highly active foraging but are then phased out by selection.

I speculate that the GA is trading off the energy cost of movement against the resource gathering benefits of Herbivore activity. Initially, active foragers with low laziness survive well by finding abundant resources, but as competition gets higher, conserving energy between foraging becomes more critical, driving the population toward high laziness genotypes. Widely sporadic "low-laziness" mutations persist but fail to outcompete the energy‐efficient majority, explaining the occasional drops we see in the data being logged.

# Final takeaways
During the course of this simulation project, I have come to understand that the genetic algorithm guided system allowed herbivore and carnivore agent behaviors, from caution and curiosity to aggression and laziness, by selection, recombination, and mutating “genes” in response to certain presets, created a more in depth AI ecosystem in comparison to previous versions of the project. Personally, witnessing simple evolutionary rules that yielded adaptive behaviors highlighted for me the power of diversity and the exploration–exploitation trade-offs in complex systems, and deepened my appreciation for the elegance of genetic algorithms in modeling lifelike dynamics that could essentially attempt to replicate Mother Nature.



