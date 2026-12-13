# Prop Firm Drawdown & Evaluation Rules (`prop-firm-drawdown-rules-json`)

An open-source, machine-readable JSON dataset defining exact **Daily Loss Limits (DLL)**, **Max Overall Drawdowns (MDD)**, **Floating Equity Calculation Methods**, and **Profit Targets** for major proprietary trading firms.

> 🌐 **Interactive Visual Simulator:** Want to test your SMC or technical trading strategy against these exact rules with intra-candle wick accuracy and 500-run Monte Carlo stress testing?  
> **Launch the free browser simulator at [The5Pct.com](https://www.the5pct.com)**

---

## Why This Dataset Exists
Most retail backtesting engines fail to model how proprietary trading firms actually evaluate breaches—specifically:
1. **Intra-Candle Floating Equity:** Checking worst-case `High` / `Low` wicks against floating equity rather than closed trade balances.
2. **Divergent Daily Loss Formulas:** Modeling the difference between *Static Initial Balance* (FundedNext), *Higher of Opening Balance or Equity* (FundingPips), *Previous Day Closing Balance/Equity* (The5ers), and *Intraday Trailing Peak Equity* (FTMO).

This repository provides a standardized, open-source JSON schema maintained by **[The5Pct](https://www.the5pct.com)** for quantitative developers, risk engineers, and algorithmic traders.

---

## Included Prop Firm Schemas (`prop-firm-rules.json`)

| ID | Firm & Program | Phase 1 / 2 Target | Daily Loss Calculation Basis | Max Drawdown Type |
| :--- | :--- | :--- | :--- | :--- |
| `fundednext-stellar-2step` | FundedNext Stellar 2-Step | 8% / 5% | 5% of Initial Balance (Floating Equity) | 10% Static |
| `fundingpips-2step-standard` | FundingPips 2-Step Standard | 8% / 5% | 5% of Higher of Opening Balance or Equity | 10% Static |
| `fundingpips-2step-flex` | FundingPips 2-Step Flex | 10% / 6% | 4% of Higher of Opening Balance or Equity | 12% Static |
| `the5ers-high-stakes-2step` | The5ers High Stakes 2-Step | 8% / 5% | 5% of Previous Day Closing Balance/Equity | 10% Static |
| `ftmo-2step-standard` | FTMO 2-Step Standard | 10% / 5% | 5% Trailing Intraday Highest Equity | 10% Static |
| `futures-1step-eod-trailing` | Futures 1-Step Standard | 6% | 2% Daily Soft/Hard Stop | 3% EOD Trailing |

---

## Quick Usage (TypeScript / JavaScript)

```javascript
import rulesData from './prop-firm-rules.json';

const fundedNext = rulesData.firms.find(f => f.id === 'fundednext-stellar-2step');
console.log(fundedNext.daily_loss_limit);
```

Try the live visual backtester with **Fair Value Gaps (FVG)**, **Asian Session Liquidity Sweeps**, and **Monte Carlo Risk Analysis** at **[https://the5pct.com](https://www.the5pct.com)**.

---

## Contributing & Rule Updates
Prop firms periodically update evaluation parameters. Feel free to open a Pull Request or Issue if a rule changes, or test custom parameters directly inside the **[The5Pct Custom Prop Builder](https://www.the5pct.com)**.

## License & Disclaimer
Released under the **MIT License**. This dataset is provided strictly for educational and quantitative risk-modeling purposes. Always verify active rules directly with the respective proprietary trading firm before purchasing an evaluation.
