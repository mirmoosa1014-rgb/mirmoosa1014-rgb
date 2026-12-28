<picture>
  <source media="(prefers-color-scheme: dark)" srcset="dark.svg">
  <img src="light.svg" width="100%" alt="Moosa Mir. High school student in Texas working on simulation, applied machine learning and embedded control.">
</picture>

I build simulators and small machine learning models, then test them against simple baselines. When the baseline wins, I publish that too.

**Contact:** [mirmoosa1014@gmail.com](mailto:mirmoosa1014@gmail.com)

### Research

- **Getting started with [Edward Oughton's](https://science.gmu.edu/directory/edward-oughton) research group at George Mason University.** The group studies how space weather, such as solar storms, affects satellites and the people and businesses that rely on them. [Read the university's overview](https://www.gmu.edu/news/2026-10/nsf-grants-support-novel-space-weather-prediction-models-and-cybersecurity-could-help).
- **Getting started with the [DREAMS Lab](https://dreams-lab.github.io/) at Arizona State University, led by [Jnaneshwar Das](https://search.asu.edu/profile/3327973).** The lab builds robots that explore and map land, water and other worlds, and tests their missions in detailed virtual copies of real places, including the Moon's south pole. I've started by reviewing its [public simulation code](https://github.com/DREAMS-lab/digital-twins).
- **Independent research on robot navigation.** I'm studying how a mobile robot can keep finding good paths when its surroundings change and it has little time to compute. It's at an early stage: I'm building and testing established path planners to compare against, and there are no results yet.

### Awards

- **2nd place, ISRC:** Synthetic Sentinels (team project)
- **Honorable mention, Veritas AI Hackathon 2026:** [VitalSign](https://github.com/mirmoosa1014-rgb/VitalSign)

### Featured projects

| Project | What it does | What I measured |
| :-- | :-- | :-- |
| **[VitalSign](https://github.com/mirmoosa1014-rgb/VitalSign)** | Recognizes 12 emergency ASL signs from video and speaks them for ER intake staff. It stays silent when its confidence is too low. Solo project. | 95.4% accuracy on 219 test clips, but 41.7% on 48 of my own webcam clips. Closing that gap is the next problem. |
| **[SwarmOps AI](https://github.com/mirmoosa1014-rgb/swarmops-ai)** | Simulates a warehouse robot fleet and compares three ways to assign jobs, with a live FastAPI and React console. | No collisions recorded in 270 runs. Learned dispatch beat the distance rule on ordinary layouts but lost to the congestion rule. |
| **[OrbitGuard AI](https://github.com/mirmoosa1014-rgb/orbitguard-ai)** | Simulates satellite close approaches with orbit propagation, Kalman filtering and a 3D replay. | The orbit-aware filter cut closest-approach forecast error from 3.4 km to 65 m in simulation. My learned ranker lost to sorting by distance. |
| **[Flood Drone Research](https://github.com/mirmoosa1014-rgb/flood-drone-research)** | Prototype for estimating water depth at low road crossings, with checks that reject bad sensor readings. | 2.3 cm average forecast error versus 6.1 cm for the baseline, on simulated storms. |
| **[CircuitForge](https://github.com/mirmoosa1014-rgb/circuit-forge)** | Digital logic editor with waveforms, shared editing and Verilog export. | All 1,024 input and operation combinations of its example ALU are checked. |
| **[TransitWeave](https://github.com/mirmoosa1014-rgb/transitweave)** | Searches for planet transits hidden in starlight that varies on its own, with an interactive phase-folding viewer. | Detrending raised recovered signals from 8.8% to 70.8% of 216 synthetic test cases. |
| **[Ball-balancing plate](https://github.com/mirmoosa1014-rgb/ball-balancing-plate)** | Arduino firmware for a three-servo plate that senses a ball by touchscreen and tilts to center it, 50 times a second. | In progress: the firmware is written, but it isn't balancing a ball yet. |

### Team projects

Both built with [Krish Bharadiya](https://github.com/TheRollerBlader).

- **Synthetic Sentinels:** a group of AI agents that checks whether possible near-Earth asteroids are real. A YOLO model spots candidates and an XGBoost model classifies their paths. In our simulations, it cut the time analysts spend waiting on results by 71%.
- **[Flood Alert](https://github.com/TheRollerBlader/flood-alert):** a web and phone app that estimates water depth at low road crossings in Collin County, Texas, from live stream gauges and rain forecasts. Congressional App Challenge 2026 entry by a team of four. I worked on crossing data, safety research, field testing and the demo video.

### More projects

- **Chips and computer architecture:** [`rowturn`](https://github.com/mirmoosa1014-rgb/rowturn) (memory scheduling) · [`cacheharbor`](https://github.com/mirmoosa1014-rgb/cacheharbor) (cache sharing) · [`branchscope`](https://github.com/mirmoosa1014-rgb/branchscope) (branch prediction) · [`scrubledger`](https://github.com/mirmoosa1014-rgb/scrubledger) (memory error correction) · [`thermalrelay`](https://github.com/mirmoosa1014-rgb/thermalrelay) (processor heat control) · [`chip-sentinel-ai`](https://github.com/mirmoosa1014-rgb/chip-sentinel-ai) (circuit fault finding)
- **Astronomy:** [`starstack`](https://github.com/mirmoosa1014-rgb/starstack) (image stacking)
- **Environment and sensing:** [`floodlens-ai`](https://github.com/mirmoosa1014-rgb/floodlens-ai) (flood sensor placement) · [`soilquest-ai`](https://github.com/mirmoosa1014-rgb/soilquest-ai) (soil survey planning) · [`fieldzero`](https://github.com/mirmoosa1014-rgb/fieldzero) (sensor calibration)
- **Drones and control:** [`aeromapper-ai`](https://github.com/mirmoosa1014-rgb/aeromapper-ai) (survey route planning) · [`hover-lab`](https://github.com/mirmoosa1014-rgb/hover-lab) (altitude control)

Most of these run on synthetic data. Each README explains its limits and how to run it.
