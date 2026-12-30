# Filters

An idea is a **niche plus a route** ("buy a septic inspection firm"), never just an industry. Order: gates, score, kill tests, owner review. Thresholds and weights are first guesses, to be tuned against the owner's judgement.

## 1. Gates

A fail backed by evidence rejects the idea. **"Unknown" parks it instead**: write down the single fact that would settle it and the cheapest way to get that fact. (Changed after run 1, which rejected ideas for missing data. The pass mark is unchanged.)

| Gate | Pass if |
|---|---|
| **Repeat demand** | Most revenue recurs by law, contract, or unavoidable need |
| **Low attention** | At most one funded consolidator **and** at most two funded AI startups aimed at this niche |
| **Runs without the owner** | A manager can be hired for it, and no sale depends on the owner's name, face or licence |
| **Survives AI** | A customer with a good AI tool would still pay, because of a licence, site visit, liability, or trusted access |
| **The money works** | Buy: `MIN_CASH_FLOW` met within `PRICE_BAND`, covering a manager and 1.25x loan payments with **no** AI gains. Build: 10 paying customers reachable within the test budget |
| **Allowed** | Fits `LOCATION` and `HARD_NOS`; the owner can legally own it |

### Two lanes

The gates above suit a business to own for years. They would throw out a fast, crowded trade that pays very well, so each idea is also checked against a second lane.

| | Lasting lane | Fast lane |
|---|---|---|
| What it is | Required, repeat, hard to replace | A trade where the numbers work today |
| Gates | All six above | Runs without the owner; allowed; profit per hour still positive after paying every person at market rates; test loss capped under $5,000 |
| Crowding | At most one consolidator, two AI startups | Allowed, if we can name why *we* would earn more than the average seller |
| Judged by | The 100-point score | A worked example (EXAMPLES.md) and a live test |
| Main risk | Overpaying | The margin disappears. State the sign that says stop |

### Quiet opportunities

People rarely post about a trade that pays well, so finding no public proof is **not** evidence against it. Look for traces instead:

- hiring for odd roles, new warehouse space, sudden headcount growth
- sold-price records, order counts and inventory turnover that can be counted
- suppliers running short, or limiting orders per customer
- special fee rates, which show where a platform sees volume or thin margins
- complaints from customers about waiting, not price

Traces justify a small test, never a purchase. Loud claims of income count for nothing without costs, and anyone selling a course on it is evidence of crowding.

## 2. Score (100 points)

Score each line 0 to 5, multiply by the weight. Advance at 70 or more, with no line below 2.

| Line | Weight | 0 | 3 | 5 |
|---|---|---|---|---|
| Demand is required | 4 | Optional | Painful to skip | Illegal to skip |
| Overlooked | 4 | On every "boring business" list | Known inside the trade | Hard to find any investor writing about it |
| AI leverage | 4 | Under 10% of cost is admin | About 25% | Over 40%, and shown in a real workflow |
| Owner independence | 3 | Owner is the product | Manager plus owner sales | Manager already runs it |
| Entry | 2 | No sellers or customers reachable | Some found | Several named and contactable |
| Downside | 2 | One customer over 25% of revenue, or heavy equipment | Mixed | Spread customers, little equipment |
| Owner's edge | 1 | None | Some | Sales, relationships and AI skill decide who wins |

## 3. Kill tests

A second agent, which has not seen the score, tries to reject the idea:

1. Name the three strongest competitors, including software and doing nothing.
2. Find the most recent investor or startup to enter.
3. Find the rule that creates demand, and any move to change it.
4. Find someone who failed at this or left it, and why.
5. Explain why it is still overlooked. **"Nobody noticed" is not an answer.** Good answers: too small for funds, awkward licence, unpleasant work, no clean data.

## 4. Evidence rules

- Every number needs a link and a date. Without one it is marked `guess`.
- Rank sources: government data and filings, then trade bodies, then deal data, then sellers and brokers, then blogs.
- Claims from anyone selling into the niche cannot support a gate alone.
- At least one real price, listing or customer quote before owner review.

## 5. Check against known cases

The gates should reproduce these. Evidence is in THESIS.md.

| Idea | Result | Stops at |
|---|---|---|
| Fire safety or commercial HVAC firm | Reject | Low attention |
| Calibration lab | Reject | Low attention |
| Tariff refund service | Reject | Low attention |
| AI bookkeeping firm | Reject | Low attention |
| Live-selling channel | Fast lane: test | Cost of goods unknown |
| Median BizBuySell listing | Reject | The money works |
| Small water-testing lab | Research further | Attention and cash flow unknown |

## 6. Record for each idea

```yaml
niche:
route: buy | build | build-then-buy
one_line:
gates: {repeat_demand: , low_attention: , owner_independent: , survives_ai: , money: , allowed: }
score: {required: , overlooked: , ai_leverage: , independence: , entry: , downside: , edge: , total: }
why_still_overlooked:
strongest_reason_to_reject:
evidence: [{claim: , url: , date: , grade: }]
first_year_onsite_need:
cheapest_next_test:
status: rejected | research | owner_review
```
