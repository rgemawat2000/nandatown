# Does a small shop get a second chance after one late quote?

A small shop might send prices through a third-party platform while a large retailer connects directly. If the shop’s quote arrives late, it could lose the sale. Would it even get asked for a price on the **next** order?

## What I changed and expected

I used the built-in `marketplace` scenario at `mitaistudio/nandatown` commit `cd58d758b902d5091d131b85603f1787ad692a11`. I added one rule to `faults` in [marketplace.yaml](marketplace.yaml).

```yaml
- {action: delay, kind: quote_response, nth: 2, delay: 0.9}
```

I added 0.90 simulated seconds to the second quote response (previously no added delay). Seed 42, prices, stock, buyer settings and the duplicate delivery rule stayed fixed.

**Prediction before the run.** B would miss the 1.50 s cutoff. The [buyer](../../src/nandatown/sim/agents.py#L98-L125) would choose A, then [remember A after delivery](../../src/nandatown/sim/agents.py#L157-L168) and ask only A next time. I expected both runs to pass and spending to rise from $71.80 to $75.60.

## What happened

**Full event logs** &nbsp; [Baseline (65 events)](traces/baseline/events.jsonl) · [Delayed quote (66 events)](traces/latency/events.jsonl)

Each file is an unedited copy of the run’s `events.jsonl`. Select an event in the table to jump to its original line.

Both sellers sent quotes at 0.60 s (ev-17, ev-19). B listed at $19.95 and A at $21.00. The delay hit B’s message `m-4` ([ev-20](traces/latency/events.jsonl#L20)). It arrived **after the buyer chose A but before it accepted A’s counteroffer**.

| Evidence in `events.jsonl` | Baseline | One delayed quote |
| --- | --- | --- |
| B’s quote arrives | 0.70 s ([ev-21](traces/baseline/events.jsonl#L21)) | 1.60 s ([ev-25](traces/latency/events.jsonl#L25)) |
| Negotiation starts | B at 1.50 s ([ev-22](traces/baseline/events.jsonl#L22)) | A at 1.50 s ([ev-22](traces/latency/events.jsonl#L22)) |
| Accepted unit price | $17.95 at 1.70 s ([ev-29](traces/baseline/events.jsonl#L29)) | $18.90 at 1.70 s ([ev-30](traces/latency/events.jsonl#L30)) |
| Only seller asked in round two | B ([ev-43](traces/baseline/events.jsonl#L43)) | A ([ev-44](traces/latency/events.jsonl#L44)) |
| Total for four units | $71.80 ([ev-37](traces/baseline/events.jsonl#L37), [ev-61](traces/baseline/events.jsonl#L61)) | $75.60 ([ev-38](traces/latency/events.jsonl#L38), [ev-62](traces/latency/events.jsonl#L62)) |

**The buyer spent $3.80 more (+5.29%).** Half the increase came in round two, when nothing was delayed. Both runs passed all eight checks. The [evaluator](../../src/nandatown/sim/validators.py#L945-L985) checks memory reuse without measuring the cost of skipping a fresh comparison.

Compare `to` in the second-round requests, baseline first.

```jsonl
{"event_id":"ev-43","run_id":"sim-9e7fd79dd814","at":2.9000000000000004,"observer":"buyer-1","kind":"message_sent","subject":"m-9","detail":{"to":"seller-b","kind":"quote_request","conversation":"c-5","body":{"sku":"widget"}}}
{"event_id":"ev-44","run_id":"sim-0719f2262437","at":2.9000000000000004,"observer":"buyer-1","kind":"message_sent","subject":"m-9","detail":{"to":"seller-a","kind":"quote_request","conversation":"c-5","body":{"sku":"widget"}}}
```

## Does a quote arriving exactly on time count?

With 0.79 s of extra delay, B won twice. At 0.80 s and 0.81 s, A won twice. At 0.80 s both events occurred at 1.50 s. The [simulator breaks ties by scheduling order](../../src/nandatown/sim/engine.py#L83-L86), so the buyer’s previously scheduled decision (ev-22) came before B’s quote (ev-25).

This tests one scripted buyer over two orders. To know whether smaller merchants are more exposed, I’d need real quote delivery times by business size and integration type.

## Reproduce

From the repository root with NANDA Town installed, run each command separately.

```sh
nandatown run marketplace --seed 42 --out runs/baseline
nandatown run examples/marketplace-latency/marketplace.yaml --seed 42 --out runs/latency
```

Run `nandatown verify <bundle-directory>` on each new bundle. Both original bundles passed with evaluator `lab-0.2.6`. The linked files contain the event logs only. To repeat the timing check, change only `delay` to 0.79, 0.80 and 0.81 in turn.

## Assistance

I chose latency and the small-business question. ChatGPT and Codex helped compare experiments, proposed the prediction, prepared the YAML, ran the simulations and timing checks, compared the logs with the code and drafted this write-up.
