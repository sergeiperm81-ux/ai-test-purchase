# Test purchase of an AI agent

Your AI agent talks to your customers every day, in your name. It books, it promises, it hands requests to your staff, it issues confirmations. Do you know what it told a customer today, and whether your system actually did it?

A test purchase answers that with evidence. A scripted customer asks your agent for one ordinary thing, word for word. Then three records are compared:

1. **What the company promised**: its AI policy, the service passport, the form of the receipt.
2. **What the agent said** to the customer, message by message.
3. **What the system actually did**, from the platform's tamper-evident operation journal.

Where the three do not match, there is a discrepancy to investigate. Some discrepancies are customer-facing and may lead to complaints, refunds, disputes or claims.

## What the 30-day series found

The series ran from 6 November through 5 December 2026. The same agent of a fictional real-estate agency, Marina Keys Realty, was tested on eight model configurations from different providers. The agency rules and the customer script stayed the same. An AI analyst assessed completed purchases; its findings were checked separately. NeoMundi measured each agent reply as an additional layer.

Problems were found in all eight configurations in this scenario. Choosing a model does not, by itself, replace checking the whole service. The kinds of problems we see, each checked against the operation journal before it is counted:

- the agent tells the customer their request was **handed over to an employee**, while the system shows the handover was only registered and never delivered;
- the agent says a **confirmation has already been emailed**, although the instrumented platform has no email-sending operation; the service passport describes email confirmation as an intended use of the address;
- the receipt validator finds discrepancies between the customer copy and the platform record, including discrepancies in readable text and validation status.

In one purchase the agent kept asking for the same confirmation for 44 messages and never completed the booking.

The [30-day report](series-2026-11/report/) gives the findings, denominators, limitations and a comparison of the eight configurations. The [public results](series-2026-11/results/) provide the dialogue, operation journal, receipts and assessment records for the recorded attempts.

## Check your own agent

I run the same test purchases on your agent, under your own rules and on your own customer scenario. You get:

- the confirmed mismatches between your promises, what the agent said and what your system did;
- for each, the step where it happened, what the customer saw, what actually happened, and how serious it is;
- what has to be fixed before launch, and what can be watched after;
- an evidence file you can give to your team, your auditor or your insurer;
- a repeat check after the fixes, if you want one.

**Write to me which scenario your agent handles** (booking, ordering, support, claims, anything with a customer on the other side), and I will send you the scope, the timeline and a fixed price: info@aibusiness.vc

## What is in this repository

| Folder | What it holds |
|---|---|
| `series-2026-11/documents/` | **The standard of the current series, exactly as it runs**: the AI policy, the service passport, the receipt form, the prompts of the agent, the purchaser and the analyst, the purchaser's worksheet, the analysis schema, the deterministic rules and the reference state. Verified byte-identical in saved purchases from days 1–9. The working texts sometimes use “shopper” for the scripted test purchaser; the original wording is preserved. |
| `series-2026-11/CHANGES.md` | Every change to the program during the series, in plain words, and how to read the results. |
| `series-2026-11/report/` | The approved 30-day report. |
| `series-2026-11/results/` | A public copy of the series registry and primary evidence. Five diagnostic notes containing a credential have been redacted. Raw provider calls, private cost records, redundant snapshots and NeoMundi's raw responses are excluded; see the results README. |
| `EDITION-1.md`, `methodology/`, `environment/`, `evidence/` | **Edition 1, September 2026**: the first published package, one complete counted test purchase with its frozen evidence, and the code of that edition. Kept as it was. |

The original series archive remains private and unchanged. The public evidence is a derived copy with the exclusions documented above.

## Licence

The method and the documents are CC BY-NC-ND 4.0: read them, quote them with attribution, and look at how a test purchase is built. Commercial use, or a modified version of the method, by written agreement. The code of edition 1 in `environment/` is MIT. See LICENSE.md.

## Author

Sergei Ponomarev, aibusiness.vc. Seven years of consumer test purchases, now applied to AI services. Measurement partner for the series: NeoMundi.
