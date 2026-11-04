# Hebbian Learning from a Camera

This demo turns a live camera image into activity on a 100×100 recurrent neural sheet. Camera luminance is centered and injected into the matching neurons, while sparse recurrent connections adapt through a covariance-based Hebbian rule.

For each plastic connection, the update correlates the pre- and postsynaptic deviations from their running mean activities. The controls expose the learning rate, averaging window, weight freezing, recurrent gain, Dale’s-rule constraint, and camera strength, making it possible to compare activity before, during, and after learning.

## What to explore

- Start the camera and enable it as network input.
- Compare the moving stimulus with camera-driven spatial patterns.
- Change the learning rate and averaging window, then freeze the weights.
- Inspect the aggregated adjacency matrix as recurrent structure changes.

Camera access requires HTTPS or localhost and explicit browser permission.

## Open

- [Local demo](Hebb_and_camera.html)
