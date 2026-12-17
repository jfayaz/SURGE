## Seismic-source observability Using Receiver-Graph Evolution (SURGE)

This presents SURGE, a framework for seismic-source observability using receiver-graph evolution, which represents each earthquake as a causal sequence of station graphs. The first P-wave trigger starts the warning clock, stations enter the graph only after their relative arrivals are observed, and intensity measures (IMs) computed from the available waveforms evolve over successive time windows (TW). Each graph is defined by its active station count (K), receiver geometry, differential arrival timing and waveform maturity. The SURGE-GNN model, a graph neural network (GNN) embedded within this framework, uses these evolving observations to estimate magnitude, focal depth and epicentral location relative to the first-trigger station. A validity-masked time-difference-of-arrival prior provides an initial physics-based location hypothesis, while S-to-P-wave arrival-time differences (when available) provide additional propagation constraints. Covariance-aware Bayesian updating then fuses the sequence of graph-state estimates as the earthquake unfolds while making predictions at each state.


<img width="3990" height="2857" alt="Fig-A_SURGE_pipeline" src="https://github.com/user-attachments/assets/cebcaae4-818b-4cd7-92e1-dd385137050f" />


Download the code from the following Dropbox link

    https://www.dropbox.com/scl/fo/toecpybm2zns21urr3585/ADjHECHgRT4ZkWtUHxp31fE?rlkey=5td0rqygb06gppahn37bcp264&dl=0


Reference:

    Jawad Fayaz, Sergio Ruiz, and Rodrigo Astroza (under-review). "More Stations or More Seconds? Real-Time Earthquake Source Observability with Physics-Informed Bayesian Graph Learning".
