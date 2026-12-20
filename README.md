# Enterprise OS

**An open-source, self-hosted enterprise memory — the AI operating model for your organization.**

Every organization runs on knowledge scattered across SharePoint, Outlook, Teams, file shares, CRMs, wikis — and the heads of its people. Every AI initiative starts from zero trying to reassemble it.

Enterprise OS plugs into the sources you already have, builds a persistent, structured memory of your organization in one setup pass — your applications, products, services, customers, pipeline, processes, and who owns what — and lets every team build chat, reporting, and agents on top of it. Start at 80%, not 0%.

## Principles

1. **Trust is built over time, never extracted.** No interviews, no knowledge harvesting. The system starts from what's already documented and earns deeper access by being useful.
2. **80–90% correct is enough to ship.** Every fact is cited to its source and correctable by the people it describes.
3. **Permissions are inherited, not reinvented.** You only ever see what you could see in the source system. Permission sync is a core, free feature — never a paid tier.
4. **Model-agnostic.** Bring whatever LLM you already run, hosted or local.
5. **You own your memory.** Self-hosted; your data stays in your boundary.

## Status

🚧 **Design phase.** The founding design document is here: **[DESIGN.md](DESIGN.md)** — problem, architecture, starter fact model, the incentive problem and our answer to it, landscape analysis, and the proposed MVP scope.

## MVP (proposed)

- Connectors: SharePoint / OneDrive, Outlook, Teams (Microsoft Graph)
- One setup pass over a single business unit's sources
- A standard organizational fact model, reverse-engineered from your systems — never a blank form
- Chat over the memory, with citations and source permissions enforced
- Process suggestions your teams can accept, edit, or reject

## Why not just RAG?

Anyone can wire an LLM to a vector store. What they can't do cheaply is the operating model: the structured, permissioned, self-improving memory of how the organization actually works. That's the layer Enterprise OS builds — and keeps building, passively, from the work your teams do inside it.

## License

Apache-2.0 (see [LICENSE](LICENSE)).
