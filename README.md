<p align="center">
  <img src="assets/cover.png" alt="Cover: antennas and nodes exchanging packets over a hexagonal grid" width="100%" />
</p>

# Network Analysis and Simulation

Tools and examples to analyze and simulate networks, developed for the course [Network Analysis and Simulation](https://didattica.unipd.it/off/2020/LM/IN/IN2371/002PD/INP9087850/N0) at the University of Padova.

| Part | Folder | Content |
| --- | --- | --- |
| [Statistical tools](#statistical-tools) | [`statistical_analysis`](theoretical_tools/statistical_analysis) | Confidence intervals, correlations and data visualization |
| | [`RNG`](theoretical_tools/RNG) | Random number generators and their limits |
| | [`variance_reduction`](theoretical_tools/variance_reduction) | Antithetic and control variates |
| [Python simulations](#python-simulations) | [`multihop_GeRaF`](multihop_GeRaF) | Geographic random forwarding |
| | [`SINR_systems`](SINR_systems) | Systems with noise and interference |
| | [`single_server_queue`](single_server_queue) | A queue with a single server |
| [ns-3 simulations](#ns-3-simulations) | [`udp_echo`](udp_echo) | UDP echo between two nodes |
| | [`bus`](bus) | A point-to-point link and a CSMA bus |
| | [`TCP/2nodes`](TCP/2nodes) | TCP between two nodes |
| | [`TCP/overloaded`](TCP/overloaded) | TCP on an overloaded link |
| | [`wireless_net`](wireless_net) | A network with Wi-Fi, point-to-point and CSMA links |
| | [`LENA`](LENA) | An LTE network |

## Statistical tools

### Confidence intervals

This example draws 1,000 samples of 48 numbers, uniformly distributed between 0 and 1. For each sample, the figure shows the mean and its confidence interval. The line marks the true mean, so you can see how often the interval contains it.

<p align="center">
  <img src="theoretical_tools/statistical_analysis/figs/unif_mean_CI.png" alt="Confidence intervals of 1,000 samples compared with the true mean" width="400" />
</p>

### Random number generators

The `RNG` folder contains a class that generates uniform, exponential, geometric, binomial and Poisson random numbers. It also tests how fast and how reliable these generators are.

<p align="center">
  <img src="theoretical_tools/RNG/results/binomial_time_unif_cdf.png" alt="Time needed to generate binomial random numbers" width="800" />
</p>

## Python simulations

### Geographic random forwarding (GeRaF)

GeRaF [1, 2] is a way to forward packets in ad hoc and sensor networks. Nodes use their geographic position, and the next relay is chosen at random among the nodes that receive the packet. The figure compares it with GAF [3]:

<p align="center">
  <img src="multihop_GeRaF/figures/multihop_GeRaF_N100_distance5.png" alt="Average number of hops with GeRaF and GAF" width="400" />
</p>

```bash
cd multihop_GeRaF
python simulation.py --distance 5 --N 100 --density 10
```

### Systems with noise and interference (SINR)

We compute the probability that a packet is received, or lost, in three scenarios:

- **Packet radio.** A packet must reach one user, in an area where the interfering users follow a Poisson distribution.
- **Cellular systems.** A hexagonal cell is surrounded by cells of the same kind.
- **ALOHA.** Similar to packet radio, but every user can be either the receiver or a source of interference.

The results come from Monte Carlo simulations and from numerical integration with Gaussian quadrature. This is an example for packet radio:

<p align="center">
  <img src="SINR_systems/figures/packet_radio.png" alt="Results for the packet radio scenario" width="500" />
</p>

### Single server queue

This is a discrete-time simulation of a queue with one server and a buffer of limited size. A user cannot leave in the same time slot in which they arrive. We study two cases:

| Case | Arrivals in a slot | Service time |
| --- | --- | --- |
| 1 | One or two arrivals with probability $a$ each, and none with probability $1 - 2a$, where $0 \le a \le 0.5$ | One slot per user |
| 2 | One or no arrivals, with probability 0.5 each | Geometric, with parameter $b$ |

The figures show the size of the queue over time in the first case, for different values of $a$:

<p align="center">
  <img src="single_server_queue/figures/queue_size_vs_time_a=0.25.png" alt="Queue size over time with a = 0.25" width="400" />
  <img src="single_server_queue/figures/queue_size_vs_time_a=0.33.png" alt="Queue size over time with a = 0.33" width="400" />
  <img src="single_server_queue/figures/queue_size_vs_time_a=0.50.png" alt="Queue size over time with a = 0.50" width="400" />
</p>

## ns-3 simulations

Most of these simulations are adapted from the [ns-3 tutorial](https://www.nsnam.org/docs/tutorial/html/). To run one, copy its `.cc` file to the `scratch` folder of ns-3, then run it from the main folder of ns-3. For example:

```bash
./waf --run scratch/UdpEchoClientServer
```

Most folders also contain a script with the commands we used.

**UDP echo.** Two nodes connected by a point-to-point link:

<p align="center">
  <img src="udp_echo/scheme.jpeg" alt="Two nodes connected by a point-to-point link" width="400" />
</p>

**Bus.** A point-to-point link and a variable number of CSMA nodes:

<p align="center">
  <img src="bus/scheme.jpeg" alt="Point-to-point link connected to a CSMA bus" width="500" />
</p>

**TCP between two nodes.** Used to test callback functions and tracing:

<p align="center">
  <img src="TCP/2nodes/scheme.png" alt="Network with two TCP nodes" width="300" />
</p>

**Overloaded TCP.** Simulates a network with an overloaded link:

<p align="center">
  <img src="TCP/overloaded/scheme.png" alt="Network with an overloaded link" width="400" />
</p>

## References

1. M. Zorzi and R. R. Rao. *Geographic Random Forwarding (GeRaF) for Ad Hoc and Sensor Networks: Multihop Performance*. IEEE Transactions on Mobile Computing, 2(4), 2003.
2. M. Zorzi and R. R. Rao. *Geographic Random Forwarding (GeRaF) for Ad Hoc and Sensor Networks: Energy and Latency Performance*. IEEE Transactions on Mobile Computing, 2(4), 2003.
3. Y. Xu, J. Heidemann and D. Estrin. *Geography-Informed Energy Conservation for Ad Hoc Routing*. Proceedings of the 7th International Conference on Mobile Computing and Networking, 2001.
