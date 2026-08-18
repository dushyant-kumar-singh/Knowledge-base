# Knowledge Fabric — PoC

Auto-updates a Confluence page from Unity Catalog metadata, pipeline code, and Databricks
Jobs/DLT run history, using an LLM (RAG over a Vector Search index) to write the prose.
Designed to run entirely inside **Databricks Free Edition**, publishing to a **Confluence
Free** site. See `ARCHITECTURE.md` for the full design and the reasoning behind these
choices.

## What's in here

```
ARCHITECTURE.md                    design doc
notebooks/                         Databricks notebooks, run in order 01 -> 05
  01_ingest_metadata.py
  02_change_detection_and_chunk.py
  03_embed_and_index.py
  04_generate_article.py
  05_publish_confluence.py
src/knowledge_fabric/              plain-Python logic, unit-tested, imported by the notebooks
  entity_doc.py, change_detection.py, chunking.py, prompting.py
  sources/                         normalizers for Git, Unity Catalog, Jobs
  publishers/                      Confluence publisher (pluggable interface)
config/settings.example.json       copy to config/settings.json and fill in your values
workflows/knowledge_fabric_job.json  Databricks Workflow definition (import via CLI or UI)
tests/                             pytest unit tests for everything that doesn't need Spark
```

## One-time setup

### 1. Databricks Free Edition workspace
1. Sign up at databricks.com if you haven't already (Free Edition is self-serve).
2. Add this repo as a Databricks Repo (Workspace ➔ Repos ➔ Add Repo), or upload the
   `notebooks/` and `src/` folders directly.
3. Create the config file: copy `config/settings.example.json` to `config/settings.json`
   and fill in your catalog name, schema allowlist, repo path, and job ids.
4. Confirm Vector Search is enabled for your workspace (Free Edition includes one AI Search
   endpoint, limited to one search unit — plenty for this PoC). If your workspace doesn't
   have an embedding endpoint available, notebook 03 automatically falls back to a local
   `sentence-transformers` model, no extra setup needed.
5. Create a secret scope for the Confluence credentials (needed because notebooks read them
   via `dbutils.secrets.get`):
   ```
   databricks secrets create-scope knowledge_fabric
   databricks secrets put-secret knowledge_fabric confluence_email
   databricks secrets put-secret knowledge_fabric confluence_api_token
   ```

### 2. Confluence Free site
1. Create a free Confluence Cloud site at atlassian.com (Free plan: up to 10 users,
   unlimited pages/spaces, 2 GB storage — no credit card required).
2. Create a space for this project and note its **space key** (shown in space settings) —
   put it in `config/settings.json` under `confluence.space_key`.
3. Generate an API token at https://id.atlassian.com/manage-profile/security/api-tokens and
   store it (with your Atlassian account email) in the `knowledge_fabric` secret scope above.
   REST API access works on the Free plan — it's an account-level capability, not
   plan-gated.
4. Set `confluence.base_url` in the config to `https://YOUR-SITE.atlassian.net/wiki`.

> Alternative target: **Azure DevOps Wiki**. The free tier gives the first 5 users a Basic
> license (includes wiki read/write + the Wiki REST API) and unlimited private Git repos.
> The publisher layer (`src/knowledge_fabric/publishers/`) is built behind an abstract
> `KnowledgeBasePublisher` interface specifically so you can add an
> `AzureDevOpsWikiPublisher` later without touching notebooks 01-04.

### 3. Import and schedule the Workflow
1. Edit `workflows/knowledge_fabric_job.json`: replace every
   `/Workspace/Repos/you@example.com/knowledge-fabric` path and the notification email with
   your own.
2. Import it: `databricks jobs create --json @workflows/knowledge_fabric_job.json`
   (or paste the JSON into Workflows ➔ Create Job ➔ Edit as JSON in the UI).
3. Run it once manually to seed the state tables, then let the 30-minute schedule take over.

## Running the tests

```
pip install -r requirements.txt
PYTHONPATH=src pytest tests/ -v
```

These cover change detection, chunking, source normalization, prompt building, and the
Confluence publisher's create/update logic — all with no Spark cluster or live Confluence
site required (HTTP calls are mocked).

## Extending

- **More sources**: add a normalizer under `src/knowledge_fabric/sources/` that returns
  `EntityDoc`s; nothing downstream needs to change.
- **Human review before publish**: insert a step between notebook 04 and 05 that posts
  generated sections to a review location (a draft Confluence page, a Slack message) instead
  of publishing directly.
- **True event-driven triggers**: once you're off Free Edition, replace the schedule with
  a Databricks Apps webhook receiver wired to your Git provider + job/DLT run-completion
  webhooks, and trigger the Workflow via the Jobs API instead of polling.
