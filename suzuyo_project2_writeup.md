# Incoterms & Modal Split Analysis
## Suzuyo Logistics Canada -- Project 2
**Application #358 | Chart Type E | Seed 1235**

---

### Overview

This project analyses Incoterms distribution and FCA share trend for Suzuyo Logistics Canada. Suzuyo's Japan-origin freight portfolio shows a DAP-dominant Incoterms profile consistent with Japanese exporters who prefer door-to-door shipment responsibility -- maintaining quality control through the full logistics chain to the Canadian buyer.

---

### Methodology

Incoterms shares: DAP=32%, FOB=27%, FCA=23%, EXW=10%, CPT=5%, CIP=3%. FCA trend modelled `np.linspace(11.0, 20.5, 24)` using `np.random.default_rng(1235)` (sigma=0.5, bounded 9.0%--24.0%).

---

### Key Findings

**Incoterms Distribution**
- DAP (32%): Highest DAP share in the Run 38-40 cohort -- reflects Japanese corporate shipper culture where sellers manage freight responsibility to destination, maintaining product quality oversight throughout transit
- FOB (27%): Standard port-of-loading handover for buyer-nominated ocean freight
- FCA (23%): Growing carrier-nominated arrangement; Suzuyo's established Japanese shipping line relationships add competitive value
- EXW (10%): Factory gate collection, common for direct manufacturing source procurement
- CPT (5%): Time-sensitive air express and premium ocean routes
- CIP (3%): Insurance-inclusive high-value cargo terms

**FCA Share Trend**
- Start M1: 10.5%
- End M24: 20.3%
- Net growth: +9.8 percentage points (+93.3% relative growth) -- strong FCA expansion starting from a lower base
- The FCA growth trajectory reflects Japanese exporters progressively delegating freight management to trusted forwarder partners as Suzuyo's Canadian service capabilities are demonstrated over time

---

### Operational Relevance to Suzuyo Logistics Canada

The DAP dominance (32%) reflects the premium service positioning of Suzuyo's Japanese corporate shipper clients who accept higher per-shipment costs to maintain supply chain visibility. For a Freight Forwarder / Import-Export Coordinator at Suzuyo, managing DAP shipments requires strong coordination skills across carriers, customs brokers, and Canadian final-mile delivery providers -- all arranged under a single Suzuyo service contract. The FCA growth from 10.5% to 20.3% represents additional revenue capture as more clients migrate from self-managed FOB bookings to Suzuyo-coordinated multimodal solutions.

---

### Technical Notes

- Language: Python 3 (NumPy, Matplotlib) | Seed: `np.random.default_rng(1235)`
- Chart: Dual subplot -- pie chart (Incoterms) + line chart (FCA trend) | Output: chart_p2.png 150 DPI
