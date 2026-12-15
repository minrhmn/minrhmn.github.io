---
layout: page
title: Machine twins at the 5G edge
description: Connecting a milling machine to its digital twin over a private 5G network.
importance: 3
category: side projects
---

My other projects use a digital twin of the space around a radio link. Here the twin is of the machine itself, and the wireless link is what connects the two. A digital twin of a milling machine can detect harmful vibration and suggest a correction, but only if sensor data reaches it quickly. In this collaboration with manufacturing researchers at Rutgers, we stream sensor data over 5G to a twin running on an edge server and send its instructions back to the machine.

My part is the 5G system: the network architecture, the data path between machine and twin, and measurements of end-to-end latency.

**Tools:** OCUDU, Open5GS, USRP, 5G modems, edge computing
