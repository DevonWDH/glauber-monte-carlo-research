# Glauber Monte Carlo model in Python

**Devon (Dihuan) Wang — coauthored computational physics research project (2023)**

[Portfolio index](https://github.com/DevonWDH/agentic-ai-portfolio)

This early research project investigated the initial collision geometry of heavy ions using a Python implementation of the Glauber Monte Carlo model. The team's manuscript, *Python Implementation of Glauber Monte Carlo Model*, describes the simulation, comparisons to established calculations, and an exploratory event-shape metric. The project was developed before the widespread adoption of GPT-based tools and did not use GPT or agentic AI.

## Research question

The geometry of the overlap region formed in a heavy-ion collision is relevant to studies of the medium's subsequent evolution, but it cannot be directly measured from the initial event. The project explored how a Monte Carlo model can estimate geometric quantities and how a practical Python implementation can support further computational investigation.

## Model and computational approach

- Sample nucleon positions under hard-sphere and Woods-Saxon density models.
- Model the impact parameter and determine interacting nucleons geometrically in the transverse plane.
- Calculate participant and collision counts, and quantify overlap geometry using eccentricity and triangularity measures.
- Use the Python/NumPy implementation to evaluate distributions over many simulated collision events.
- Explore a candidate event-shape metric that incorporates the population of participants near the principal axes of the overlap region.

## Findings reported by the team

The manuscript reports simulations of 100,000 lead-ion collision events for comparisons of participant and collision counts versus impact parameter, and eccentricity and triangularity versus participant count. It also reports a one-million-event simulation for the exploratory event-shape metric.

The resulting distributions were visually consistent with trends from established Glauber Monte Carlo calculations. The manuscript explicitly identifies quantitative benchmark comparisons as future work, so this should be understood as a qualitative comparison rather than comprehensive statistical validation.

The exploratory metric showed a complex relationship with participant count. It was a preliminary investigation, not a demonstrated replacement for established observables.

## Scope and limitations

The model was deliberately simplified: for example, minimum nucleon separation and nuclear-center recentering were not implemented. The manuscript discusses these omissions and opportunities for more detailed quantitative benchmarking. The results described here are the team's reported historical findings; this portfolio entry does not claim to independently rerun or validate the simulation.

## Contribution and provenance

I was one of four coauthors of the 2023 manuscript. My individual contributions were reviewing the relevant scientific literature and implementing the Woods–Saxon nuclear-density model in Python. The broader simulation and manuscript were collaborative work; this summary does not claim sole authorship of the implementation or results.

References consulted in the team manuscript include published descriptions of the PHOBOS Glauber Monte Carlo model and scientific studies of collision geometry and triangular flow.

[Read the full eight-page coauthored research manuscript](Python_Implementation_of_Glauber_Monte_Carlo_Model.pdf). The public copy preserves the paper and its original figures, with the corresponding author's contact email omitted. The original shared source code is not included.

**AI disclosure:** Codex helped prepare this portfolio summary from the historical manuscript. No GPT-based or agentic AI tools were used in the original project.
