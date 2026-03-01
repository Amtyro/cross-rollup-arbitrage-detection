# Practical Detection and Evaluation of Cross-Rollup Arbitrage Opportunities on Ethereum Layer-2 Networks

Jiayi Zhang · Yuqian Zhou · Tianfang Shen  
February 2026  

---

## 1. Project Overview

As decentralized trading activity increasingly fragments across Ethereum Layer-2 (L2) rollups, temporary price discrepancies emerge across venues, liquidity pools, and token pairs.

While these discrepancies theoretically create arbitrage opportunities, many of them disappear once realistic execution frictions are considered.

This project aims to:

- Detect cross-rollup arbitrage opportunities
- Evaluate whether they remain economically meaningful
- Build a practical arbitrage evaluation framework under realistic constraints

This project moves beyond nominal price differences and focuses on implementable profitability.

---

## 2. Core Motivation

Liquidity fragmentation across L2 ecosystems (e.g., Arbitrum, Optimism, Base, zkSync) creates:

- Temporary mispricing across venues
- Path-dependent pricing discrepancies
- Execution timing mismatches

However, profitability depends on:

- Transaction fees
- Slippage
- Liquidity depth
- Latency
- Opportunity persistence

We therefore distinguish between:

- Nominal arbitrage (raw price discrepancy)
- Practical arbitrage (survives real-world frictions)

---

## 3. System Architecture

The project is structured into two main components:

### 3.1 Opportunity Detection

We:

1. Collect on-chain price and liquidity data
2. Construct cross-rollup trading graphs
3. Compute path-implied returns
4. Detect candidate arbitrage cycles

Detection is performed using graph-based path search and AMM pricing models.

---

### 3.2 Practical Evaluation

Each candidate opportunity is passed through a sequence of realistic filters:

- Transaction cost modeling
- Slippage sensitivity analysis
- Liquidity depth constraint
- Latency adjustment
- Persistence threshold requirement

Only opportunities surviving all filters are classified as practical arbitrage.

---

## 4. Methodological Framework

### 4.1 Price Modeling

For AMM pools, we use constant-product pricing:

x * y = k

Marginal price is derived from reserve ratios.

Path returns are computed via simulated trade execution across multiple pools.

---

### 4.2 Graph-Based Arbitrage Detection

We represent tokens and pools as a directed weighted graph:

- Nodes → tokens on specific rollups
- Edges → swap routes
- Edge weight → log-transformed effective price

Arbitrage detection reduces to:

Negative cycle detection in weighted graphs.

---

### 4.3 Cost Model

We incorporate:

- Gas costs (per rollup)
- Bridge costs (if cross-rollup)
- LP trading fees
- Expected slippage

Effective return:

Net Return = Gross Return - Total Frictions

---

### 4.4 Practical Filters

We define an opportunity as practical if:

1. Net return > threshold
2. Liquidity depth sufficient
3. Opportunity persists beyond latency window
4. Slippage-adjusted return remains positive

---

## 5. Expected Contributions

This project provides:

- A reproducible cross-rollup arbitrage detection engine
- A realistic profitability evaluation framework
- Empirical quantification of nominal vs practical arbitrage
- Infrastructure applicable to real trading systems

---

## 6. Future Extensions

- Cross-domain MEV modeling
- CEX-DEX cross-venue arbitrage
- Execution simulator with latency modeling
- Reinforcement learning-based execution optimization
- Real-time monitoring dashboard

---

## 7. Technologies

- Python
- Web3 / RPC
- Graph algorithms
- AMM pricing models
- Data replay engine

---

## 8. Research Questions

- How persistent are cross-rollup price discrepancies?
- What percentage of nominal opportunities survive execution constraints?
- Which rollups exhibit higher arbitrage inefficiency?
- How does liquidity fragmentation affect market efficiency?

---

## 9. Disclaimer

This project is for research and educational purposes only.
It does not constitute financial advice.
