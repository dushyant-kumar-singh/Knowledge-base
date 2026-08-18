# Knowledge Fabric — Architecture (PoC on Databricks Free Edition)

## Goal

Keep a knowledge base page (Confluence, or later Azure DevOps Wiki) automatically in sync
with the real state of a data platform: pipeline code, table/column metadata, and job run
health — using an LLM to turn raw metadata + code diffs into readable documentation, and a
vector index so the LLM only has to reason about what actually changed.

## Constraints that shaped the design

- **Databricks Free Edition**: serverless-only compute, one workspace/metastore, max 5
  concurrent job tasks, one Delta Live Tables pipeline per pipeline type, one Vector Search
  endpoint limited to one search unit, Foundation Model APIs available pay-per-token but with
  no provisioned throughput, no account-level APIs, no inbound network endpoints (so no
  webhooks — everything has to be *pulled* on a schedule, not pushed to us).
  Source: https://docs.databricks.com/aws/en/getting-started/free-edition-limitations
- **Confluence Free plan**: up to 10 users, unlimited pages/spaces, 2 GB storage, REST API
  works with API tokens (API access is an account-level capability in Atlassian Cloud, not
  gated by plan tier). Good fit for a solo learning project.
  Source: https://www.eesel.ai/blog/confluence-pricing
- **Azure DevOps Free tier** (kept as a documented alternative, not built in this pass):
  first 5 users free on the Basic plan, which includes wiki read/write and the Wiki REST API;
  Azure Repos gives unlimited private git repos free.
  Source: https://azure.microsoft.com/en-us/pricing/details/devops/azure-devops-services/

Because Free Edition can't receive webhooks, the pipeline is **poll-based**: a scheduled
Databricks Job runs every N minutes, asks three sources "what changed since last time", and
only touches the LLM/vector index/Confluence for entities that actually changed.

## Components

1. **Ingest** (`01_ingest_metadata.py`) — pulls three kinds of "entity docs" into a common
   shape: `{entity_id, kind, source, content, raw}`.
   - *Code*: files under a Databricks Git folder (Repo), read straight off disk.
   - *Data/metadata*: Unity Catalog `information_schema` (tables, columns, comments, tags).
   - *Pipeline runs*: Jobs API / `system.lakeflow` tables for DLT and job run status, duration,
     failure reason.

2. **Change detection** (`change_detection.py`, pure Python, unit-tested) — hashes each
   entity doc's content, compares against a small Delta table of last-seen hashes, and
   returns which entities are new / changed / removed. This is what keeps cost near-zero:
   only diffed entities get re-embedded and re-summarized.

3. **Chunk + embed + index** (`03_chunk_and_embed.py`) — chunks changed entity docs,
   embeds them with a Databricks Foundation Model API embedding endpoint (falls back to a
   local `sentence-transformers` model if no embedding endpoint is available), and upserts
   into one Databricks Vector Search index (sized to fit the Free Edition's single search
   unit — a few thousand chunks is a realistic ceiling for the PoC).

4. **Article generation** (`05_generate_article.py`) — for each changed entity, retrieves its
   own + neighboring chunks from the vector index and asks a Databricks-served foundation
   model (e.g. a Llama 3.x instruct model via Foundation Model APIs) to produce/update one
   markdown section per entity, using a fixed prompt template that asks for factual,
   citation-grounded updates rather than free invention.

5. **Publish** (`confluence_publisher.py`, unit-tested) — takes the generated markdown
   sections and creates the Confluence page if it doesn't exist, or fetches the current
   version and updates it (Confluence Cloud requires incrementing the page version number on
   every update). Built behind a small `KnowledgeBasePublisher` interface so an Azure DevOps
   Wiki publisher can be dropped in later without touching the rest of the pipeline.

6. **Orchestration** (`workflows/knowledge_fabric_job.json`) — a Databricks Workflow that
   chains the five notebooks/tasks on a schedule (e.g. every 30 minutes), respecting the
   5-concurrent-task ceiling.

```
        ┌─────────────┐   ┌──────────────┐   ┌────────────────────┐
 Git ──▶│             │   │              │   │                    │
 UC  ──▶│  01 Ingest  │──▶│ 02 Change    │──▶│ 03 Chunk + Embed   │
 Jobs──▶│             │   │   Detection  │   │   + Vector Search  │
        └─────────────┘   └──────────────┘   └─────────┬──────────┘
                                                         │ changed entities only
                                                         ▼
                                              ┌────────────────────┐
                                              │ 04 LLM Article Gen │
                                              └─────────┬──────────┘
                                                         ▼
                                              ┌────────────────────┐
                                              │ 05 Publish to      │
                                              │    Confluence      │
                                              └────────────────────┘
```

## What's a PoC simplification vs. production-ready

- Polling instead of true event-driven triggers (no inbound endpoints on Free Edition;
  production would use Databricks Apps or an external light webhook receiver + Git provider
  webhooks).
- One Confluence page per "domain" rather than a fully modeled page-per-table hierarchy — easy
  to extend once the shape is proven out.
- No human-in-the-loop review step before publishing — worth adding before pointing this at a
  real team wiki (e.g. publish as a draft/labelled page first).
- Secrets (Confluence API token, workspace tokens) are read from Databricks secret scopes —
  the PoC code assumes the scope exists but does not provision it (Free Edition secret scope
  setup is a one-time manual step, documented in README).
