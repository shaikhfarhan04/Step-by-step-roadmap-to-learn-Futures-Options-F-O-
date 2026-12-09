# **Step-by-step roadmap to learn Futures & Options (F&O)**

If you're starting from zero, I recommend learning F&O in a structured way over **12 weeks**, starting with stock market fundamentals, then futures, options, strategies, risk management, and finally paper trading.

Since you're in India, we'll focus on the **NSE F&O market**, including NIFTY, BANKNIFTY, FINNIFTY and stock derivatives.

# **Your 12-week learning journey**

# **1–2**

**Stock market basics**

Understand the market

# **3–4**

**Futures**

Understand contracts and margin

# **5–7**

**Options**

Calls, puts and Greeks

# **8–9**

**Strategies**

Spreads and hedging

# **10–11**

**Technical analysis**

Charts and trade setups

# **12**

**Paper trading**

Practice and evaluate

## **Phase 1: Stock market fundamentals (Weeks 1–2)**

Before learning F&O, understand how the stock market works.

Learn these topics:

1. What is NSE and BSE?
2. What is NIFTY 50 and BANKNIFTY?
3. What are equity, indices and shares?
4. What is intraday trading?
5. What is delivery trading?
6. What are market orders, limit orders and stop-loss orders?
7. What are volume, liquidity and volatility?
8. What are support and resistance?

**Practical exercise:** Open a chart of NIFTY 50 and observe how its price moves during a trading session.

## **Phase 2: Understand Futures (Weeks 3–4)**

Futures are contracts in which two parties agree to buy or sell an underlying asset at a predetermined price on a future expiry date.

Learn:

- What is a futures contract?
- Lot size and contract value.
- Expiry date.
- Futures price versus spot price.
- Long futures and short futures.
- Initial margin and maintenance margin.
- Mark-to-market (MTM) settlement.
- Basis and rollover.

**Example:**

Suppose NIFTY futures are trading at 25,000.

- You buy one futures contract.
- NIFTY rises to 25,100.
- Your gross profit = 100 × lot size.
- If NIFTY falls to 24,900, you incur the corresponding gross loss.

Remember that futures provide leverage, so losses can accumulate quickly.

## **Phase 3: Understand Options (Weeks 5–7)**

This is the most important part of your F&O learning.

**Understand the two basic option types**

CALL OPTION

**CE – Call**

Gives the buyer the right, but not the obligation, to buy the underlying at the strike price.

Bullish market view.

[¿Cuál es la diferencia entre la tendencia alcista y bajista? | EBC Financial Group](https://images.openai.com/static-rsc-4/Uk5UJ4qY92L-E9IJ3u-0qmk-XSdg8BwfxPrWTS-oQHKFkMY1hBexJnmCz14SnGvJunAx7PtGQUUVtrLliVJjGKhLegKgIa7qSLAOS84Gdzqhqs9hgTqhxvPUc4gSX1nHLpGJcgXg3NNssBov4yOp-AHwPbUAaF0Ka0oszH_8M7w?purpose=inline)

PUT OPTION

**PE – Put**

Gives the buyer the right, but not the obligation, to sell the underlying at the strike price.

Bearish market view.

[declining candlestick graph showing downward momentum in global markets with red resistance indicators](https://images.openai.com/static-rsc-4/Di0XVqlIeGL4bu2XXTgC4Pskl9XDOLbkLexRV7ACUucaIQS-p6ehs4XeHPW7xy2HzcNQvTDXd-SdOhCrSLslfG-IpI6_VKc37PJlctFP1RCyjzswBaXNKbBZEveTErxN7sxDPGUs7PXyaBnPjZq9xD5yHV09quaWu4l7CLyXNzh228bqms3SOya8D_HFSwBT?purpose=inline)

Learn these concepts in order:

1. Call option (CE).
2. Put option (PE).
3. Strike price.
4. Premium.
5. Expiry.
6. In-the-money (ITM).
7. At-the-money (ATM).
8. Out-of-the-money (OTM).
9. Intrinsic value.
10. Time value.
11. Option chain.
12. Open interest (OI).
13. Implied volatility (IV).

**Example:**

Suppose NIFTY is at 25,000.

You buy a 25,100 CE at a premium of ₹100.

If the index rises, the option may gain value. However, the premium also depends on time remaining, implied volatility and other factors.

For a long option held until expiry, the breakeven is:

- CE: Strike price + premium.
- PE: Strike price − premium.

Ignoring transaction costs and assuming the same underlying and expiry.

### **Phase 4: Option Greeks (Week 7)**

Greeks help explain why an option premium changes.

| Greek | What it tells you                                 |
| ----- | ------------------------------------------------- |
| Delta | How much premium may change when underlying moves |
| Gamma | How quickly Delta changes                         |
| Theta | How much value an option may lose as time passes  |
| Vega  | Sensitivity to implied volatility                 |
| Rho   | Sensitivity to interest rates                     |

Prioritize Delta, Gamma, Theta and Vega first.

**Practical exercise:** Track one NIFTY ATM call and one ATM put. Observe how their premiums change when NIFTY moves, time passes and volatility changes.

## **Phase 5: Learn F&O trading strategies (Weeks 8–9)**

Don't jump directly into complicated strategies. Learn these in order.

[Bull Call Spread Options Strategy – All you should know](https://images.openai.com/static-rsc-4/eb7TtwNu0SnJDoqnKrpBq4EhJm_bONXvawx1ZlkGiriQ_k-1QV6VHR1-SB8VJzkvbaTlXkVsfU4fcLoC1MVZ-cOTTRFyA364ixFhPmBw-5fitPmSIIWhbxFtvpTZrFeiMelS2Z_OEQ55Q6gg44E4mWfXTnv1PfhIrUK9rpXq1b0?purpose=inline)

**1. Bull Call Spread**

Used for a moderately bullish outlook. Buy a lower-strike call and sell a higher-strike call.

[Bear Put Spread - An Option Trading Strategy](https://images.openai.com/static-rsc-4/4clXStA6RgydCwZVkuIXTdsHCGLlRxqPMZqgNQtLyX7g4e9wWq9XVg7mwjlg7IGd0L4d0gtiX3A8j861ogkmqn6IaD8MykJ5kFsaQZ-iRQPFox95_Eahz32oLARDq_SyRKQmNxA5eObJrW23aNMTOgoQoTMtpXNdXOr7c3gBuA4?purpose=inline)

**2. Bear Put Spread**

Used for a moderately bearish outlook. Buy a higher-strike put and sell a lower-strike put.

[Benefits of options trading | CMC Markets](https://images.openai.com/static-rsc-4/oY9VG05wOjryvdhUggj8syE70BzxY4iOogOoVjGpdApfU4LidDFr5gwxyZSB-ttHdOfH90_0fm43M66MU4LdigKeeG2UP3onoQxO0GZMH7Y3-Qs978-jWh66MrqJSAFd8xYiaettw2UJCawAFmV0n5sSWDhAErMARvsBXTKLCmo?purpose=inline)

**3. Long Straddle**

Buy a call and put at the same strike and expiry. Benefits from a sufficiently large move in either direction.

[What is an Iron Condor? - 2023 - Robinhood](https://images.openai.com/static-rsc-4/BQRU-Hc8ncdhkhw2n6366uUano7PiMhcO08H6Q0RtzA6QHeacNmHhifcc61Gc6uhoTxCOxIfiGzDTN0cK3U-vJFYY3525oifUA1XgddfWvJZtyZvDsRzuyyLXDRsn1KLz3XgglmavdaLQHHc4Blkd_r5sUppAN96noKjJu5gRUg?purpose=inline)

**4. Iron Condor**

A four-leg strategy designed for a range-bound market, with defined maximum profit and loss.

Also learn:

- Covered calls.
- Protective puts.
- Long strangle.
- Calendar spreads.
- Hedging strategies.

For every strategy, understand:

- Maximum profit.
- Maximum loss.
- Breakeven points.
- Margin requirement.
- Expiry payoff.
- Impact of volatility and time decay.

## **Phase 6: Technical analysis (Weeks 10–11)**

Learn to read price charts and understand market behaviour.

Topics:

1. Candlestick patterns.
2. Support and resistance.
3. Trendlines.
4. Moving averages (20 EMA, 50 EMA).
5. RSI.
6. VWAP.
7. Volume analysis.
8. Breakouts and breakdowns.
9. Gap-up and gap-down.
10. Risk/reward ratio.

[Stonkzz Daily - India's Cleanest Daily Stock Market Report](https://images.openai.com/static-rsc-4/-pST7JSbvvpBbVJUa_2NpxrC3ILnAPwMs0S_ty_9wI2zsG_Uu7XiIGl15dhd9dM3M_PbTMIKHJje05ajPR8ha8HEvybYInTGdPiXuq6m_ms2zUBMeLOtNW-xVul4VcpxdmbACbB1lxgNvUj8A7vx-Z9GMWCQDzUqqe_B_b177II?purpose=inline)

[How to Select Technical Indicators: Building a Solid Foundation - My Framer Site](https://images.openai.com/static-rsc-4/cSla7S5-XojWg72IKb_aEBXXotrblVOgPaZEJVJvG90bdC7rYoK7rIpY7RpAhDf4YEAwtFwXOlUPyZeR6oVMEpqnhyrhQFDYKKQNB00irsNR2oPNTj2gsAWtbaZHKV4PQDg5lMLWHEtWIgjRHOiSMVT3PMsstRNrlpAS0QDe0Lw?purpose=inline)

[RSI Trading Strategy: The Complete Guide for Stock Traders (2026) | Dhanith Trading](https://images.openai.com/static-rsc-4/C4tiaZ9V86fL2RJqVdi4eXZDWFlD0pd4LnG2LElXhVfmr0zI2v21efIqNtdChB7tQPio1NApwbEUWeHG1hyRD_TUB2KyETP03ZwwiiAhWWegZYYE-H4ToRgTQs18R6sRoIgpXN8ujkPqonBZC4ezqzUc7BwGBcjUZUxbbxMpvso?purpose=inline)

10

**Important:** Indicators are tools, not guaranteed buy/sell signals.

## **Phase 7: Paper trading (Week 12)**

Before putting real money at risk, practice without placing actual orders.

Your daily exercise:

1. Check NIFTY market direction.
2. Identify support and resistance.
3. Observe the option chain.
4. Identify ATM, ITM and OTM strikes.
5. Record the option premium.
6. Write down a hypothetical trade.
7. Record entry, stop-loss and target.
8. Calculate hypothetical profit or loss.
9. Review the outcome after market close.

Maintain a trading journal:

| Date  | Strategy         | Entry | Exit | P&L  |
| ----- | ---------------- | ----- | ---- | ---- |
| Day 1 | Bull Call Spread | ₹100  | ₹120 | +₹20 |
| Day 2 | Bear Put Spread  | ₹90   | ₹75  | -₹15 |

These are illustrative premium figures, not live market prices.

## **8. Best free resources to learn F&O**

[Varsity by Zerodha - Education App | MWM](https://images.openai.com/static-rsc-4/foygCXDboyUTaN2aDyvJy_8tCTD_htHQHBVS6ds8JecH7lW01-zxrcFj5iRNjWsFgTFIn-txfzXFrHuLy06EFgi6Rq4VjCIIziMh315QFqqKiSgl1qzIWH68wDLp-2PBB-ERPmjFoAeozuiv7tIiSgEvR91oRkjt8rzQ_KiCclY?purpose=inline)

**1. Zerodha Varsity**

Recommended starting point

Free educational modules covering options, Greeks, strategies and practical examples.

[Start learning at Zerodha Varsity](https://zerodha.com/varsity/?utm_source=chatgpt.com)

[NSE issues alert against entities offering dabba trading, investment tips via Telegram channel and Instagram - The Economic Times](https://images.openai.com/static-rsc-4/19e20-yzRdIGNaZG2tFf_GJD7Nml--V-WB1w6paQ5S1hWUsODHECF_EC0mcrkIenAim9YDZ25873Ko0KjLFgsUnrA2H1rA_3TKE6vaP-qz205ywE1tV4ZXGHCxJsns4dhgCO6vLFrjkV0Cj_W9_P_o2_B5pPImY54Ht0uQpE15U?purpose=inline)

**2. NSE Academy**

Structured derivatives courses and learning material.

[NSE Futures & Options course](https://www.nseindia.com/static/learn/advance/futures-and-options-online-self-Paced?utm_source=chatgpt.com)

[New Sebi Rule : Reduction of weekly expiries: Starting November 20, 20](https://images.openai.com/static-rsc-4/-t0B_YdCkXZQflivejYpy0J7GYghPCgbkvEVYLPdQd3fUeAO5DUzDVi5HhCPcUTyGuA-OjCoT0QTm9oG6CL_t5UBiBioCutzH7fF7f5GyrCAPFSiJN7OTe7ssC3cTXBdQ2m-0GoA-i3RA4gXPzMvz1Qmh_QdXwYQnU-c6EpIccY?purpose=inline)

**3. SEBI**

Read the official research on retail F&O trading performance and risk.

[SEBI F&O profitability study](https://www.sebi.gov.in/reports-and-statistics/research/aug-2026/study-profitability-of-individual-traders-in-the-equity-derivatives-segment-fy25-fy26-_103835.html?outputType=chromeless\&utm_source=chatgpt.com)

## **9. Risk management – the most important subject**

Do not skip this section. Understanding options is not enough; protecting capital is equally important.

Learn:

- Position sizing.
- Stop-loss management.
- Risk/reward ratio.
- Maximum daily loss.
- Maximum weekly loss.
- Gap risk.
- Expiry-day risk.
- Liquidity and bid-ask spread.
- Brokerage, STT and other transaction costs.
- Overnight and event risks.

Important reality check

**F&O is a high-risk activity.**

SEBI's August 2026 study found that 87.7% of individual traders in equity derivatives incurred losses in FY 2025–26.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.sebi.gov.in\&sz=32)

Securities and Exchange Board of India+1



My recommendation is to spend at least 4–8 weeks paper trading after completing the theoretical learning. Do not borrow money or use essential savings for trading.

## **10. Daily study timetable**

You can follow this routine with approximately 1.5 hours per day.

| Activity                 | Time        |
| ------------------------ | ----------- |
| Learn a new concept      | 30 min      |
| Watch practical examples | 20 min      |
| Study NIFTY charts       | 15 min      |
| Study option chain       | 15 min      |
| Practice calculations    | 10 min      |
| Revise notes             | 10 min      |
| **Total**                | **100 min** |

## **11. Your F&O progress checklist**

**Learning progress**

# **0%**

0 of 14 completed

Understand stock market basics

Understand futures contracts

Understand call and put options

Calculate option premiums and expiry payoff

Understand ITM, ATM and OTM

Understand option Greeks

Read the NSE option chain

Understand Open Interest and IV

Learn four basic option strategies

Understand technical analysis

Learn risk and money management

Complete at least 30 paper trades

Maintain a trading journal

Review performance and trading costs

## **12. Let's start your F&O learning journey**

I suggest we learn this like a structured classroom course, rather than jumping between random YouTube videos.

I can teach you each topic with:

- Simple explanations in everyday language.
- Indian stock market examples.
- NIFTY and BANKNIFTY examples.
- Numerical calculations.
- Realistic trading scenarios.
- Practice questions and quizzes.
- Assignments after each chapter.

**First, tell me your current knowledge level:**

**1. How much do you know about the stock market?**

Complete beginner – I know nothing about F&O.

Basic – I understand stocks and mutual funds.

Intermediate – I understand intraday and options basics.

**2. What is your main goal?**

Learn F&O from scratch.

Become an options buyer.

Learn futures and options strategies.

Develop disciplined trading skills.

**3. How much time can you study daily?**

30 minutes

1 hour

2 hours

Start my F&O course&#x20;

My goal is to help you understand F&O properly before you risk even ₹1 in the live market.
