<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Salinthip Keereerat, College of Computing, Prince of Songkla University, Phuket Campus" width="100%">
</picture>
</p>

I study why multi-hop IoT networks lose packets, and how routing can steer traffic around unreliable relays. My thesis research is at the College of Computing, Prince of Songkla University, Phuket Campus. I am applying to master's programmes to continue in this area.

**Research interests:** IoT and wireless mesh networks · reliable routing · network simulation · reproducible experiments

## Thesis research

### [Analysis of Gateway-Centric IoT Wireless Mesh Networks Using NS-3](https://github.com/SalinCalyna/-iot-network-performance-ns3)

| Question | What I found in simulation |
|---|---|
| Can routing avoid unreliable relays? | With 3 high-risk relays among 30 sensors, risk-aware routing raised packet delivery by **23.18 percentage points** over static routing (10 seeds, 95% CI 19.81 to 26.54). |
| What does avoiding them cost? | 95th-percentile delay rose by 4.1 to 9.1 ms with 1 to 3 high-risk relays. |
| Why were 802.11b packets disappearing? | Most of the unexplained loss came from an ARP artifact. I re-ran the core experiments with it removed. |

The risk-aware result is an upper bound, because the router knows each relay's risk exactly. The repository documents this and the other limitations.

**[Explore the live dashboard](https://salincalyna.github.io/-iot-network-performance-ns3/site/index.html)** · [Methodology](https://github.com/SalinCalyna/-iot-network-performance-ns3#methodology) · [Reproducibility](https://github.com/SalinCalyna/-iot-network-performance-ns3#reproducibility)

## Methods and tools

- **Simulation:** ns-3, C++, IEEE 802.11b, Wi-Fi 6, AODV, OLSR
- **Analysis:** Python, pandas, Matplotlib, matched-seed comparisons, confidence intervals
- **Web:** TypeScript, Next.js, JavaScript, Flask, Prisma

## Other work

- **[Computer Security Labs](https://github.com/SalinCalyna/Com-Security):** Python coursework on block ciphers, hashing and message authentication.
- **[Meo Tailtreats](https://github.com/SalinCalyna/meo-tailtreats):** a pet shop web app with product pages, a cart and login, built with Next.js and Prisma.
- **[Salina Tarot](https://github.com/SalinCalyna/Salina-Tarot):** a Thai and French tarot web app. [Try it](https://salincalyna.github.io/Salina-Tarot/).
