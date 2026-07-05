# ggboys.com — System Notes

ggboys.com is a live real-time digital-asset marketplace I co-founded and run. The source is private (it holds real money); these notes cover the architecture and the process behind it.

## Shape of the system

- Multi-service split on PostgreSQL + Redis: an auth/inventory/trading/orders/wallet/rental backend, a market-data gateway (K-line, search, rankings), and an escrow/ledger/risk/KYC admin service.
- Clients: a Nuxt3 web app, a Chrome extension, and a Flutter app, all fed by the same gateway.
- Catalog: 15,000+ items across 29 locales.

## What keeps it correct

- Order, wallet, inventory, and external settlement state stay consistent through explicit state machines: listing, purchase, protection/escrow, release/settlement, cancellation, dispute, failure.
- Money invariants: cents-based amounts, wallet/ledger separation, multi-currency display and settlement, explicit handling for failed payment and order actions.
- Every failure path is written out, because an external step failing mid-trade must never strand money or inventory.

## How it ships

I build it with an AI coding-agent workflow: root-cause research first, a code-verified plan, repeated external review, parallel multi-agent execution, and an eight-dimension audit that has to come back with zero criticals before anything deploys. [MemTree](https://github.com/YXH-GGBOYS/memtree) backs the agents with per-file relationship maps and known-pitfall checks.

---

Questions welcome: yinchuba@gmail.com · [yinxinghan.com](https://yinxinghan.com)
