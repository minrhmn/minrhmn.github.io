---
layout: page
title: Device-free localization with RFID
description: Finding a person who carries no device, using passive RFID tags and a ray-traced model of the room.
importance: 2
category: side projects
---

A person standing in a room changes the radio signals that pass near them. This project uses those changes to estimate where the person is, without asking them to carry anything. The setup is a WINLAB conference room with passive RFID tags on its surfaces and a single reader with four antennas.

Learning-based localization needs many labeled measurements, and each one requires someone to stand at a known spot. As in my [main project]({{ '/projects/1_dt_phy/' | relative_url }}), a digital twin can help:

- **Model.** We simulate the link between every antenna and tag with Sionna RT in a 3D model of the room.
- **Calibrate.** We align the simulated signal phase with measurements by estimating cable delays and phase offsets in the empty room.
- **Localize.** We study tomographic imaging, which needs no training data, and neural networks pre-trained on simulated data and fine-tuned on a few real measurements.

**Tools:** Sionna RT, Python, UHF RFID
