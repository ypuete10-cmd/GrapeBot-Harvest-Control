# GrapeBot Harvest Control

**HMI concept prototype for supervised grape harvesting, independently adapted from the IMP-AgriBot dashboard.**

> **Prototype status — simulated sensor values only.** This repository is a laptop-based functional mockup. The detections, confidence scores, candidate cut points, position tags, depth readings, weather values, session metrics, harvest events and retraining statistics shown in the interface are illustrative. It is not an official Hokkaido University system, has not been field-deployed, and does not perform grape detection, 3D localisation, autonomous harvesting or model retraining by itself.

## Overview

GrapeBot Harvest Control explores how an operator could supervise a grape-harvesting robot and teach it through cut-point corrections. The static web dashboard combines a camera-view mockup, candidate cut-point overlays, manual controls, a teaching panel, a vineyard map, a harvest log and retraining-dataset indicators.

The code runs locally in a browser. A robot connection is **not** required to inspect the interface. The current laptop mockup does not require a ROS installation.

## What it simulates

- Stem detection and detection confidence.
- Three scored/ranked candidate cut points, with one candidate highlighted as the suggestion.
- Robot approach, cutting and correction-status messages.
- Confidence-gated review, including a threshold, timeout and hold counter.
- Row-and-post position tags, depth, row distance and trellis-post counts.
- Temperature, humidity and other session values.
- Position-tagged harvest events and per-vine map status.
- Correction counts, retraining-set membership and baseline/retrained season labels.

**All numeric values and events are demonstration data, not measured experimental results.**

## Operator workflow

The dashboard represents the following proposed supervised-harvesting workflow:

1. **Review three scored candidate cut points.** The camera overlay shows three numbered candidates along the detected stem. The enlarged yellow candidate is the current suggestion; the teaching panel identifies its rank and the detection confidence.
2. **Correct the cut point.** In the intended one-click correction path, the operator selects the correct numbered candidate when one of the alternatives is suitable. If none is suitable, the operator chooses **Correct cut point** and clicks the true location on the image. The current HTML implements the freehand correction path; direct numbered-candidate selection remains a proposed interaction.
3. **Submit the correction.** The operator submits the pending correction to the retraining set. In the laptop mockup this updates the interface and session correction counter only; it does not save a training sample or modify a model.
4. **Use confidence-gated review.** The proposed policy is to proceed above the configured threshold and hold for operator review below it. After a 30-second timeout, the robot would skip the cluster for later manual inspection. The threshold, timeout and hold count are currently illustrative interface elements; the HTML does not enforce this policy.
5. **Inspect position-tagged harvest events.** The harvest log records illustrative row/post tags, timestamps, confidence, 3D error, cut outcome and correction status. Clicking a log row in the mockup flags or unflags it for review.
6. **Review the retraining-dataset view.** The **In set** column, coloured log rows and retraining summary show which illustrative samples are marked for retraining or associated with the retrained season. Off-season retraining is a proposed future workflow, not an implemented training pipeline.

## Current implementation status

| Feature | Laptop mockup status |
|---|---|
| Dashboard, candidate overlays, map and harvest log | Implemented with illustrative data |
| Freehand cut-point correction and pending-correction state | Interactive in the browser |
| Submit correction | Updates the mockup interface only |
| Harvest-log row flagging | Interactive in the browser |
| Direct one-click numbered-candidate selection | Proposed; not wired in the current HTML |
| Confidence-gated hold, timeout and skip behaviour | Displayed as a concept; not enforced |
| Persistent event or retraining-dataset storage | Not implemented |
| Stem detection, depth estimation and cut-point scoring | Not implemented in this repository |
| Model training or redeployment | Not implemented |
| Robot motion, safety control and ROS communication | Requires a separately implemented and validated robot stack |

## Run locally

### Requirements

- Python 3
- A modern web browser
- Internet access for the Leaflet and roslib.js CDN assets

No Python packages, Node.js installation or build step are required.

### Start the dashboard

From the repository root, run:

```bash
python3 -m http.server 8080
```

Then open:

```text
http://localhost:8080
```

Keep the terminal running while using the dashboard. Press `Ctrl+C` to stop the local server.

### Try the mockup

1. Select **Correct cut point**.
2. Click a location in the simulated camera frame.
3. Select **Submit correction** and observe the pending state and session counter.
4. Click any harvest-log row to flag or unflag it.

Robot-control buttons are not a substitute for a validated robot safety system. Without a connected robot backend, they must not be interpreted as evidence of robot operation.

## Screenshots

### Teaching panel

![Teaching panel showing the suggested candidate, correction controls, confidence gate and retraining summary](docs/screenshots/teaching-panel.png)

### Harvest log and retraining-dataset indicators

![Harvest log showing position tags, confidence, cut outcomes, corrections and retraining-set membership](docs/screenshots/harvest-log.png)

## Project structure

```text
GrapeBot-Harvest-Control/
├── index.html                         # Dashboard HTML, CSS and JavaScript
├── field.jpg                          # Original simulated camera-frame artwork
├── README.md
└── docs/
    ├── GrapeBot_Operator_Manual.docx  # Concept operator manual
    └── screenshots/
        ├── teaching-panel.png
        └── harvest-log.png
```

## Robot integration boundary

The HTML contains roslib.js topic bindings inherited from the IMP-AgriBot dashboard. Those bindings do not provide a robot stack, inference pipeline, persistent logging or safety supervisor. A real integration would require separately implemented ROS 2 nodes, message validation, connection-state handling, authenticated access where appropriate, persistent storage, and independently tested emergency-stop and fail-safe behaviour.

The operator manual describes the broader proposed operating concept. Where the manual describes robot-connected behaviour, treat it as a design target rather than current laptop functionality.

## Safety and research use

This repository is for interface demonstration and human–robot interaction design only. Do not connect it to physical machinery without a dedicated safety review, validated emergency-stop hardware, risk assessment and controlled testing.
