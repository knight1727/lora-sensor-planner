# LoRa sensor planner

Finds good places for the gateways of a large sensor network.

![Tool](report/figures/tool.png)

## Features

- Places gateways and sets the data rate of each sensor
- Simulates every message, including collisions
- Predicts battery life

## Results

| Gateways, 300 sensors on 25 km × 25 km | Planned | Random |
|---|---|---|
| 1 | 70% | 45% |
| 3 | 96% | 80% |
| 5 | 99% | 91% |

Method and limits: [report](report/report.pdf).

## Run it

Needs Node.js 22 or newer. There are no packages to install.

```
npm start              # http://127.0.0.1:4410
npm test
npm run experiments
```

The table shows received messages. Signals were modeled, and hills are not on the map.

Developed with AI assistance (Claude).
