# LatencyAlpha

> Alpha discovery from venue latency and execution quality

![Alpha](https://img.shields.io/badge/Alpha-blue?style=flat-square) ![Execution Quality](https://img.shields.io/badge/Execution%20Quality-blue?style=flat-square) ![Trading](https://img.shields.io/badge/Trading-blue?style=flat-square) ![AI Agents](https://img.shields.io/badge/AI%20Agents-blue?style=flat-square)

## Overview

LatencyAlpha discovers alpha from execution quality, venue latency, and slippage analysis. Seven agents continuously monitor fills, rank venues, detect inefficiencies, and recommend routing changes.

Built for the [MiMo 100T Token Grant](https://100t.xiaomimimo.com/) — a multi-agent AI/Web3 project demonstrating autonomous agent coordination, on-chain operations, and real-world utility.

## Demo

https://github.com/awee12333/latencyalpha-ai/releases/download/v1.0.0/latencyalpha_demo.mp4

> Download and play the demo video above, or watch the screen recording of the live dashboard.

## Features

- Multi-agent architecture with specialized roles
- Real-time dashboard with live data simulation
- On-chain integration and wallet management
- Audit trails and compliance reporting
- Single-file deployment (no build step required)

## Tech Stack

- **Frontend**: Vanilla HTML/CSS/JS (single file, zero dependencies)
- **AI Agents**: Multi-agent coordination layer
- **Blockchain**: EVM-compatible, Solana support
- **Payments**: x402 protocol, stablecoin rails
- **Infrastructure**: Autonomous execution engine

## Quick Start

```bash
# Clone the repo
git clone https://github.com/awee12333/latencyalpha-ai.git
cd latencyalpha-ai

# Open in browser
open index.html
# or
python3 -m http.server 8080
```

## Architecture

```
User / Operator
      │
      ▼
  Dashboard (index.html)
      │
      ▼
  Agent Orchestrator
  ┌───┴────────────────────┐
  │   Agent 1  Agent 2     │
  │   Agent 3  Agent 4     │
  │   Agent 5  Agent 6     │
  └───┬────────────────────┘
      │
      ▼
  On-chain / Off-chain Services
```

## Grant Submission

This project is submitted to the [Xiaomi MiMo 100T Token Grant](https://100t.xiaomimimo.com/).

- Model used: **MiMo-v2.5**
- Category: AI Agent Infrastructure / Web3
- Status: Live demo available

## License

MIT
