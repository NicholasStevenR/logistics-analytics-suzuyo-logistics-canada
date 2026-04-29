# Freight Cost & Transit Time Monitoring
## Suzuyo Logistics Canada -- Project 1
**Application #358 | Chart Type B | Seed 1234**

---

### Overview

This project tracks freight cost variance and transit time performance for Suzuyo Logistics Canada across 24 months. Suzuyo & Co., Ltd. is a Shizuoka-headquartered Japanese logistics conglomerate with international freight forwarding operations spanning Asia-Pacific and North American corridors. Its higher contract baseline ($2,350) reflects longer-haul Japan-Canada routing with extended vessel transit compared to more direct Asian gateway connections.

---

### Methodology

Freight cost data: contract=2,350 CAD (sigma=185, sinusoidal amplitude=125, bounded $1,500--$3,300) using `np.random.default_rng(1234)`. Transit times: base=24.5 days (sigma=1.3, bounded 20.0--33.0), reflecting Suzuyo's longer Asia-Canada Pacific routing.

---

### Key Findings

**Freight Cost Variance**
- Contract baseline: $2,350 CAD/shipment
- Peak: M6 at $3,011 -- a $661 above-contract spike (+28.1%), consistent with early-summer capacity tightening as pre-holiday inventory builds accelerate
- Trough: M16 at $1,848 -- a $502 below-contract rate opportunity (-21.4%), identifying a late-season spot procurement window
- The $1,163 peak-to-trough spread is the largest in the Run 38-40 cohort, reflecting Suzuyo's exposure to higher freight market volatility on longer Pacific routing

**Transit Time Performance**
- Baseline: 24.5 days
- Peak: M22 at 26.6 days -- a 2.1-day exceedance in the late-year period, consistent with pre-Christmas vessel schedule congestion at Canadian gateway ports
- M22 transit time peak coincides with end-of-year volume surge, creating a compound risk window where both costs and lead times are elevated

---

### Operational Relevance to Suzuyo Logistics Canada

The M6 freight cost peak of $3,011 and the M22 transit time peak of 26.6 days define Suzuyo Logistics Canada's two highest-risk operational windows. For import clients requiring consistent landed cost budgeting, pre-positioning inventory before M6 -- taking advantage of the M16 spot rate trough -- can generate meaningful annual savings while avoiding the M22 lead time extension. A Freight Forwarder / Import-Export Coordinator at Suzuyo with seasonal procurement advisory skills directly supports client inventory planning decisions.

---

### Technical Notes

- Language: Python 3 (NumPy, Matplotlib) | Seed: `np.random.default_rng(1234)`
- Chart: Dual subplot -- line chart (freight cost) + bar chart (transit time) | Output: chart_p1.png 150 DPI
