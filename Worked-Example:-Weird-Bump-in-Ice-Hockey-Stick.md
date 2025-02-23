## Background

Harvest control rules with a strict 'ice hockey stick' shape, which have a linear increase in target ER between a lower and upper reference point, create a "bump" in target spawner abundance over that range (i.e., target spawner abundance *increases* as run size *decreases*. The bump is more pronounced if (1) the reference points are closer together, and (2) the ER cap is higher. 



## Illustration

To be inserted
![HockeyBump](https://github.com/user-attachments/assets/6ba6cd15-9b5e-43d3-b65e-9a1e77527c58)


## Key Points

* *The bump may be intentional.* A hockey-stick harvest rule with a steep drop in ER below an upper reference point may perform well in forward simulations and may make theoretical sense: If a stock or aggregate drops to very low abundance, the fastest way out of the hole is to take drastic action and manage for a very high probability of fast rebuilding. This can improve performance over the simulation time horizon across a set of random trajectories. 
* *The bump may not make much difference in simulation world.*: Two aspects of a simulation model can mask the effect of the slope between the lower and upper reference points: (1) productivity assumption: if most years in the simulation have run size well above the upper reference point, then only the chosen ER cap will have a substantial effect, (2) outcome uncertainty: if in-season estimation and fishery implementation are modelled with realistic levels of uncertainty, then simulated deviation from the target spawner abundance may exceed the size of the bump.
* *The bump may be missed by the planning process.*: If the communication materials used in planning and implementation processes only show the ER version of the hockey-stick harvest control rule, then most participants in these processes are likely not aware of this quirk in the target escapement, *until it happens during a season and the process has to scramble to adapt the HCR on the fly*. 
* *The "field hockey stick" version of the harvest control rule avoids the bump*: It sets up 3 zones: (1) no or limited fishing zone, (2) fixed escapement zone, (3) ER cap zone. The [wiki page for the Fraser Sockeye HCR](https://github.com/SOLV-Code/Harvest-Strategy-Types/wiki/Worked-Example:-Fraser-Sockeye-TAM-Rule) has a detailed explanation.
* *The "stepped ER" type of harvest rule is really just several ice-hockey sticks in a row, and results in multiple bumps!*". The [Fraser Chum Clockwork harvest rule](https://github.com/SOLV-Code/Harvest-Strategy-Types/wiki/Worked-Example:-Fraser-Chum-%22Clockwork%22-Stepped-Harvest-Strategy) is a real-world  example.

## Specific Example: Ice Hockey Stick Linked to Biological Benchmarks

Three standard biological benchmarks can be used to specify a hockey stick HCR

* Smsy: spawner abundance that maximizes long-term average yield (assuming stable productivity)
* Umsy: sustainable exploitation rate (actually ER that maintains the stock at Smsy when the stock is at equilibrium)
* Sgen: spawner abundance that allows rebuilding to Smsy in one generation in the absence of fishing

For example, the harvest rule could be specified as :

- Target ER is 0% below a lower fisheries reference point set at Sgen
- Target ER is at Umsy above  an upper fisheries reference point set at 80% Smsy
- Target ER increases linearly between the lower and upper fisheries reference points.

A recent [Fraser Pink analysis](https://github.com/SOLV-Code/Harvest-Strategy-Types/wiki/Worked-Example:-Fraser-River-Odd%E2%80%90year-Pink-Salmon) explores this version of a HCR.

For a given capacity assumption (Ricker *b*), the three benchmarks are a function of the productivity assumption (Ricker *a*), but they respond differently to changes in the productivity parameter, and therefore resulting changes in the shape of the HCR are complex.  

The animation below shows that 
- At low productivity, Smsy is low and Sgen is close to Smsy (Panel A) and Umsy is low (Panel B), resulting in a hockey stick rule that has a steep that isn't very high (Panel C), which corresponds to a small bump in target spawners between the lower and upper reference points (Panel D).
- As we increase the productivity assumption, Smsy increases and Sgen decreases after a small initial incease (Panel A), Umsy increases (Panel B), resulting in a hockey stick HCR with a step that is less steep but to a higher level (Panel C), which corresponds to a bigger and bigger bump in target spawners between the lower and upper reference points (Panel D).

The animation was created using [this script](https://github.com/SOLV-Code/Harvest-Strategy-Types/blob/main/Explorations/HockeyStickBump_vs_Ricker_a/Bump_script.R) to make individual high-res png files, then fed them into [ezgif.com GIF Maker](https://ezgif.com/maker).




![Bump_Animation](https://github.com/user-attachments/assets/0eb14a7d-4d3f-424f-925f-5174f0d91b8d)
