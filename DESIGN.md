# Enterprise OS — Design Document (v0.1)

**Author:** Veshal Mane · **Date:** December 20, 2026 · **Status:** Draft for review

---

## 1. The problem

Every enterprise — large or small-to-medium — runs on knowledge that is scattered across disconnected systems: SharePoint, Outlook, Teams, file shares, CRMs, wikis, ticketing tools, and the heads of the people who work there. Each new AI initiative starts from zero: a team wires an LLM to a vector store over whatever documents it can reach, then spends months building and fine-tuning before anything is useful. The knowledge work gets rebuilt, badly, by every team, in every company.

Meanwhile the commercial answers are per-seat SaaS products (Glean, Microsoft 365 Copilot, Atlassian Rovo) that cannot be self-hosted, price out smaller organizations, and still mostly retrieve document chunks rather than understanding the organization.

## 2. The product

An **open-source, free, self-hosted platform** that an organization deploys inside its own environment:

1. **Plug in** the sources the organization already uses (SharePoint, OneDrive, Outlook, Teams, and more over time).
2. An **initial setup pass** reads those sources and builds a persistent **enterprise memory** — not a pile of document chunks, but a structured, queryable model of the organization: its applications and architecture, products, services, customers and pipeline, processes, teams, and who owns what.
3. Teams then **build on the memory** — chat, reporting, process-specific agents and harnesses — starting from a ready-made operating model instead of a blank canvas, adding only their own customization.

This is, in effect, an **AI operating model for the organization**, packaged so a team starts at ~80% instead of 0%.

## 3. Design principles (non-negotiable)

1. **Trust is built over time, never extracted.** The system never asks experts to hand over their knowledge in interviews or capture sessions. It starts from what is already documented and earns deeper access by being useful. (See §7 — the incentive problem.)
2. **80–90% correct is enough to ship.** A memory that is right most of the time, with every fact cited to its source and correctable by the people it describes, delivers most of the value. Perfection is not the gate; usefulness is.
3. **Permissions are inherited, not reinvented.** A user only ever sees what they were allowed to see in the source system. Permission sync is a core, free feature — not a paid tier. This is precisely what the closest open-source competitors paywall.
4. **Model-agnostic.** The platform works with whatever LLM the organization already runs — hosted APIs or local open-weight models. No lock-in.
5. **The organization owns its memory.** Self-hosted, data stays in the customer's boundary, exportable in open formats.

## 4. Adoption paths

- **Central rollout:** an enterprise AI/IT team deploys it for the whole organization.
- **Land-and-expand:** a single business unit that feels the pain deploys it for its own sources, proves value, and the deployment grows. The setup pass must therefore work scoped to one unit's sources, not only at whole-company scale.

## 5. Architecture sketch

| Layer | Responsibility |
|---|---|
| **Connectors** | Read sources via their native APIs (Microsoft Graph first: SharePoint, OneDrive, Outlook, Teams). Capture content *and* ACLs together — never one without the other. |
| **Setup pass ("Day One build")** | One-time deep ingestion: parse, extract entities and relations, resolve duplicates, and distil sources into the memory. Also generates *process suggestions* — inferred workflows the organization can accept, edit, or reject. |
| **Enterprise memory** | A typed knowledge graph + vector index. Entity types in v1: Organization/Unit, Person/Role, Application/System, Product, Service, Customer, Pipeline stage, Process, Document (as evidence). Every fact carries a citation to its source and a confidence score. |
| **Permissions layer** | Source ACLs stored with every fact/chunk; enforced at query time (pre-retrieval filtering, not post-filtering). Syncs on the same cadence as content. Deletions in the source propagate to the memory. |
| **Passive learning loop** | As teams work in the platform (chats, agents, reports), the memory observes the *work products and decisions* — new facts, corrections, exceptions — and proposes updates. Everything learned is visible and correctable; nothing is silently absorbed. |
| **Agent/harness layer** | Teams build scoped agents and workflows over subgraphs of the memory (e.g., one unit's processes), with the unit's permissions applying to the agent too. |

## 6. The starter layer (the differentiator)

Most of the value must exist on day one, before any customization:

- **A standard organizational fact model** — the entities and relations every enterprise needs (org structure, products, services, customers, pipeline, systems, owners) shipped as a ready-made schema, so the setup pass fills in a known shape instead of inventing one per company.
- **Reverse-engineering, not blank forms:** the setup pass infers the operating model from existing systems and documents and presents it for confirmation — people correct a draft, which is easy, instead of authoring from scratch, which never happens.
- **Process suggestions:** inferred processes with their evidence, ready for teams to adopt and refine.

## 7. The incentive problem — and the answer

Sugarwork (see §8) is built on facilitated interviews that extract tacit knowledge from experts. The flaw, observed from inside a large enterprise: **people protect tacit knowledge because it is their perceived value and job security.** Asking an expert to record what only they know — so an AI can reuse it — reads as making themselves dispensable. Framing it as "participation" does not change the act.

This platform takes the opposite route:

- **No extraction moment.** Nothing is ever asked of experts directly.
- **Start at 20–30%.** The documented layer (systems, documents, tickets, chats) is enough to be genuinely useful, and taking it threatens no one.
- **Grow by use.** The tacit layer accumulates gradually as a byproduct of work done inside the platform — decisions, exception handling, corrections — the same way expertise itself accumulates.
- **Transparency as the trust mechanism.** What the system has learned is visible, cited, and correctable by the people it learned from. Verification replaces vulnerability: an expert who can fix the record is a steward, not a donor.

## 8. Reference case: Sugarwork

Sugarwork (sugarwork.com; founder Vanessa Liu, ex-McKinsey / SAP.iO; founded 2022; acquired by Decidr, completed Jan 2026) validates the pain: ~80% of enterprise knowledge is tacit, and AI pilots fail for lack of operational context. It captures that knowledge through facilitated, recorded conversations into cited knowledge graphs of processes, people, and positions — sold as SaaS + services at ~$50–100k/yr.

**Borrow:** every fact cited to its source; the processes/people/positions graph shape; land with a fast, legible first win.
**Deliberately differ:** automated connectors instead of interviews; free and open-source instead of $50k+ productized consulting; gradual passive learning instead of up-front extraction; self-hosted with free permission inheritance.

## 9. Landscape (summary, Dec 2026 research)

- **Onyx** (~34k GitHub stars, 56 connectors incl. Microsoft 365) is the closest open-source project — but permission sync lives in its paid enterprise edition. **PipesHub** repeats the pattern.
- **Graph/memory engines** (Cognee, Microsoft GraphRAG, Graphiti) build entity memory but ship no enterprise connectors, no permissions, and no end-user product. GraphRAG is effectively maintenance-mode and expensive to index with.
- **Backstage** (CNCF) has the mature org-entity model (systems, owners, dependencies) but is hand-maintained YAML, dev-infra only, no AI extraction.
- **Incumbents** (Glean, Copilot, Rovo, Dust) are per-seat SaaS, none self-hostable; Copilot's known failure mode is *oversharing* from messy legacy SharePoint permissions — the failure this design is built to avoid.
- **White space:** free ACL inheritance + an auto-built structured operating-model memory + team agents scoped to it. That combination does not exist today.

## 10. MVP scope (proposed)

- Connectors: SharePoint/OneDrive, Outlook, Teams (Microsoft Graph).
- Setup pass over one business unit's sources; v1 entity schema (§6).
- Query/chat over the memory with citations and permission enforcement.
- Process suggestions v1 (inferred, human-confirmed).
- Passive learning: corrections and confirmed suggestions only (no silent absorption) in v1.

## 11. Roadmap beyond MVP

More connectors (Google Workspace, Slack, Confluence, Jira, file shares/SMB), richer process inference, agent marketplace of community harnesses, local-model optimizations (e.g., Muse Glimmer-class open-weight models), and a public demo deployment with synthetic company data.

## 12. Open questions

- Project name and GitHub organization.
- License choice (Apache-2.0 vs MIT) — Apache-2.0 recommended for patent grant.
- Graph store choice (property graph vs RDF) and vector store defaults.
- How much of the passive learning loop is safe to automate in v1 vs v2.
- Governance: who in an adopting organization can see/correct inferred facts about a unit.

---

*Next step on approval: name + public GitHub repo with this document as the founding design doc, then MVP scoping (§10) as the first milestone.*
