---
layout: page
title: Digital-twin-assisted physical layer
description: Using a calibrated ray-traced model of a factory floor to improve channel estimation, neural receivers and rate selection.
importance: 1
category: main project
related_publications: true
---

Indoor factories are full of metal and machinery, which makes their wireless channels hard to estimate from pilots alone. This project gives the receiver a second source of information: a ray-traced digital twin of the space {% cite rahman2025dtphy rahman2026dtota %}. A related study measures and models how noise from the machines themselves affects OFDM reception {% cite oyedum2025noise %}.

- **Build and calibrate.** We model an indoor manufacturing space at Rutgers in 3D and tune its material properties against 3.5 GHz channel measurements, using differentiable ray tracing in Sionna RT.
- **Estimate.** The twin's predicted channel serves as a prior for least-squares and LMMSE channel estimation.
- **Learn.** A neural receiver is trained only on synthetic data from the twin, then run on real captures without retraining.
- **Adapt.** The twin guides the choice of modulation and coding scheme for each location.
- **Validate.** Each part is tested on over-the-air captures from USRP radios on the COSMOS/ORBIT testbed.

**Tools:** Sionna RT, Python, USRP X310 and B205mini
