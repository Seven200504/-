# Exchange Rates — ECO2021 Final Exam Notes
**Lectures: Mar 26 & 31 | Reference: Blanchard Macroeconomics Ch. 18**

---

## 0. Big Picture: Open Economy GDP

$$Y = C + I + G + NX$$

| Component | US (2021) | China (2021) |
|-----------|-----------|--------------|
| C (Consumption) | 68.2% | 38.5% |
| I (Investment) | 18.5% | 43.0% |
| G (Government) | 17.0% | 16.0% |
| NX (Net Exports) | **−3.7%** | **+2.6%** |

- US runs a **trade deficit** (imports > exports); China runs a **trade surplus**
- NX = Exports − Imports; NX < 0 means the country is a net importer

---

## 1. Nominal Exchange Rate

### Definition
$$E = \text{units of foreign currency per 1 unit of domestic currency}$$

- **E ↑** → domestic currency buys more foreign currency → **appreciation**
- **E ↓** → domestic currency buys less foreign currency → **depreciation**

> ⚠️ Key trap: always check *which currency is "domestic"* in a given example.

### Reading Examples

| Pair | Change | Interpretation |
|------|--------|----------------|
| CNY/HKD: 1 CNY = 1.07 → 1.13 HKD | E ↑ | CNY **appreciated** (buys more HKD) |
| USD/CNY: 1 USD = 7.3 → 6.9 CNY | E ↓ | USD **depreciated** (buys fewer CNY) |

### Reciprocal Quotations
If 1 USD = 7.258 CNY, then 1 CNY = 1/7.258 = **0.138 USD**
$$E_{CNY} = \frac{1}{E_{USD}}$$

### Currency Terminology
- **RMB** = Renminbi = "people's currency" (official name)
- **Yuan** = basic unit of RMB (like "dollar" for USD)
- **CNY** = ISO 4217 international currency code

---

## 2. Foreign Exchange Market

### Supply and Demand for USD
- **Demand for USD**: foreigners wanting to buy US goods/assets → downward sloping (lower E = cheaper USD = more demand)
- **Supply of USD**: Americans wanting to buy foreign goods/assets → upward sloping (higher E = more profitable to sell USD)
- **Equilibrium E**: where supply meets demand

### Shifts in Demand / Supply
Three factors shift the demand for a currency (non-E factors):
1. Changes in **demand for domestically-produced goods/services** relative to foreign goods
2. Changes in **desire to invest** in domestic vs. foreign assets
3. Changes in **currency trader expectations** about future exchange rate value

> Note: Supply of USD for yen = demand for yen with USD → same factors shift both curves simultaneously.

### Scale of the Forex Market (2022)
- Daily forex transactions: **$7.5 trillion/day**
- Annual global trade: **$32 trillion/year**
- Trade accounts for only **1%–5%** of daily forex volume
- The other 95–99%: **worldwide asset trading** + **speculation**

---

## 3. Interest Rates and Exchange Rates

### The Investment Choice
A US investor can invest $1 in:
- **US bonds** (domestic, rate *i*): earns $(1 + i_t) next year
- **UK bonds** (foreign, rate *i*\*): converts $1 → £E_t → earns £E_t(1+i\*_t) → converts back at expected future rate E^e_{t+1} → earns $E_t(1+i\*_t)(1/E^e_{t+1})

### Interest Parity Condition (IPC)
In equilibrium, arbitrage forces both returns to be equal:

$$(1 + i_t) = (1 + i_t^*)\left(\frac{E_t}{E_{t+1}^e}\right)$$

Taking log approximation:

$$\boxed{i_t \approx i_t^* - \frac{E_{t+1}^e - E_t}{E_t}}$$

**Interpretation**: Domestic interest rate = Foreign interest rate − Expected appreciation of domestic currency

If the market expects the dollar to appreciate (E^e rises), the US can offer a *lower* rate and still attract investors.

### Effect of Interest Rate on E
$$i \uparrow \text{ (relative to } i^*) \Rightarrow \text{demand for \$-denominated assets} \uparrow \Rightarrow \text{demand for \$} \uparrow \Rightarrow E \uparrow \text{ (appreciation)}$$

---

## 4. Exchange Rate Regimes

### Floating Exchange Rate System
- Currency value entirely determined by the forex market
- E freely moves up (appreciation) or down (depreciation)
- US dollar, Euro, Japanese yen are floating currencies

### Fixed / Linked Exchange Rate System
- **Monetary authority** (central bank) buys and sells foreign reserves to maintain E at a target level
- Currency does **not** appreciate or depreciate under this regime
- When monetary authority raises target E: currency is **revalued**
- When monetary authority lowers target E: currency is **devalued**

**Hong Kong Example:**
- HKMA targets HK$7.75–7.85 per 1 USD
- HKD is said to be **pegged** to USD
- Chart shows HKD/USD remarkably stable within band since 1999

**China Example:**
- RMB was linked to USD until ~2005; gradual appreciation since then
- USD/CNY went from ~8.7 (1994) → ~6.1 (2015)
- China also employs **capital controls** (limits on cross-border capital flows)

### Fixed Rate and Monetary Policy Constraint
From the Interest Parity Condition, if E^e = E (no expected change), then:
$$i = i^*$$

**An economy with a fixed exchange rate cannot conduct independent monetary policy without capital controls** (the "impossible trinity").

**Example — Fed Rate Hike Effect on HKD:**
1. Fed raises US interest rates (i\* ↑)
2. Demand for HKD assets weakens → demand for HKD ↓
3. HKD under downward depreciation pressure
4. HKMA must **buy HKD back** using USD reserves to reduce HKD supply
5. HKD exchange rate stabilized within pegged range
6. Result: Hong Kong interest rates also rise (forced to match US rates)

### Common Currency Areas (Robert Mundell)
Mundell ("father of the euro") identified conditions where separate exchange rates are unnecessary:
- Countries experience **similar economic shocks** → can adopt similar monetary policy → no conflict between exchange rate and interest rate goals
- **Free labor mobility** → workers migrate to areas with higher employment → regions act like provinces of a larger country

**Eurozone:**
- 20 EU member states using the euro
- **ECB** (European Central Bank) established 1999 in Frankfurt, Germany
- Euro introduced 1999 as unit of account; physical coins/notes circulated from January 2002

---

## 5. Real Exchange Rate

### Nominal vs. Real
| | Nominal Exchange Rate (E) | Real Exchange Rate (e) |
|--|--|--|
| Definition | # foreign currency per domestic currency | # foreign goods per domestic good |
| Measures | Currency price | Goods price competitiveness |

### Real Exchange Rate Formula
$$\boxed{e = \frac{P^{Dom} \times E}{P^{For}} \equiv \frac{P}{P^*} \cdot E}$$

Where:
- P = domestic price level
- P\* = foreign price level
- E = nominal exchange rate

### Worked Example: Rolex Submariner

| Variable | Value |
|----------|-------|
| US price (P) | $10,000 |
| Switzerland price (P\*) | ₣24,000 |
| Nominal rate E (Scenario 1) | ₣1.2 per $1 |
| US price in francs | $10,000 × 1.2 = **₣12,000** |
| Real exchange rate (e) | 12,000/24,000 = **0.5** |

Scenario 2: Dollar appreciates to E = ₣2.4 per $1:
- US price in francs = $10,000 × 2.4 = **₣24,000**
- Real exchange rate (e) = 24,000/24,000 = **1.0** (purchasing power parity!)

---

## 6. Purchasing Power Parity (PPP)

### Theory
PPP states that in equilibrium, the exchange rate E should be such that **e = 1** (identical goods cost the same in both countries):

$$e = 1 \Rightarrow \frac{P}{P^*} E = 1 \Rightarrow \boxed{E_{PPP} = \frac{P^*}{P}}$$

### PPP Interpretation of e
| Real Rate | Meaning | Implication |
|-----------|---------|-------------|
| e > 1 | Domestic goods relatively expensive | E is too high; foreign currency **undervalued** |
| e < 1 | Domestic goods relatively cheap | E is too low; foreign currency **overvalued** |
| e = 1 | Perfect parity | PPP holds |

### Big Mac Index (The Economist, 1986)
Applies PPP using a McDonald's Big Mac as the benchmark "identical good":

| Country | Big Mac Price | US Price | Implied E (PPP) | Actual E | Verdict (Jan 2023) |
|---------|--------------|----------|-----------------|----------|---------------------|
| UK (GBP) | £3.79 | $5.36 | 0.71 $/£ | 0.81 $/£ | GBP **12.9% undervalued** |
| China (CNY) | ¥24.00 | $5.36 | 4.48 ¥/$ | 6.78 ¥/$ | CNY **34% undervalued** |
| Switzerland (SFr) | SFr6.70 | $5.36 | 1.25 SFr/$ | 0.92 SFr/$ | SFr **35.4% overvalued** |

### Limitations of PPP
1. **Non-tradeable goods**: haircuts, theme park tickets — price differences cannot be arbitraged away
2. **Tariffs**: create wedges in prices that persist despite arbitrage opportunities
3. **Imperfect substitutes**: domestic ≠ foreign goods in consumers' eyes (e.g., some prefer imported BMW over domestic equivalent)

### Long-Run PPP Prediction
Even if PPP doesn't hold perfectly short-run, it works well long-run:

$$E = \frac{P^*}{P} \Rightarrow \Delta E\% = \Delta P^*\% - \Delta P\% = \pi^* - \pi$$

$$\boxed{\Delta E\% \approx \pi^* - \pi}$$

**A country with higher inflation than its trading partners will see its currency depreciate.**

Empirical evidence (1993–2003 cross-country data) strongly supports this: countries like Ukraine, Brazil, Romania (high inflation) had large depreciations; Japan, Canada (low inflation) had minimal depreciation.

---

## 7. Key Causal Chains Summary

### Domestic Interest Rate Rise → E Appreciation
$$i \uparrow \rightarrow \text{demand for \$-assets} \uparrow \rightarrow \text{demand for \$} \uparrow \rightarrow E \uparrow$$

### Domestic Inflation Rise → E Depreciation
$$\pi \uparrow \rightarrow P \uparrow \rightarrow e \uparrow \text{ (domestic goods expensive)} \rightarrow E \text{ must fall to restore PPP} \rightarrow \Delta E\% < 0$$

### Dollar Appreciation → E ↑ Effects
- US exports become more expensive for foreigners → exports ↓
- Foreign goods become cheaper for Americans → imports ↑
- Therefore E ↑ (appreciation) → **NX ↓** (trade deficit worsens)

---

## 8. Cross-Chapter Linkage Table

| This Chapter Connects To | How |
|--------------------------|-----|
| **Net Exports (Ch. next)** | Real exchange rate e determines price competitiveness; e↑ → NX↓ |
| **AD-AS Model** | NX is a component of Y; E affects aggregate demand through NX |
| **Phillips Curve** | Exchange rate pass-through to domestic prices; imported inflation |
| **Monetary Policy** | Interest rate changes → E changes (IPC); fixed rate = no independent MP |
| **Money & Banking** | i is the monetary policy tool; i affects E via interest parity |
| **Business Cycles** | Exchange rate fluctuations can be procyclical or countercyclical |

---

## 9. Simulated Exam Questions

### Multiple Choice

**Q1.** If 1 USD currently buys 7.0 CNY and later buys 6.5 CNY, what has happened?
(A) USD appreciated (B) USD depreciated (C) CNY depreciated (D) Nothing changed
**→ Answer: (B)** — E for USD fell (buys fewer CNY), so USD depreciated.

**Q2.** The Interest Parity Condition implies that under a fixed exchange rate system:
(A) A country can freely set its interest rates
(B) A country must match foreign interest rates (absent capital controls)
(C) Inflation rates must be equal
(D) The real exchange rate equals 1
**→ Answer: (B)** — If E^e = E (fixed), then i = i\*.

**Q3.** According to PPP, if domestic inflation is 10% and foreign inflation is 3%, the domestic currency should:
(A) Appreciate by 7% (B) Depreciate by 7% (C) Appreciate by 13% (D) Remain unchanged
**→ Answer: (B)** — ΔE% = π\* − π = 3% − 10% = −7% (depreciation).

**Q4.** The Big Mac costs $5 in the US and ¥500 in Japan. If the actual exchange rate is 130¥/$, the yen is:
(A) Fairly valued (B) Overvalued (C) Undervalued (D) Cannot determine
**→ Answer: (B)** — PPP implies E = 500/5 = 100¥/$. Actual E = 130¥/$ > 100, meaning dollar buys more yen than PPP suggests → yen is overvalued (or dollar is undervalued against yen? Wait — let me re-check).

*Re-check*: E = foreign/domestic = ¥/$. PPP E = P\*/P = ¥500/$5 = 100¥/$. Actual E = 130¥/$. Since actual E (130) > PPP E (100), the dollar is too strong relative to PPP → **yen is undervalued** (each yen buys less than PPP predicts). **→ Answer: (C)** ✓

**Q5.** Which factor would shift the demand for dollars to the RIGHT in the forex market?
(A) US interest rates fall relative to foreign rates
(B) US inflation rises above foreign inflation
(C) Foreign investors expect the dollar to appreciate
(D) US recession reduces investment opportunities
**→ Answer: (C)** — Expectation of dollar appreciation → more demand for dollars now.

---

### Calculation Questions

**Q6. Exchange Rate Arithmetic**
The nominal rate is ¥1.2 per Swiss franc (i.e., 1 CHF = 1.2 JPY — note: this is the "E" for CHF).
A camera costs ¥120,000 in Japan and SFr80,000 in Switzerland.
(a) Calculate the real exchange rate (e).
(b) Is the Japanese yen overvalued or undervalued relative to PPP?
(c) What should the nominal exchange rate be under PPP?

**Solution:**
(a) e = (P × E) / P\* = (120,000 × 1.2) / 80,000 = 144,000 / 80,000 = **1.8**

(b) e = 1.8 > 1 → domestic goods (Japanese camera) are more expensive than foreign goods → E is too high → foreign currency (CHF) is **undervalued** relative to domestic (JPY). Equivalently, JPY is **overvalued**.

(c) PPP: E_PPP = P\* / P = 80,000 / 120,000 = **0.667 JPY/CHF** (currently 1.2, so JPY needs to depreciate significantly)

**Q7. Interest Parity**
US interest rate i = 3%. UK interest rate i\* = 5%. Current E (£ per $) = 0.80.
Using the Interest Parity Condition, what is the expected future exchange rate E^e?

**Solution:**
IPC: i ≈ i\* − (E^e − E)/E
3% ≈ 5% − (E^e − 0.80)/0.80
(E^e − 0.80)/0.80 ≈ 5% − 3% = 2%
E^e − 0.80 ≈ 0.016
**E^e ≈ 0.816**

Market expects the dollar to depreciate (fewer pounds per dollar in the future), which compensates for the lower US rate.

**Q8. PPP and Inflation**
Country A has inflation of 8% per year; Country B (its main trading partner) has 2%. Current E = 5 (currency B per unit of currency A).
What would we expect E to be in 5 years according to PPP?

**Solution:**
ΔE% per year = π\* − π = 2% − 8% = −6% → currency A depreciates 6% per year
After 5 years: E_5 = 5 × (1 − 0.06)^5 = 5 × (0.94)^5 = 5 × 0.734 = **3.67**

Currency A depreciates from 5 to 3.67 (foreigners get fewer units of B per unit of A — A is worth less).

---

### Concept Analysis Questions

**Q9.** "Since China's yuan is 34% undervalued according to the Big Mac Index, China should allow its currency to appreciate to reduce its trade surplus." Evaluate this argument using economic reasoning.

**Model Answer:** The argument is partially sound but oversimplified. An undervalued yuan makes Chinese exports cheaper and imports into China more expensive for Chinese consumers, contributing to China's trade surplus (NX > 0). PPP suggests the yuan should be significantly higher. However, there are important caveats: (1) The Big Mac Index uses a single non-tradeable-ish good, ignoring the limitations of PPP; (2) China's trade surplus also reflects structural factors — high savings rates, manufacturing competitiveness, and industrial policy — not just exchange rates; (3) China maintains capital controls, which means the interest parity condition doesn't fully apply, giving it more freedom to maintain an undervalued rate without unlimited capital outflows; (4) A sharp appreciation could harm China's export sector and cause unemployment. The relationship between E and NX works through the real exchange rate (e), and appreciation would raise e, making exports more expensive, likely reducing the surplus — but the magnitude and speed depend on price elasticities of trade.

**Q10.** Explain why a country with a fixed exchange rate regime like Hong Kong effectively cannot set its own interest rates independently. What are the consequences when the US Federal Reserve raises interest rates?

**Model Answer:** The Interest Parity Condition requires that in equilibrium: i ≈ i\* − (E^e − E)/E. Under a fixed exchange rate, E^e = E (no expected change), so i must equal i\*. If Hong Kong tried to set i < i\* (e.g., keep rates low during a US rate hike), capital would flow out of HKD into USD assets offering higher returns. This increases demand for USD and decreases demand for HKD, pushing HKD/USD below the 7.75 floor. To defend the peg, HKMA must buy HKD back with its USD reserves — this reduces HKD supply, raising HK interest rates back toward i\*. The process is automatic: HKMA loses foreign reserves until HK interest rates have risen to match US rates. This is the "impossible trinity" — a country cannot simultaneously have: (1) a fixed exchange rate, (2) free capital flows, and (3) independent monetary policy. Hong Kong sacrifices (3). China sacrifices (2) via capital controls, which is why China retains some monetary independence despite having a managed exchange rate.

---

## 10. Formula Card

| Formula | What It Means |
|---------|---------------|
| E = foreign currency / domestic currency | Nominal exchange rate definition |
| E ↑ = appreciation, E ↓ = depreciation | Direction convention |
| e = (P/P\*) × E | Real exchange rate |
| e = 1 → E_PPP = P\*/P | Purchasing Power Parity |
| i ≈ i\* − (E^e − E)/E | Interest Parity Condition |
| ΔE% = π\* − π | PPP long-run inflation-depreciation link |
| NX affected by e: e ↑ → exports ↓, imports ↑ → NX ↓ | Real rate → trade balance |

---

## 11. Common Mistakes to Avoid

1. **Confusing E ↑ with depreciation**: E = foreign per domestic; E ↑ means domestic is *stronger* (appreciation).
2. **Mixing up which currency is "domestic"**: Always identify domestic first, then E = foreign/domestic.
3. **PPP e > 1 confusion**: e > 1 means domestic goods are expensive → your currency is *overvalued* (should depreciate).
4. **Interest parity direction**: Higher domestic i → more demand for domestic assets → E ↑ (appreciation), not depreciation.
5. **Fixed rate ≠ no monetary policy ever**: Fixed rate means i must track i\*; it doesn't mean no tools exist — just no independence.
6. **Big Mac undervalued/overvalued**: If implied PPP rate < actual rate (for units of foreign per domestic), domestic is overvalued; if implied > actual, undervalued.
