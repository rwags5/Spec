# FX HEDGING MODEL - STRUCTURED AI PROMPT

## GOAL
Create a comprehensive Excel file that models forward hedge, money market hedge, and option hedge strategies for a EUR receivable. The model must include sensitivity analysis, named ranges, color coding, and complete formula documentation for a EUR 12,500,000 receivable due in 360 days.

---

## CONTEXT
**Scenario**: A US-based company will receive EUR 12,500,000 in 360 days and wants to evaluate various FX hedging strategies to lock in USD proceeds and minimize currency risk.

**Business Objective**: Compare the effectiveness of different hedging instruments (forward contracts, money market hedge, put options, call options, and collars) across various future spot rates.

---

## INPUT VARIABLES (REAL MARKET DATA AS OF DECEMBER 4, 2025)

### Core Parameters
- `FC_AMT` = 12,500,000 (EUR receivable amount)
- `S0` = 1.1621 (Current EURUSD spot rate as of Dec 4, 2025)
- `F0` = 1.091 (1-year forward rate, provided)
- `r_USD` = 3.875% (US interest rate - Fed Funds midpoint 3.75%-4.00%)
- `r_EUR` = 2.00% (EUR interest rate - ECB deposit facility rate)
- `T_days` = 360 (Time to maturity in days)
- `T_yrs` = 1.0 (Time to maturity in years, calculated as T_days/360)

### Option Parameters
- `K_put` = 1.1518 (Put option strike price, near ATM)
- `K_call` = 1.1518 (Call option strike price, near ATM)
- `prem_put` = 0.017 (Put option premium per EUR)
- `prem_call` = 0.022 (Call option premium per EUR)

---

## EXCEL SPREADSHEET REQUIREMENTS

### 1. NAMED RANGES
Create and use the following standardized named ranges throughout the model:

**Input Variables:**
- `FC_AMT` → Foreign currency amount
- `S0_in` → Current spot rate
- `F0_in` → Forward rate
- `R_USD` → US dollar interest rate
- `R_EUR` → Euro interest rate
- `K_PUT` → Put strike price
- `K_CALL` → Call strike price
- `PREM_PUT` → Put premium
- `PREM_CALL` → Call premium
- `T_DAYS` → Days to maturity
- `T_YRS` → Years to maturity

**Calculated Values:**
- `FWD_USD` → Forward hedge USD proceeds
- `MM_USD` → Money market hedge USD proceeds
- `PUT_COST` → Total put premium cost
- `CALL_COST` → Total call premium cost

### 2. COLOR CODING SCHEME
Apply the following color scheme consistently:
- **YELLOW (RGB: 255,255,0)** = User Inputs / Decision Variables (all input cells)
- **LIGHT BLUE (RGB: 173,216,230)** = Assumptions / Market Data (spot rate, forward rate, interest rates)
- **LIGHT GREEN (RGB: 144,238,144)** = Formulas / Calculations (all computed values)
- **LIGHT GRAY (RGB: 211,211,211)** = Key Outputs / Results / KPIs (final USD proceeds)

### 3. MODEL STRUCTURE

#### Sheet 1: "FX Hedging Analysis"

**Section A: INPUTS (Rows 1-20)**
Create a clean input section with the following structure:
```
Row 1: Title "FX HEDGING STRATEGY ANALYSIS - INPUTS"
Row 2: User name, Date, Version
Row 4: Headers (Variable | Description | Value | Unit | Source)
Rows 5-15: Input variables with proper formatting
```

**Section B: HEDGE CALCULATIONS (Rows 22-60)**

*B1. Forward Hedge (Starting Row 24)*
- Calculate locked-in USD proceeds: `= FC_AMT * F0_in`
- Display: EUR amount, Forward rate, USD proceeds
- Color: Formulas = Green, Result = Gray

*B2. Money Market Hedge (Starting Row 30)*
Three-step calculation:
1. **Borrow EUR today**: `PV_EUR = FC_AMT / (1 + R_EUR * T_YRS)`
2. **Convert to USD today**: `USD_today = PV_EUR * S0_in`
3. **Invest USD for 1 year**: `FV_USD = USD_today * (1 + R_USD * T_YRS)`

Display each step clearly with intermediate results

*B3. Put Option Hedge (Starting Row 45)*
- Premium cost: `PUT_COST = FC_AMT * PREM_PUT * S0_in`
- Premium future value: `PUT_FV = PUT_COST * (1 + R_USD * T_YRS)`
- Put payoff formula: `= MAX(K_PUT - S_future, 0) * FC_AMT`
- Net USD proceeds: `= MAX(S_future, K_PUT) * FC_AMT - PUT_FV`

*B4. Call Option Hedge (Starting Row 55)*
- Premium revenue: `CALL_REV = FC_AMT * PREM_CALL * S0_in`
- Premium future value: `CALL_FV = CALL_REV * (1 + R_USD * T_YRS)`
- Call payoff: `= MAX(S_future - K_CALL, 0) * FC_AMT`
- Net USD proceeds: `= S_future * FC_AMT + CALL_FV - MAX(S_future - K_CALL, 0) * FC_AMT`

*B5. Collar Strategy (Starting Row 65)*
- Net premium: `= (PREM_CALL - PREM_PUT) * FC_AMT * S0_in`
- Combined payoff with both put and call options
- Net USD proceeds calculation

**Section C: SENSITIVITY ANALYSIS (Rows 75-95)**
Create a sensitivity table with:
- Future spot rates ranging from 0.95×S0 to 1.05×S0 (increments of 1%)
- Columns for each hedging strategy
- Conditional formatting to highlight best/worst outcomes
- Include these spot rates explicitly:
  - S_future = 1.1040 (95% of current spot)
  - S_future = 1.1156 (96%)
  - S_future = 1.1273 (97%)
  - S_future = 1.1389 (98%)
  - S_future = 1.1505 (99%)
  - S_future = 1.1621 (100% - current spot)
  - S_future = 1.1737 (101%)
  - S_future = 1.1853 (102%)
  - S_future = 1.1970 (103%)
  - S_future = 1.2086 (104%)
  - S_future = 1.2202 (105%)

**Section D: VERIFICATION & CROSS-CHECKS (Rows 100-110)**
- **Interest Rate Parity Check**: Verify F0 ≈ S0 × (1 + R_USD × T_YRS) / (1 + R_EUR × T_YRS)
- **Formula Audit**: List key formulas for transparency
- **Data Validation**: Confirm all named ranges exist and are properly referenced

### 4. FORMATTING REQUIREMENTS
- **Font**: Arial 10pt for data, Arial 12pt Bold for headers
- **Borders**: Use borders to separate sections clearly
- **Number Formats**:
  - Currencies: $#,##0.00 or €#,##0.00
  - Exchange rates: 0.0000
  - Interest rates: 0.00%
  - Percentages: 0.0%
- **Column Widths**: Auto-fit or set to appropriate widths for readability
- **Row Heights**: Adequate spacing between sections (2-3 blank rows)

---

## MODEL LOGIC (PSEUDOCODE)

### Forward Hedge
```
USD_proceeds = FC_AMT * F0_in
```

### Money Market Hedge
```
Step 1: PV_EUR = FC_AMT / (1 + R_EUR * T_YRS)
Step 2: USD_today = PV_EUR * S0_in
Step 3: FV_USD = USD_today * (1 + R_USD * T_YRS)
```

### Put Option
```
PUT_COST_TODAY = FC_AMT * PREM_PUT * S0_in
PUT_COST_FV = PUT_COST_TODAY * (1 + R_USD * T_YRS)
PUT_PAYOFF = MAX(K_PUT - S_future, 0) * FC_AMT
NET_USD = MAX(S_future, K_PUT) * FC_AMT - PUT_COST_FV
```

### Call Option (Selling)
```
CALL_REV_TODAY = FC_AMT * PREM_CALL * S0_in
CALL_REV_FV = CALL_REV_TODAY * (1 + R_USD * T_YRS)
CALL_PAYOFF = MAX(S_future - K_CALL, 0) * FC_AMT
NET_USD = S_future * FC_AMT + CALL_REV_FV - CALL_PAYOFF
```

### Collar
```
NET_PREM_TODAY = (PREM_CALL - PREM_PUT) * FC_AMT * S0_in
NET_PREM_FV = NET_PREM_TODAY * (1 + R_USD * T_YRS)
PUT_PAYOFF = MAX(K_PUT - S_future, 0) * FC_AMT
CALL_PAYOFF = MAX(S_future - K_CALL, 0) * FC_AMT
EFFECTIVE_RATE = MAX(MIN(S_future, K_CALL), K_PUT)
NET_USD = EFFECTIVE_RATE * FC_AMT + NET_PREM_FV
```

---

## VERIFICATION REQUIREMENTS

The AI must validate the following:

### 1. Interest Rate Parity
Verify that the forward rate aligns with interest rate parity:
```
F0_theoretical = S0 * (1 + R_USD * T_YRS) / (1 + R_EUR * T_YRS)
Difference = ABS(F0_in - F0_theoretical)
Tolerance = 0.01

IF Difference < Tolerance THEN "PASS" ELSE "FAIL: Check inputs"
```

### 2. Named Range Validation
Confirm all named ranges exist and reference correct cells:
- Create a validation table listing each named range and its cell reference
- Use formula: `=GET.WORKBOOK(1)` or VBA to list all names

### 3. Formula Consistency
For each hedge strategy, verify:
- No circular references
- All formulas use named ranges (not hard-coded values)
- Sensitivity table formulas correctly reference scenario spot rates

### 4. Output Reasonableness
Check that:
- All USD proceeds are positive
- Forward hedge value falls within sensitivity analysis range
- Money market hedge ≈ Forward hedge (within 2% due to parity)
- Option strategies show proper payoff profiles

---

## EXPORT & OUTPUT REQUIREMENTS

### File Specifications
- **Format**: Excel Workbook (.xlsx)
- **Filename**: `FX_Hedging_Model_12.5M_EUR_v1.xlsx`
- **Compatibility**: Excel 2016 or later
- **File Size**: < 5 MB

### Documentation Requirements
Include a "README" sheet with:
1. Model purpose and overview
2. Input variables explanation
3. Assumptions and limitations
4. How to use the sensitivity analysis
5. Formula reference guide
6. Version history

### Quality Assurance
Before export, ensure:
- [ ] All named ranges are defined
- [ ] Color coding is applied consistently
- [ ] No #REF!, #DIV/0!, or other errors
- [ ] Sensitivity table calculates correctly
- [ ] Verification checks pass
- [ ] File opens without errors
- [ ] Print preview shows professional layout

---

## ADDITIONAL SPECIFICATIONS

### Assumptions to State Clearly
1. **Day Count Convention**: 360-day year for simplicity
2. **Settlement**: T+2 for spot transactions
3. **Costs**: No transaction costs or bid-ask spreads (other than option premiums)
4. **Credit Risk**: Counterparties are creditworthy
5. **Market Conditions**: Continuous markets, no gaps

### Professional Standards
- Use consistent terminology throughout
- Include units for all values (USD, EUR, %, days)
- Round to appropriate decimal places
- Avoid excessive decimal precision in displays

### Error Handling
- Use IFERROR() to handle division by zero
- Validate that T_YRS > 0
- Ensure interest rates are expressed as decimals (e.g., 3.875% = 0.03875)

---

## SUCCESS CRITERIA

The model is complete when:
1. ✅ All input variables are clearly defined with proper color coding
2. ✅ Named ranges are created and used consistently
3. ✅ Four hedge strategies calculate correctly
4. ✅ Sensitivity analysis covers ±5% spot rate range
5. ✅ Interest rate parity validation passes
6. ✅ No formula errors exist
7. ✅ Professional formatting throughout
8. ✅ File exports successfully as .xlsx
9. ✅ Documentation is clear and complete
10. ✅ Model produces actionable insights for hedging decision

---

## EXAMPLE OUTPUT STRUCTURE

### Expected Results Preview (Approximate)

**Forward Hedge**: ~$13,637,500
**Money Market Hedge**: ~$13,640,000 (should be close to forward)
**Put Option (Floor protection)**: Downside protected at strike, upside open
**Call Option (Sell upside)**: Enhanced yield, capped upside
**Collar**: Protected range between strikes

---

**END OF PROMPT**

*This prompt is designed to be executed by Claude or similar AI assistants with Excel generation capabilities. All specifications are based on real market data as of December 4, 2025.*
