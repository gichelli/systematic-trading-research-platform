# Systematic Trading Research Platform - AI-Assisted Quantitative & Power Market System

> **Architecture Showcase:** This repository documents the system architecture, data engineering pipelines, backtesting framework, and AI-assisted research workflows behind my private repositories (`Systematic_Trading_Platform`, `trading_agent`, and `systematic_power_trading`). Proprietary alpha signals, strategy parameters, and execution code remain private and are available for live walkthroughs during technical interviews.

---

## System Architecture

```mermaid
flowchart TD
    subgraph Data["1. Market and Power Data Ingestion"]
        Market["Equities and Macro Market Feeds"] --> ETL["Data Ingestion and Normalization"]
        Power["Power Grid and Energy Market Data"] --> ETL
        ETL --> Features["Feature Store and Time-Series Dataset"]
    end

    subgraph Research["2. AI-Assisted Strategy Research (trading_agent)"]
        Features --> Agent["Autonomous Research Agent (Qwen / Ollama)"]
        Agent --> Hypothesis["Hypothesis and Signal Candidate Generation"]
        Hypothesis --> Backtest["Walk-Forward Backtesting and Evaluation Engine"]
    end

    subgraph Governance["3. Risk Guardrails and Human Oversight"]
        Backtest --> Metrics["Sharpe, Drawdown and Regime Stress Metrics"]
        Metrics --> RiskGate{"Passes Risk Thresholds?"}
        RiskGate -->|No| Reject["Log Failure and Iterate"]
        RiskGate -->|Yes| HumanGate["Human-in-the-Loop Review and Approval"]
        HumanGate -->|Approved| Registry["Versioned Strategy Registry"]
    end
```

---

## Key Architectural Highlights

* **Multi-Domain Market Coverage:** Supports both financial time-series research (`Systematic_Trading_Platform`) and energy/power market modeling (`systematic_power_trading`) through a unified feature engineering pipeline.
* **Agent-Driven Hypothesis Loop (`trading_agent`):** Integrates directly with my local LLM agent runtime (Qwen and Ollama) to propose candidate features, configure experiments, and summarize backtest diagnostics without exposing market data to external APIs.
* **Leakage-Free Backtesting & Validation:** Enforces strict point-in-time data alignment, walk-forward validation splits, and transaction-cost modeling to prevent look-ahead bias and overfitting.
* **Risk-Bounded Promotion & Human Approval:** Automated risk gates filter out strategies exceeding drawdown or volatility thresholds before queuing validated candidates for human sign-off.

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Core Language & Data** | Python 3.11+, Pandas, NumPy, PySpark, SQL, Time-Series Storage |
| **ML & Quantitative Modeling** | PyTorch, Scikit-learn, XGBoost, CatBoost, Bayesian Optimization |
| **AI Research Agents** | Local Qwen & Ollama Models, Governed Agent Runtime |
| **Experiment & Model Tracking** | MLflow (Run Tracking, Artifact Logging, Strategy Versioning) |

---

## Security & IP Protection

All proprietary strategy logic, alpha formulations, broker/exchange connectors, and historical datasets are isolated in private repositories with strict access controls.
