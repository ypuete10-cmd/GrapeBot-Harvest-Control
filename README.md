# GrapeBot Harvest Control

**Independent HMI concept prototype for supervised grape harvesting, adapted from the IMP-AgriBot dashboard.**

> **Simulated sensor values and demonstration events only.** This is a laptop-based functional mockup, not a field-deployed harvesting system. The detection results, confidence scores, position tags, depth readings, weather values, metrics and harvest records shown in the interface are illustrative—not measured experimental results.

## Project overview

GrapeBot Harvest Control is a browser-based operator-interface prototype. It demonstrates how a human operator could review suggested grape-stem cut points, submit a correction, inspect position-tagged harvest events and identify samples marked for later review.

The project was developed independently by adapting the IMP-AgriBot Mission Control interface. It is not an official Hokkaido University implementation and does not include a working grape detector, 3D cut-point estimator, robotic harvesting controller or model-retraining pipeline.

## What the prototype demonstrates

- A robot-monitoring dashboard with camera, sensor, map and event-log regions.
- Three numbered candidate cut points with the current suggestion highlighted.
- An interactive freehand correction flow: select **Correct cut point**, click the image and submit the pending correction.
- A harvest log with illustrative row/post position tags, confidence values, cut outcomes and correction indicators.
- Clickable harvest-log rows for flagging or unflagging entries.
- A retraining-dataset view through the **In set** column, coloured log rows and summary values.

## Operator workflow represented

1. Review the three scored/ranked candidate cut points and the suggested candidate.
2. Correct the suggested location when necessary. The current HTML implements freehand image correction; direct one-click selection of a numbered candidate is a proposed interaction, not a completed feature.
3. Submit the pending correction. In this mockup, submission updates the interface and session counter without writing a persistent training dataset.
4. Review confidence, position-tagged events and retraining-set indicators in the teaching panel and harvest log.

The confidence threshold, timeout, hold counter and seasonal labels illustrate the proposed interface behaviour. The current HTML does not enforce confidence-gated robot control or perform retraining.

## Run locally

### Requirements

- Python 3
- A modern web browser
- Internet access for the Leaflet and roslib.js CDN assets

No package installation or build step is required.

From the repository root, run:

```bash
python3 -m http.server 8080
```

Then open:

```text
http://localhost:8080
```

Press `Ctrl+C` in the terminal to stop the server.

### Try the correction flow

1. Select **Correct cut point**.
2. Click a location in the simulated camera frame.
3. Select **Submit correction** and observe the pending state and session counter.
4. Click a harvest-log row to flag or unflag it.

Robot-control buttons and roslib.js bindings are inherited interface elements. They do not constitute a robot backend or a validated safety system.

## Screenshots

### Teaching panel

![Teaching panel with candidate information, correction controls and illustrative review settings](docs/screenshots/teaching-panel.png)

### Harvest log

![Harvest log with illustrative position tags, confidence values, cut outcomes and retraining-set indicators](docs/screenshots/harvest-log.png)

## Project structure

```text
GrapeBot-Harvest-Control/
├── index.html                    # Dashboard HTML, CSS and JavaScript
├── field.jpg                     # Original simulated camera-frame artwork
├── README.md
└── docs/
    └── screenshots/
        ├── teaching-panel.png
        └── harvest-log.png
```

## Scope and safety

This repository is intended for interface demonstration and internship portfolio review. It does not implement persistent event storage, stem detection, depth estimation, autonomous robot control, emergency-stop hardware or model training. Physical robot integration would require a separately implemented robot stack and independent safety validation.
