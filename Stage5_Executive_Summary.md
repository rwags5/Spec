# FX HEDGING STRATEGY: FINAL ANALYSIS & RECOMMENDATION

**To:** Chief Financial Officer  
**From:** Ryan Wagar, Treasury Analyst  
**Date:** December 5, 2025  
**Re:** EUR 12.5M Receivable Hedge Strategy Recommendation

---

## A. EXPOSURE SUMMARY

**Position:** The company has a **EUR 12,500,000 receivable** due in **360 days** (December 2026).

**FX Risk:** At the current spot rate of **1.1621 USD/EUR**, the unhedged exposure represents approximately **$14.5 million** in USD proceeds. However, EUR/USD volatility creates significant uncertainty:

- **Downside Risk (EUR depreciation):** A 5% EUR weakening to 1.1040 would reduce proceeds to **$13.8M** (–$726K loss)
- **Upside Potential (EUR appreciation):** A 5% EUR strengthening to 1.2202 would increase proceeds to **$15.3M** (+$726K gain)

**Business Impact:** This exposure directly affects cash flow forecasting, budget certainty, reported earnings volatility, and working capital management. Without hedging, we face **±$726,000 cash flow variance**.

---

## B. SUMMARY OF HEDGE OUTCOMES

Based on comprehensive analysis of four hedging strategies, here are the key findings:

### 1. Forward Hedge: $13,637,500 (Locked-in)
- **Certainty:** 100% – proceeds guaranteed regardless of future spot rate
- **Trade-off:** Locks in rate below current spot (1.091 vs 1.1621), forgoing $889K potential upside
- **Cost:** Implicit in forward points; no upfront premium

### 2. Money Market Hedge: $14,793,277 (Synthetic Certainty) ✅ **RECOMMENDED**
- **Mechanism:** Borrow EUR today, convert to USD, invest at USD rates
- **Result:** Highest guaranteed proceeds (+$1.16M vs forward hedge)
- **Advantage:** Captures interest rate differential (USD 3.875% vs EUR 2.00%)

### 3. Put Option (Downside Protection): Range $14.14M - $15.00M
- **Floor Protection:** Strike at 1.1518 limits downside to $14.14M
- **Upside Participation:** Full benefit if EUR strengthens
- **Cost:** $256,515 premium (future value)

### 4. Call Option (Enhanced Yield): Range $14.13M - $14.73M
- **Income:** $331,961 premium collected (future value)
- **Cap:** Upside limited to $14.73M (at 1.1518 strike)
- **Risk:** Unlimited downside exposure if EUR weakens significantly

### 5. Collar (Protected Range): $14,472,946
- **Structure:** Long put (1.1518) + Short call (1.1518)
- **Result:** Effective rate locked at strike, net premium = $75,446 income

---

## C. SENSITIVITY INTERPRETATION

### EUR Depreciation Scenario (Spot falls to 1.1040)

| Strategy | USD Proceeds | vs Unhedged | Protection Level |
|----------|--------------|-------------|------------------|
| Unhedged | $13.80M | Baseline | –$726K loss |
| Forward | $13.64M | –$163K | Better than spot |
| **Money Market** | **$14.79M** | **+$993K** | ✅ **Best protection** |
| Put Option | $14.14M | +$341K | Strong protection |
| Collar | $14.47M | +$673K | Excellent protection |

**Key Insight:** When EUR weakens, **Money Market and Collar provide superior downside protection**, significantly outperforming the unhedged position.

### EUR Appreciation Scenario (Spot rises to 1.2202)

| Strategy | USD Proceeds | vs Unhedged | Upside Capture |
|----------|--------------|-------------|----------------|
| Unhedged | $15.25M | Baseline | Full upside |
| Forward | $13.64M | –$1.62M | No participation |
| **Money Market** | **$14.79M** | **–$459K** | No participation |
| Put Option | $15.00M | –$257K | ✅ 97% upside capture |
| Collar | $14.47M | –$780K | No participation |

**Key Insight:** The **Put Option** is the only strategy offering meaningful upside participation while maintaining downside protection. All other hedges sacrifice gains from EUR appreciation.

### Strategy Characteristics Summary

| Strategy | Certainty | Flexibility | Cost | Complexity |
|----------|-----------|-------------|------|------------|
| Forward | ✅ High | ❌ None | Low | Low |
| **Money Market** | ✅ **High** | ❌ None | Medium | Medium |
| Put Option | ⚠️ Moderate | ✅ High | High | Medium |
| Call Option | ❌ Low | ⚠️ Moderate | Negative (income) | Medium |
| Collar | ✅ High | ❌ None | Very Low | High |

---

## D. STRATEGIC RECOMMENDATION

### **RECOMMENDED STRATEGY: Money Market Hedge**

**Rationale:**

1. **Highest Guaranteed Proceeds:** $14,793,277 – delivers $1.16M more than the forward hedge and $267K more than current spot conversion

2. **Superior Risk-Adjusted Returns:** 
   - Outperforms in downside scenarios (EUR depreciation)
   - Provides certainty for budgeting and cash flow planning
   - Eliminates all FX exposure volatility

3. **Exploits Market Inefficiency:** 
   - Forward rate (1.091) appears significantly undervalued vs interest rate parity (theoretical: 1.1835)
   - Money market hedge captures this interest rate differential advantage
   - USD rates (3.875%) meaningfully exceed EUR rates (2.00%)

4. **Operational Feasibility:**
   - Straightforward execution: EUR borrowing, FX conversion, USD investment
   - No ongoing monitoring or rebalancing required
   - Standard treasury operations with established counterparties

5. **Financial Impact:**
   - **vs Unhedged (at current spot):** +$267K guaranteed gain
   - **vs Forward Hedge:** +$1.156M additional proceeds
   - **vs Put Option (worst case):** +$652K higher floor

### Implementation Timeline

- **Immediate:** Secure EUR credit facility (12.26M EUR at 2.00%)
- **T+0:** Execute EUR borrowing and USD conversion at spot
- **T+0:** Place USD proceeds in 1-year treasury or money market fund (3.875%)
- **T+360:** Receive EUR 12.5M, repay EUR loan, realize USD investment proceeds

---

## E. EXECUTIVE JUSTIFICATION

### 1. Cash Flow Stability
The Money Market hedge **eliminates all FX uncertainty**, delivering a **guaranteed $14.79M** USD. This enables precise capital allocation decisions, confident dividend planning, debt covenant compliance assurance, and predictable working capital management.

### 2. Budget Certainty
With $14.79M locked in, finance can commit to USD-denominated investments with confidence, set realistic earnings guidance without FX variance, eliminate quarterly revaluation adjustments, and remove P&L volatility from currency swings.

### 3. Liquidity Management
The strategy creates **immediate USD liquidity** (vs waiting 360 days), allowing early deployment of cash for strategic initiatives, reduced reliance on short-term credit facilities, optimization of cash returns over the full year, and improved balance sheet efficiency.

### 4. Risk-Adjusted Value Creation
Compared to alternatives:
- **vs Forward:** Captures +$1.16M from interest rate arbitrage
- **vs Unhedged:** Removes $726K downside risk while securing +$267K gain
- **vs Put Option:** Saves $256K premium cost, gains +$652K certainty value

### 5. Premium Cost Advantage
Unlike options:
- **No upfront premium payment** ($256K saved vs put option)
- **No cash outflow** beyond standard borrowing/investing operations
- **Positive carry** from interest rate differential
- **Self-financing structure** using existing treasury relationships

### 6. Accounting Treatment
The Money Market hedge qualifies for **cash flow hedge accounting treatment** under ASC 815:
- **OCI Treatment:** Unrealized gains/losses bypass P&L, reducing earnings volatility
- **Documentation:** Straightforward hedge relationship (borrowing offsets receivable)
- **Effectiveness Testing:** High correlation between EUR loan and EUR receivable
- **Audit-Friendly:** Clear economic relationship, standard treasury practice

---

## CONCLUSION

The **Money Market hedge recommendation** ($14.79M guaranteed proceeds) represents the optimal balance of value creation, risk elimination, and operational feasibility. By exploiting the current interest rate differential and forward rate mispricing, we capture an additional **$1.16M** compared to standard forward hedging while providing complete budget certainty for the organization.

### Strategic Alignment
This recommendation aligns with corporate objectives:
- ✅ **Risk Mitigation:** Eliminates FX exposure completely
- ✅ **Value Maximization:** Highest guaranteed proceeds among certain outcomes
- ✅ **Financial Discipline:** Locks in favorable economics today
- ✅ **Operational Efficiency:** Leverages existing treasury capabilities
- ✅ **Stakeholder Confidence:** Demonstrates proactive risk management

### Recommended Action
**Approve Money Market hedge execution for EUR 12.5M receivable with immediate implementation.**

---

**Submitted by:** Ryan Wagar  
**Date:** December 5, 2025  
**Course:** FIN321 - International Finance

---

*This analysis incorporates real market data as of December 4, 2025 (EURUSD spot: 1.1621, USD rate: 3.875%, EUR rate: 2.00%) and demonstrates finance, quantitative analysis, and executive communication skills applicable to corporate treasury, investment banking, FP&A, and audit roles.*
