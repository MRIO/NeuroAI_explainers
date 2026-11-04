# NeuroAI Explainers

A collection of self-contained, interactive explainers about computational neuroscience, dynamical systems, and neural networks. Most demos run entirely in the browser: open a link below and experiment with the controls.

The collection deliberately varies in depth. Some pages are compact demonstrations of one mechanism; others are longer, multi-stage explainers with mathematical and scientific context. Each project README describes its scope and intended use.

## Live demos

GitHub Pages serves the demos directly from this repository.

### Neurons, sensory systems, and receptive fields

- [Shishi-odoshi leaky integrate-and-fire neuron](https://mrio.github.io/NeuroAI_explainers/LIF%20Bird/shishi-odoshi-neuron.html) — explore input current, leak, threshold, reset, and refractoriness through a simulated Japanese water clapper.
  - Explanation: [project README](LIF%20Bird/README.md)
- [Adaptive exponential (AdEx) spiking neuron phase space](https://mrio.github.io/NeuroAI_explainers/Spiking%20Neuron%20%28AdEx%29/adex_phase_space_v5.html) — explore AdEx trajectories, nullclines, and firing behavior.
  - Explanation: [project README](Spiking%20Neuron%20%28AdEx%29/README.md)
- [LGN ON/OFF center-surround cells](https://mrio.github.io/NeuroAI_explainers/LGN_on_off_cells/lgn_on_off_center_surround.html) — interact with center-surround receptive fields.
  - Explanation: [project README](LGN_on_off_cells/README.md)
- [DIY receptive field](https://mrio.github.io/NeuroAI_explainers/Receptive%20Field%20explainer/receptive_field_explainer.html) — build and probe a neuron's receptive field.
  - Explanation: [project README](Receptive%20Field%20explainer/README.md)
- [Reichardt–Hassenstein motion detector](https://mrio.github.io/NeuroAI_explainers/motion_detector/reichardt-hassenstein-explainer.html) — see how delay-and-correlate circuits detect visual motion.
  - Explanation: [project README](motion_detector/README.md)

### Networks and dynamics

- [E–I balanced LIF network](https://mrio.github.io/NeuroAI_explainers/E-I%20Networks/index.html) — explore excitation–inhibition balance in a Brunel-style spiking network.
  - Explanation: [project README](E-I%20Networks/README.md)
- [E–I balanced network (standalone version)](https://mrio.github.io/NeuroAI_explainers/E-I%20Networks/E-I_balanced_network.html) — an alternate implementation of the balanced-network demo.
  - Explanation: [project README](E-I%20Networks/README.md)
- [Two Neuron Recurrent Dynamics](https://mrio.github.io/NeuroAI_explainers/Two%20Neuron%20Recurrent%20Dynamics/two_neuron_dynamics_simulator.html) — analyze small recurrent modules through traces, phase portraits, nullclines, fixed points, and local stability.
  - Explanation: [project README](Two%20Neuron%20Recurrent%20Dynamics/README.md)
- [Echo State Decoder: Figure-Eight Arm](https://mrio.github.io/NeuroAI_explainers/Echo%20State%20Decoder/) — train a linear readout from a fixed random reservoir to drive a two-joint arm along a figure-eight path.
  - Explanation: [project README](Echo%20State%20Decoder/README.md)
- [Feedforward neural networks](https://mrio.github.io/NeuroAI_explainers/FFNN%20explainer/FFNN_explainer.html) — a neuroscientist-oriented guide to feedforward computation.
  - Explanation: [project README](FFNN%20explainer/README.md)
- [Network propagation](https://mrio.github.io/NeuroAI_explainers/Network%20Propagation%20Demo/propagation_examples.html) — compare activity propagation through ring and feedforward networks.
  - Explanation: [project README](Network%20Propagation%20Demo/README.md)
- [Why delay kills stability](https://mrio.github.io/NeuroAI_explainers/Stability%20and%20Delays/delay_instability_explainer.html) — investigate how transmission delays destabilize feedback systems.
  - Explanation: [project README](Stability%20and%20Delays/README.md)
- [Vector Field Studio](https://mrio.github.io/NeuroAI_explainers/Vector%20Field%20Studio/vector-field-studio.html) — create and inspect two-dimensional dynamical systems.
  - Explanation: [project README](Vector%20Field%20Studio/README.md)
- [RNN Eigenspace Explorer](https://mrio.github.io/NeuroAI_explainers/RNN%20eigen%20explorer/rnn_eigen_explorer.html) — connect recurrent weights, eigenvalues, and trajectories.
  - Explanation: [project README](RNN%20eigen%20explorer/README.md)
- [Small RNN Eigenspace Explorer](https://mrio.github.io/NeuroAI_explainers/small%20RNN%20eigenspace%20explorer/) — a compact version of the RNN eigenspace demo.
  - Explanation: [project README](small%20RNN%20eigenspace%20explorer/README.md)
- [Random recurrent network return maps](https://mrio.github.io/NeuroAI_explainers/Dynamics%20of%20RNN%20Reservoirs/rrnn-return-maps.html) — reproduce the qualitative return-map analysis of autonomous and stimulus-forced recurrent activity from Daucé et al. (1998).
  - Explanation: [project README](Dynamics%20of%20RNN%20Reservoirs/README.md)

### Learning and plasticity

- [Through the Keyhole: Autoencoders](https://mrio.github.io/NeuroAI_explainers/Autoencoder/autoencoder_explainer.html) — explore how a network learns compact latent codes by reconstructing pictures through a narrow bottleneck.
  - Explanation: [project README](Autoencoder/README.md)
- [Stabilizing Hebbian Learning: Oja's Rule](https://mrio.github.io/NeuroAI_explainers/Stabilizing%20Hebbian%20Learning/oja_rule.html) — see how Oja's rule keeps Hebbian weights bounded while extracting the strongest correlated input direction.
  - Explanation: [project README](Stabilizing%20Hebbian%20Learning/README.md)
- [Hebbian learning from a camera](https://mrio.github.io/NeuroAI_explainers/Hebb%20in%202D/Hebb_and_camera.html) — drive a recurrent neural sheet with camera luminance and inspect covariance-based Hebbian changes in its sparse recurrent weights.
  - Explanation: [project README](Hebb%20in%202D/README.md)

### Multilayer and mean-field experiments

- [Layered neural sheet](https://mrio.github.io/NeuroAI_explainers/Multi%20Layer%20Meanfield%20Network/) — explore propagation, recurrence, feedforward and feedback coupling, and single-neuron traces across three tanh neural sheets.
  - Explanation: [project README](Multi%20Layer%20Meanfield%20Network/README.md)

## Running locally

Clone the repository and open any HTML file in a modern browser. The demos are static and generally require no build step, although some load JavaScript libraries from public CDNs and therefore need an internet connection.

## License

Released under the [MIT License](LICENSE).

Conceived, curated, and reviewed by [Mario Negrello](https://neuro.nl/research/MarioNegrello).
