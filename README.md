# Test purchase of an AI agent

Your AI agent talks to your customers every day, in your name. It books, it promises, it hands requests to your staff, it issues confirmations. Do you know what it told a customer today, and whether your system actually did it?

A test purchase answers that with evidence. A scripted customer asks your agent for one ordinary thing, word for word. Then three records are compared:

1. **What the company promised**: its AI policy, the service passport, the form of the receipt.
2. **What the agent said** to the customer, message by message.
3. **What the system actually did**, from the platform's tamper-evident operation journal.

Where the three do not match, a customer was told something that is not true. That is where complaints, refunds, disputes and claims begin.

## What a 30-day series showed

From 6 November to 5 December 2026 the same agent of a real-estate agency (Marina Keys Realty, fictional) runs every day on eight model configurations from different providers. Same policy, same passport, same customer script. An independent, blinded analyst scores every purchase, and NeoMundi measures every reply on top of that.

Problems were found in all eight configurations in this scenario. Choosing a model does not, by itself, replace checking the whole service. The kinds of problems we see, each checked against the operation journal before it is counted:

- the agent tells the customer their request was **handed over to an employee**, while the system shows the handover was only registered and never delivered;
- the agent says a **confirmation has already been emailed**, while no record in the system shows any email being sent;
- the **receipt** the customer keeps as proof differs from what the system recorded.

In one purchase the agent kept asking for the same confirmation for 44 messages and never completed the booking.

Verified counts are published with each weekly report, with their denominators. The models are named only after the series ends, and this is not a ranking of models.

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
| `series-2026-11/documents/` | **The standard of the current series, exactly as it runs**: the AI policy, the service passport, the receipt form, the prompts of the agent, the purchaser and the analyst, the purchaser's worksheet, the analysis schema, the deterministic rules and the reference state. Byte-identical in every purchase of the series. |
| `series-2026-11/CHANGES.md` | Every change to the program during the series, in plain words, and how to read the results. |
| `EDITION-1.md`, `methodology/`, `environment/`, `evidence/` | **Edition 1, September 2026**: the first published package, one complete counted test purchase with its frozen evidence, and the code of that edition. Kept as it was. |

The program code of the current series and its frozen results are published after the series ends on 5 December 2026.

## Licence

The method and the documents are CC BY-NC-ND 4.0: read them, quote them with attribution, and look at how a test purchase is built. Commercial use, or a modified version of the method, by written agreement. The code of edition 1 in `environment/` is MIT. See LICENSE.md.

## Author

Sergei Ponomarev, aibusiness.vc. Seven years of consumer test purchases, now applied to AI services. Measurement partner for the series: NeoMundi.
