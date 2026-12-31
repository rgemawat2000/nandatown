# Can a cheaper listing cost the buyer a deal?

In the baseline, the buyer asked both sellers for a price and negotiated only with the cheaper one. What happens when that seller cannot meet the buyer's limit?

## Prediction before the changed run

Raise only `seller-b.config.floor_cents` from 1700 to 1901. The one-cent gap above the $19.00 per-unit cap makes agreement with B impossible while keeping B's listing ($19.95) cheaper than A's ($21.00). The buyer should still choose B, reject its counteroffer and stop without bargaining with A. I expect zero completed orders despite A having room to make a deal.

The prediction was informed by reading the scripted buyer and seller rules. The baseline is `marketplace` at `cd58d758b902d5091d131b85603f1787ad692a11`, seed 42. The changed file keeps the scenario name, evaluator, listed prices, buyer, stock, two planned orders of two units, and duplicate-delivery rule fixed.

## What happened

Both sellers replied. The buyer picked B and offered $15.96 per unit in both runs. The first difference in behavior came at event 26.

| Evidence in `events.jsonl` | Baseline | Higher floor |
| --- | --- | --- |
| Lines 17–21, quotes sent and delivered | A $21.00, B $19.95 | A $21.00, B $19.95 |
| Lines 22–23, seller and opening offer | B, $15.96 | B, $15.96 |
| Line 26, B's counteroffer | $17.95 | $19.01 |
| Line 29, buyer's decision | `offer_accepted` | `negotiation_abandoned` with `price_above_cap` |
| Outcome | 2 payments of $35.90 (lines 37 and 61), 4 units | Run ends on line 30, 0 orders and $0 spent |

## Check the raw output

These are the original lines 26 and 29 from each `events.jsonl`. The amounts are in cents. Compare `cents` in the first line and `kind` in the second.

**Baseline**

```jsonl
{"event_id":"ev-26","run_id":"sim-9e7fd79dd814","at":1.6,"observer":"seller-b","kind":"counter_made","subject":"n-1","detail":{"cents":1795}}
{"event_id":"ev-29","run_id":"sim-9e7fd79dd814","at":1.7000000000000002,"observer":"buyer-1","kind":"offer_accepted","subject":"n-1","detail":{"cents":1795}}
```

**Higher floor**

```jsonl
{"event_id":"ev-26","run_id":"sim-d8442136e4e4","at":1.6,"observer":"seller-b","kind":"counter_made","subject":"n-1","detail":{"cents":1901}}
{"event_id":"ev-29","run_id":"sim-d8442136e4e4","at":1.7000000000000002,"observer":"buyer-1","kind":"negotiation_abandoned","subject":"n-1","detail":{"reason":"price_above_cap"}}
```

## Why did the report flag discovery?

I expected the negotiation to break down. The surprise was the report's first failure, `discovery`. Was A's quote missing? Events 20 and 21 show both replies arrived. The [discovery check](../../src/nandatown/sim/validators.py#L949-L959) expects three quote requests, including one in round two. The baseline has that third request at event 43. The [buyer](../../src/nandatown/sim/agents.py#L118-L168) only schedules another round after delivery. Once B's counter exceeded the cap, the buyer stopped without trying A.

A deal with A was possible under the [seller's rule](../../src/nandatown/sim/agents.py#L61-L73). An opening bid of 80% of $21.00 gives $16.80. The midpoint of $16.80 and $21.00 is $18.90, above A's $18.00 floor and below the $19.00 cap. This is a calculation. A never received a bid. The result applies to this scripted buyer with no fallback.

## Reproduce

From the repository root with NANDA Town installed, run each command separately. The second command writes a complete bundle and returns exit code 1 because the marketplace checks fail.

```sh
nandatown run marketplace --seed 42 --out runs/baseline
nandatown run examples/marketplace-price-floor/marketplace.yaml --seed 42 --out runs/changed
```

Use `nandatown verify` on each printed bundle directory. Both original bundles verified with evaluator `lab-0.2.6`.

## Assistance

I chose the seller floor experiment from options discussed with ChatGPT and Codex. Codex proposed the prediction after reading the source, prepared the YAML, ran the simulations, compared the traces against the validator and drafted this write-up.
