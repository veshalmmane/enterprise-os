# Enterprise OS — MVP Scope & Starter Fact Model (v0.1)

Companion to [DESIGN.md](DESIGN.md). DESIGN.md says *why* and *what*; this document says *exactly what v1 builds* and *the shape of the memory it builds*.

---

## 1. The MVP in one sentence

One business unit connects its Microsoft 365 sources; Enterprise OS runs one setup pass and produces a cited, permission-respecting, self-updating memory of that unit — and a chat that answers from it with sources.

**Success test:** a team member asks "Who owns the onboarding process for Product X, and which systems does it touch?" and gets a correct, cited answer in seconds — where last week that answer took three meetings.

## 2. In scope (v1)

| Area | v1 commitment |
|---|---|
| Connectors | SharePoint / OneDrive, Outlook, Teams — via Microsoft Graph |
| Setup pass | Full crawl of one business unit's connected sources → entities, facts, relations |
| Brain | PostgreSQL + pgvector single store (see §4) |
| Fact model | The starter model in §5 — fixed for v1, extensible later |
| Chat | Q&A over the memory; every answer carries citations; source permissions enforced per user |
| Updates | Scheduled delta sync; fact supersession; a human dispute/correction queue |
| Process suggestions | v1 simple form: recurring multi-step patterns detected across sources, proposed as draft processes for a human to accept/edit/reject |
| Deployment | One Docker Compose stack; 2–4 cores, 8 GB RAM; any OpenAI-compatible LLM (hosted or local) |

## 3. Out of scope (v1)

- Non-Microsoft connectors (Google Workspace, Slack, Salesforce) — v1.1+
- Multi-unit / multi-tenant deployments
- Write-back actions into source systems (the memory reads and suggests; it does not act)
- Tacit-knowledge interviews or any active knowledge extraction from people (against the design principles — see DESIGN.md)
- Graph database, community summaries, opinion layers — deferred with named triggers (§9)

## 4. The brain engine

One **PostgreSQL 16+ container with pgvector** is the only system of record. Everything else is a projection or a worker.

### 4.1 Tables

- **`sources`** — one row per connected source item (document, email, message thread). Content-hashed; a changed source creates a new version, never an overwrite.
- **`source_spans`** — the exact passage a fact was extracted from (source id + location + text). Facts cite spans, not just documents.
- **`events`** — append-only log: `source_ingested`, `fact_asserted`, `fact_superseded`, `fact_retracted`, `human_correction`, `entity_merged`. Updates and deletes on this table are disabled. The log is the audit trail and the replay mechanism.
- **`entities`** — `id`, `type` (§5), canonical name, aliases, `merged_into_id`. Merges are events; nothing is hard-deleted.
- **`facts`** — bitemporal, slowly-changing (SCD-2):
  `subject_id`, `predicate`, `object_id` *or* `object_value`,
  `valid_from`, `valid_to` (when it was true in the world),
  `recorded_from`, `recorded_to` (when the system believed it),
  `is_current`, `superseded_by`,
  `confidence` (0–1), `status` (`asserted` / `corroborated` / `disputed` / `retracted`),
  `source_span_id` **NOT NULL** — *no citation, no fact*,
  `extractor_model`, `extractor_prompt_version`.

### 4.2 How a fact changes

A new extraction is compared against the current facts for the same subject+predicate. One of four outcomes:

- **ADD** — no equivalent fact exists → insert.
- **NOOP** — same fact, new source → optionally raise confidence / add corroboration.
- **SUPERSEDE** — the fact changed → close the old row (`valid_to`, `recorded_to`, `superseded_by` → new row), insert the new row. History is preserved; "what did we believe in March?" stays answerable.
- **DISPUTE** — sources conflict and neither clearly wins → both stay, status `disputed`, and the item enters the human review queue. The system never silently picks a winner.

This borrows the invalidation semantics of temporal knowledge graphs (facts are invalidated, never deleted) and the atomic, cited fact unit popularised by BrightKB — adapted here into a store that *can* be corrected and superseded, which BrightKB's read-only model cannot.

### 4.3 Retrieval

Hybrid search in the same database: pgvector (semantic) + Postgres full-text (keyword), merged with reciprocal-rank fusion, always filtered to `is_current` facts valid at query time. Relations are ordinary rows — 1–2 hop questions are joins / recursive CTEs, no graph server needed at v1 scale.

Agents and the chat UI reach the brain only through tools, never raw SQL:

- `get_entity(id)` · `get_facts(entity, as_of?)` · `search_facts(query)` · `get_provenance(fact_id)` · `list_disputes()`

### 4.4 The Markdown projection

For every entity, the system **generates** one Markdown file of cited fact bullets, kept in a git repository. This is the human face of the memory: readable, diffable, reviewable in a pull request. Humans correct facts by editing these files; edits re-enter the brain as `human_correction` events — they never write to the database directly. Markdown is the interface, never the system of record.

### 4.5 Supporting pieces

- One ingest/extraction worker (single writer; extraction is model-agnostic).
- Raw source files on local filesystem/object storage; the database stores hashes and spans.
- DuckDB may attach read-only over exported Parquet for analytics. It is never a writer.

## 5. The starter fact model

The differentiator: deployments do not start from a blank schema. This starter model ships with the product; the setup pass *populates* it by reverse-engineering the unit's own systems, and teams customise from ~80%, not 0%.

### 5.1 Entity types (v1)

| Type | Examples | Notes |
|---|---|---|
| `organization` | the company | root entity, one per deployment |
| `business_unit` | a department / team | the MVP deploys per unit |
| `person` | an employee | identity resolved from the directory + signatures + mentions |
| `role` | "Support Lead" | distinct from person: roles persist, people rotate |
| `application` | Salesforce, an internal tool | incl. owner, purpose, who uses it |
| `product` | a sold product | from catalogues, decks, price lists |
| `service` | an offered service | incl. what it includes/excludes |
| `customer` | an account | from CRM exports, contracts, email domains |
| `opportunity` | a pipeline item | stage, value, owner — always time-stamped facts |
| `process` | onboarding, escalation | steps and owners; also the target of suggestions |

### 5.2 Core predicates (v1)

`reports_to` · `holds_role` · `member_of` · `owns` (accountability) · `uses_application` · `depends_on` · `part_of` · `offers` (unit → product/service) · `serves_customer` · `has_stage` (opportunity) · `responsible_for` (process/step) · `succeeded_by` · `located_in` · `alias_of`

Free-text predicates are forbidden in v1: an extractor that cannot map a relation to the catalogue emits the fact as an unstructured attribute note instead. A controlled vocabulary is what keeps the memory queryable.

### 5.3 Fact statement rules

1. **Atomic** — one fact per row, expressible as one sentence.
2. **Cited** — `source_span_id` is mandatory.
3. **Timed** — every fact carries validity; undated facts get the source's date as `valid_from` and low confidence.
4. **Confidenced** — directory/structured sources start high; single email mentions start low; corroboration raises, disputes lower.
5. **Owned** — every entity should end the setup pass with at least one `owns`/`responsible_for` relation or be flagged into the review queue as an orphan.

### 5.4 Worked example

> Source: a Teams message, 2026-11-03 — "Priya is taking over vendor onboarding from Tom next month."
>
> Facts asserted: `Priya — holds_role → Vendor Onboarding Lead (valid_from 2026-12-01)`;
> the existing `Tom — holds_role → Vendor Onboarding Lead` is **superseded** with `valid_to 2026-11-30`.
> Both rows cite the message span. Asking "who leads vendor onboarding?" in November answers Tom; in December, Priya; asking "who did we think led it, back in October?" still answers Tom — with the citation trail intact.

## 6. The setup pass

1. **Connect & inventory** — enumerate sources; record permissions per item (the memory inherits them; see §7).
2. **Identity resolution** — build the person/role skeleton from the directory first; everything else attaches to it.
3. **Extraction** — per source: entities, facts, relations, each with span citations and confidence.
4. **Reconciliation** — dedup and the ADD / SUPERSEDE / DISPUTE / NOOP pass (§4.2); entity merges proposed, not silently applied, above a similarity threshold.
5. **Review queue** — disputes, orphans, and low-confidence high-impact facts (ownership, customer, pipeline) presented for one human pass.
6. **Projection** — Markdown files generated; the unit's memory is now browsable before chat is even switched on.

## 7. Permissions

The memory inherits source permissions: a user querying chat only retrieves facts whose source spans they could open in the source system. Permission sync is a core, free feature of the open-source edition — this is the exact capability incumbents paywall, and it is non-negotiable in v1.

## 8. Keeping it current

- Delta sync per connector (Graph change notifications / delta queries) on a schedule; changed sources re-extract and reconcile through §4.2.
- Facts carry status, so staleness is visible, not silent: a fact whose source was deleted is retracted by event, not erased.
- v1 learning is **corrections-only**: the passive-learning loop (learning from how teams use the memory) ships as instrumentation first — every chat answer logs which facts were used — so v2 can learn from real usage data rather than assumptions.

## 9. Deferred to v2 (with triggers)

| Deferred item | Bring it in when… |
|---|---|
| Graph projection (e.g. Graphiti) | questions regularly need 3+ hop traversal or community-level answers |
| Global/community summaries (GraphRAG-style) | "summarise everything about X" dominates usage |
| Dedicated vector store | embeddings pass ~5–10M or latency targets are missed |
| Opinion/judgement layer | users ask evaluative questions the fact layer can't answer |
| Multi-unit tenancy, streaming CDC | second business unit onboards |

## 10. Milestones

- **M1 — Brain skeleton.** Schema (§4.1), event log, fact lifecycle (§4.2), Markdown projection. Proven on synthetic data.
- **M2 — Setup pass.** Graph connectors + pipeline (§6) against a synthetic demo tenant.
- **M3 — Chat.** Tool-based retrieval (§4.3), citations, permission filtering (§7).
- **M4 — Currency.** Delta sync, dispute queue UI, process suggestions v1.

**The synthetic demo company comes first (M1–M2):** an invented firm with documents, emails, and an org chart, so the whole pipeline can be judged end-to-end without anyone's real enterprise data.
