# GSIH 2026: Quantitative Finance Solutions

Solutions to three quantitative finance problems, covering rates derivatives, ETF modelling and hedging, and portfolio construction. Each project is a single Python script with a detailed write-up.

| Project | Problem | Core methods |
|---|---|---|
| [Bermudan Swaption Pricing](bermudan-swaption-pricing/) | Price a Bermudan payer swaption from a zero curve and a normal-vol surface, with bucketed vega and delta | Hull-White one-factor model, Jamshidian decomposition, least-squares calibration, trinomial tree |
| [ETF Proxy Models](etf-proxy-models/) | Replicate ETF NAVs, estimate their rates and credit risk, and build a hedge basket from proxy instruments | Ridge regression with validated penalty, minimum-variance hedges scored on effectiveness less cost |
| [Regime Navigator](regime-navigator/) | Allocate across an asset universe through changing market regimes, under position, sector and exposure limits | Macro stress index, multi-factor alpha, Ledoit-Wolf covariance, closed-form mean-variance optimisation |

## Structure

```
.
├── README.md
├── bermudan-swaption-pricing/
│   ├── README.md                 # Derivations and code walkthrough
│   └── Bermudan_Swaption_Pricing.py
├── etf-proxy-models/
│   ├── README.md                 # Mathematical walkthrough
│   ├── CODE_FLOW.md              # Execution flow, function by function
│   └── ETF_Proxy_Models_NAV_Risk_and_Hedging.py
└── regime-navigator/
    ├── README.md                 # Strategy and code walkthrough
    └── Regime_Navigator_Adaptive_Portfolio_Construction.py
```

## Setup

Requires Python 3.

```bash
pip install numpy scipy pandas scikit-learn
```

## Running

Each script reads its input from stdin and prints its result to stdout. **Input data is not included in this repository**, so the input filenames below are placeholders for your own files.

### Bermudan Swaption Pricing

```bash
cd bermudan-swaption-pricing
python3 Bermudan_Swaption_Pricing.py < input.json
```

Example input:

```json
{
  "zero_curve": [
    {"maturity": 1, "rate": 0.040},
    {"maturity": 2, "rate": 0.041},
    {"maturity": 3, "rate": 0.042},
    {"maturity": 5, "rate": 0.043}
  ],
  "swaption_vols": [
    {"expiry": 1, "tenor": 4, "vol_bps": 85},
    {"expiry": 2, "tenor": 3, "vol_bps": 88},
    {"expiry": 3, "tenor": 2, "vol_bps": 90},
    {"expiry": 4, "tenor": 1, "vol_bps": 92}
  ],
  "bermudan_spec": {
    "strike": 0.045,
    "notional": 1000000,
    "swap_end": 5,
    "exercise_dates": [1, 2, 3, 4]
  }
}
```

Output: JSON with `curve`, `calibration`, `price_dollars`, `vega` and `delta`.

### ETF Proxy Models

Place `eod_prices.csv` in `etf-proxy-models/` and run from that folder, because the script loads it from the current directory. The first column holds dates; the others hold prices for the instruments named at the top of the script.

```bash
cd etf-proxy-models
echo '{"portfolio": {"Target_ETF_1": 100, "Target_ETF_2": -50}}' | python3 ETF_Proxy_Models_NAV_Risk_and_Hedging.py
```

Portfolio values are signed notionals in millions of USD. If no portfolio is given, a built-in default is used.

Output: JSON with `nav`, `risk` and `hedge`, each a CSV string.

### Regime Navigator

```bash
cd regime-navigator
python3 Regime_Navigator_Adaptive_Portfolio_Construction.py < input.txt
```

The input is one text file with four sections:

```
===CONFIG===
{"rebalance_dates": ["2025-06-17"], "asset_columns": ["A000", "A001"]}
===PRICES===
date,asset_id,close
===FUND===
asset_id,report_date,sector,market_cap_class,pe_ratio,pb_ratio,roe,debt_equity,free_cash_flow_yield,earnings_surprise,revenue_growth,dividend_yield
===IND===
date,impl_vol_index,credit_spread_hy,funding_stress,term_spread,realized_vol_20d,sentiment_score
```

`PRICES`, `FUND` and `IND` are CSV; only their header rows are shown here.

Output: CSV with one row of portfolio weights per rebalance date.
