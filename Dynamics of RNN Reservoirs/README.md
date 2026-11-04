# Random Recurrent Network Return Maps

This interactive explainer is an educational reproduction of the random recurrent neural-network analysis in Daucé et al. (1998). It reconstructs the paper’s qualitative return-map view: autonomous recurrent activity, stimulus-forced activity, and a mean-field map that shows how an input can move the network between dynamical regimes.

The original simulation draw is not available, so the explainer uses documented model parameters together with explicit local random seeds. It is intended to reproduce the reasoning and characteristic behavior, not to claim an exact numerical recreation of the published figures.

## What to explore

- Compare autonomous and stimulus-forced first-return maps.
- Change coupling, thresholds, stimulus statistics, and random seeds.
- Inspect how the stimulus appears as a step across the mean-field map.
- Open the embedded worker code and parameter table to see what is being simulated.

## Open

- [Local demo](rrnn-return-maps.html)

## Reference

E. Daucé, M. Quoy, B. Cessac, B. Doyon, and M. Samuelides (1998). “Self-organization and dynamics reduction in recurrent networks: stimulus presentation and learning.” *Neural Networks* 11, 521–533.
