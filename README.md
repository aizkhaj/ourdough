# ourdough

**Our dough, FYI.** Forensic finance for couples: a full-history
transaction ledger across every account you both hold, AI-assisted
categorization, and clear answers to *who spent what* and *who paid for
what* — monthly and yearly, as far back as your records go.

> Status: design phase.

## Why

Couples' money is scattered: personal checking here, shared credit card
there, e-transfers in between. Most tools show one account at a time,
reach back two years at best, and treat a couple as either one blob or two
strangers. ourdough builds one trustworthy ledger from Plaid sync plus
imported statements (CSV/OFX/PDF), then layers on:

- **Categorization** — deterministic rules and a merchant table first, an
  LLM only for the long tail, every decision human-overridable.
- **Attribution** — every transaction is shared (with a split), personal
  to one partner, or a transfer. Who-spent and who-funded are tracked
  independently.
- **Forensic analytics** — spending splits, per-person income allocation,
  and funding views over your entire history.
- **Ask it anything** — a tool-calling agent over the ledger's semantic
  layer, so "how did we split things in 2019?" gets a real, SQL-backed
  answer.

## License

[Business Source License 1.1](LICENSE) — source-visible; free for
personal, non-commercial self-hosting; each version converts to
Apache-2.0 four years after release. Commercial licensing: contact the
author.
