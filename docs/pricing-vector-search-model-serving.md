# Pricing: Vector Search & Model Serving

Cost breakdown for the Databricks components that power the IEP recommendation engine — **Databricks Vector Search** (similarity retrieval at each recommendation phase) and **Databricks Model Serving** (hosting the recommendation endpoints).

All estimates assume **Azure US East 2** ($0.07/DBU) and **no GPU**.

> **Sources:** Model Serving estimates from the [Model Serving Cost Calculator (PCG)](https://docs.google.com/spreadsheets/d/1S2MH9BGWY921V20tEj-hHj6L0EhfjVLXYbJWR-XiUyA/edit?gid=1918366805#gid=1918366805). Vector Search estimates from the Databricks GenAI Calculator.

---

## Questions for Paul

We need the following from PCG to produce accurate cost estimates. These inputs feed directly into the calculator and endpoint sizing decisions.

### Model Serving Inputs

| # | Question | Why It Matters |
|:-:|----------|----------------|
| 1 | **How many educators will use the system concurrently?** (pilot vs full rollout) | Drives queries-per-second (QPS), which determines the workload size and monthly cost. |
| 2 | **What is the expected average QPS across all recommendation phases?** If unknown, how many IEP sessions per hour do you expect? | Core input to the cost calculator. Even a rough estimate (e.g., "10 educators, each making ~2 requests/min") is enough to derive QPS. |
| 3 | **What is the expected peak QPS?** Is there seasonality (e.g., IEP season surges)? | Determines the max concurrency needed and the recommended workload size. |
| 4 | **What are the uptime hours?** Is the system used only during school hours (e.g., 8am-4pm), or extended/24x7? | Endpoints cost DBUs during uptime. Scale-to-zero eliminates idle-hour costs but adds cold-start latency. |
| 5 | **Is cold-start latency acceptable?** (A few seconds on first request after idle period) | If yes, we enable scale-to-zero and save significantly on off-hours costs. If not, we keep the endpoint warm 24/7. |

### Vector Search Inputs

| # | Question | Why It Matters |
|:-:|----------|----------------|
| 6 | **How many total catalog items exist?** (strengths, needs, skills, goals combined) | Determines vector count and endpoint sizing. At expected volumes (~1M or fewer), Standard endpoints are the most cost-effective option ($201.60/mo per unit vs $921.60/mo for Storage-Optimized). |
| 7 | **How many students will be in the system?** (total student profiles with embeddings) | Additional vector volume on top of catalog items. |
| 8 | **Is sub-100ms query latency required for vector lookups?** | Standard endpoints deliver 20-50ms and are cheaper per unit ($0.28/hr vs $1.28/hr). Storage-Optimized (300-500ms) only becomes cost-effective at very large vector counts (5M+). Standard is recommended at expected volumes. |
| 9 | **How often will the catalog and student data be updated?** (daily, monthly, quarterly) | Determines pipeline type — TRIGGERED (cheaper, manual sync) vs CONTINUOUS (auto-sync, always-on cost). |

### General

| # | Question | Why It Matters |
|:-:|----------|----------------|
| 10 | **Will the recommendation engine be deployed as a single model or separate endpoints per phase?** | One endpoint is cheaper to operate than five. Depends on how the model is packaged. |
| 11 | **What embedding model should we use?** Any preference or domain-specific requirements? | Affects token costs, vector dimensions, and index sizing. Default recommendation is `databricks-gte-large-en`. |

---

## Cost Scenarios

The IEP system requires multiple endpoints working together. Below are rough sizing scenarios to illustrate the cost range. Actual costs depend on confirmed inputs from Paul (see questions above).

**Components covered:**

| Component | What It Serves | Pricing Model |
|-----------|---------------|---------------|
| Model Serving endpoint(s) | IEP recommendation API (5 phases) | DBU-based (concurrency x time x rate) |
| Vector Search endpoint | Similarity retrieval for strengths, needs, skills, goals | Endpoint type + pipeline type |
| Foundation Model API | Embedding generation for student profiles and catalog items | Pay-per-token |
| Lakeflow Jobs | Batch ingestion and retraining | Separate compute cost (not covered here) |

### Scenario A: Small District Pilot

| Parameter | Value | Rationale |
|-----------|-------|-----------|
| Concurrent educators | ~10 | Small district pilot |
| Avg QPS | 5-10 | Low-traffic, interactive usage |
| Peak QPS | 20-30 | Brief surges during IEP season |
| Latency | 0.1-0.5 sec | Depends on model complexity |
| Uptime | 8 hrs/day (school hours) | No overnight usage |
| Scale-to-Zero | Yes | Save costs outside school hours |
| Vector Search | Standard, TRIGGERED | Cost-optimized for pilot volume |
| Workload Size | S or M | Low concurrency |

**Estimated Model Serving:** At 10 avg QPS, 0.2s latency = 2 avg concurrency. With scale-to-zero and 8hr uptime at $0.07/DBU, expect **~$100/month** for serving (not latency sensitive) or **~$470/month** if latency sensitive (endpoint keeps minimum concurrency warm during idle hours).

### Scenario B: State-Level Production

| Parameter | Value | Rationale |
|-----------|-------|-----------|
| Concurrent educators | ~500+ | Multiple districts |
| Avg QPS | 100-250 | Sustained interactive usage |
| Peak QPS | 500+ | IEP season surges |
| Latency | 0.1 sec | Optimized models |
| Uptime | 12-16 hrs/day | Extended school + admin hours |
| Scale-to-Zero | No | Consistent traffic, avoid cold starts |
| Vector Search | Standard (reassess if vectors exceed ~5M) | Storage-Optimized only at very high volume |
| Workload Size | L or XL | Higher concurrency |

**Estimated Model Serving:** At 250 avg QPS, 0.1s latency = 25 avg concurrency. With L workload, 16hr uptime at $0.07/DBU, expect **~$1,000-1,500/month** for serving.

---

## 1. Databricks Model Serving

Model Serving hosts the IEP recommendation endpoints that serve strengths, needs, skills, and goal recommendations. Pricing is based on **DBU (Databricks Unit) consumption**, determined by concurrency, uptime, and workload size.

### 1.1 Workload Sizes

The workload size controls the concurrency range (number of simultaneous requests the endpoint can handle). Databricks auto-scales within this range.

| Workload Size | Min Concurrency | Max Concurrency |
|:-------------:|:---------------:|:---------------:|
| **S** | 4 | 4 |
| **M** | 8 | 16 |
| **L** | 16 | 64 |
| **XL** | 64 | 256 |
| **2XL** | 256 | 1,024 |

- **Min concurrency** is the baseline you pay for whenever the endpoint is running (unless scale-to-zero is enabled).
- **Max concurrency** caps the auto-scale ceiling.
- 1 concurrency unit = 1 DBU/hour.

### 1.2 How Cost is Calculated

The calculator uses three user inputs plus configuration choices:

| Input | Description |
|-------|-------------|
| **Avg QPS** | Average queries per second over the endpoint's uptime window |
| **Peak QPS** | Maximum burst QPS at any point |
| **Model Execution Latency** | Average time (seconds) to process one request |
| **Uptime** | Minutes per day the endpoint receives requests |
| **Scale-to-Zero** | Whether the endpoint drops to 0 concurrency when idle |

**Step-by-step:**

1. **Compute concurrency**
   - Avg Concurrency = Avg QPS x Latency
   - Peak Concurrency = Peak QPS x Latency

2. **Adjust concurrency** (Databricks provisions in multiples of 4)
   - Adjusted = CEILING(concurrency / 4) x 4

3. **Select workload size** — Recommended based on the smallest size whose max concurrency >= peak adjusted concurrency.

4. **Compute daily DBUs**
   - During uptime hours: MAX(Min Concurrency, Avg Concurrency) DBUs/hr
   - During idle hours (if not scale-to-zero): Min Concurrency DBUs/hr
   - **Base DBUs/day** = (Uptime Hours x Active Rate) + ((24 - Uptime Hours) x Idle Rate)

5. **Add surcharge** (scale-to-zero cold-start penalty)
   - If scale-to-zero enabled: FLOOR(Uptime Hours / 0.5) x 2 DBUs/day
   - If disabled: 0

6. **Monthly projection**
   - Expected DBUs/month = (Base + Surcharge) x 30
   - **Monthly Cost = DBUs/month x Regional Rate**

### 1.3 DBU Rate

| Region | Rate ($/DBU) |
|--------|:------------:|
| **Azure US East 2** | **$0.07** |

### 1.4 Example Estimate (from Calculator Defaults)

| Parameter | Value |
|-----------|-------|
| Avg QPS | 250 |
| Peak QPS | 500 |
| Model Execution Latency | 0.1 sec |
| Uptime | 480 min/day (8 hours) |
| Scale-to-Zero | Yes |
| Latency Sensitive | Yes |

**Results:**

| Metric | Value |
|--------|------:|
| Avg Concurrency | 25 |
| Peak Concurrency | 50 |
| Recommended Workload Size | **L** |
| Base DBUs/day | 456 |
| Surcharge DBUs/day | 32 |
| **Expected DBUs/month** | **14,640** |
| **Expected Cost/month** | **$1,024.80** |
| Min Cost/month (L floor) | $806.40 |
| Max Cost/month (L ceiling) | $3,225.60 |

### 1.5 Scale-to-Zero Considerations

| Feature | Impact |
|---------|--------|
| **Enabled** | Endpoint drops to 0 concurrency when idle — no DBU cost outside uptime. Adds a cold-start surcharge (~2 DBUs per 30-min uptime window). |
| **Disabled** | Endpoint holds Min Concurrency 24/7. No cold-start surcharge, but you pay for idle hours. |
| **Latency note** | Scale-to-zero and Small workload size may add cold-start latency. Use **M or larger** for latency-sensitive workloads. |

---

## 2. Databricks Vector Search

Vector Search powers similarity retrieval at each recommendation phase — finding historically similar students, strengths, needs, skills, and goals based on embedding proximity.

### 2.1 How Cost is Calculated

The Databricks GenAI Calculator uses four inputs:

| Input | Description |
|-------|-------------|
| **Vectors (number of rows)** | Total vectors to index |
| **Model / Model Dimensions** | Embedding model and its dimensionality |
| **Cloud and Region** | Determines hourly compute rate |
| **Storage Optimized** | Toggle between Standard (off) and Storage-Optimized (on) endpoints |

The calculator determines the number of **Vector Search Units** needed for the vector volume and dimensions, then computes hourly, monthly, and total cost including a one-time Delta Sync ingestion cost.

> **Note:** Embedding costs are not included in the Vector Search calculation. Embedding generation is priced separately through Batch Jobs / Foundation Model APIs.

### 2.2 Example Estimate (from Calculator)

| Parameter | Value |
|-----------|-------|
| Cloud / Region | Azure-US East 2 |
| Endpoint Type | Standard (Storage Optimized off) |
| Model | OSS (gte-large-en-v1.5) |
| Model Dimensions | 1,024 |
| Vectors | 1,000,000 |

**Results:**

| Metric | Value |
|--------|------:|
| Vector Search Units | 1 |
| Cost per hour | $0.28 |
| Cost per week | $47.04 |
| **Cost per month** | **$201.60** |
| Initial index build time | 145 min |
| Delta Sync ingestion cost (one-time) | $14.50 |
| **Total cost (month + ingestion)** | **$216.10** |

### 2.3 Endpoint Types and Pricing

Pricing is per **Vector Search Unit per hour**. The two endpoint types have very different unit rates, vector capacity per unit, and ingestion characteristics.

| | Standard | Storage-Optimized |
|---|---------|-------------------|
| **DBU Rate** | 4.00 DBU/hr per unit | 18.29 DBU/hr per unit |
| **Hourly Cost (Azure US East 2)** | **$0.28/hr** per unit | **$1.28/hr** per unit |
| **Monthly Cost (Azure US East 2)** | **$201.60/mo** per unit | **$921.60/mo** per unit |
| **Vector Capacity per Unit (768-dim)** | 2M vectors | 64M vectors |
| **Query Latency** | 20-50 ms | 300-500 ms |
| **Indexing Speed** | Slower | 20x faster |
| **Delta Sync Initial Ingest** | Slower, cheaper per run | Faster, cheaper per run |
| **Best For** | Smaller indexes, low-latency | Very large indexes (50M+) |

**Key trade-off:** Storage-Optimized costs ~4.6x more per unit per hour, but each unit holds 32x more vectors. This means:

- **For the IEP system at ~1M vectors:** Standard is the clear winner — 1 unit at **$201.60/month** vs 1 unit at **$921.60/month** for Storage-Optimized.
- **Storage-Optimized becomes cost-effective** only when vector counts grow large enough to require multiple Standard units (e.g., 5M+ vectors at 768-dim would need 3 Standard units at $604.80/mo vs 1 Storage-Optimized unit at $921.60/mo — break-even is around 4-5 Standard units).

**Recommendation for IEP system:** Use **Standard** endpoints. At the expected vector volumes (catalog items + student profiles), the index fits comfortably within a single Standard unit at a fraction of the Storage-Optimized cost. The 20-50ms latency is also a bonus for interactive teacher workflows.

### 2.4 Pipeline Types (Delta Sync)

The pipeline type controls how the vector index stays synchronized with the source Delta table.

| Pipeline Type | Behavior | Cost Impact |
|---------------|----------|-------------|
| **TRIGGERED** | Manual sync via API call | **Lower** — compute runs only when triggered |
| **CONTINUOUS** | Auto-syncs on every source table change | **Higher** — pipeline is always running |

**Recommendation for IEP system:** Use **TRIGGERED** pipelines. Student data and embeddings change on a batch cadence (monthly/quarterly retraining), not in real time. Trigger syncs after each retraining cycle.

### 2.5 Reindexing and Sync Costs

Delta Sync ingestion runs as a DLT pipeline at approximately **~$6.00/hr** of pipeline compute. The cost of each sync depends on the volume of data being processed.

**Initial index build (1M vectors, 1024-dim):** 145 min, **$14.50**

**Incremental sync (new data added to existing index):**

TRIGGERED Delta Sync processes only the **changes since the last sync** (new, updated, or deleted rows), not the full index.

| Data Change | Estimated Time | Estimated Cost |
|-------------|:--------------:|:--------------:|
| 10K new vectors (~1% of 1M) | ~1-2 min | ~$0.15 |
| 100K new vectors (~10% of 1M) | ~15 min | ~$1.50 |
| 500K new vectors (~50% of 1M) | ~70 min | ~$7.00 |
| Full reindex (1M vectors) | ~145 min | ~$14.50 |

Proportional estimates based on the initial build rate. Actual costs may vary.

**When is a full reindex required?**
- Changing the embedding model (e.g., switching from `bge-large-en-v1.5` to `gte-large-en-v1.5`)
- Changing vector dimensions
- Recreating the index on a different endpoint type

Routine data updates (new students, updated catalog items) are incremental and cost a small fraction of a full reindex.

### 2.6 Embedding Models and Dimensions

The Vector Search estimates above are scoped using OSS embedding models at 1,024 dimensions:

| Model | Dimensions | Max Tokens | Use Case |
|-------|:----------:|:----------:|----------|
| `gte-large-en-v1.5` | 1,024 | 8,192 | English text, high quality |
| `bge-large-en-v1.5` | 1,024 | 512 | English text, general purpose |

**Recommendation for IEP system:** Use `gte-large-en-v1.5` for its larger context window (8,192 tokens). IEP text descriptions (PLAAFP values, goal narratives) can be lengthy, and the larger window reduces the need for chunking.

> **Note:** Embedding costs are not included in the Vector Search pricing above and are not part of the Vector Search workload. Embedding generation will be separately calculated through Batch Jobs.

### 2.6 Cost Optimization Levers

| Lever | Savings | Trade-off |
|-------|---------|-----------|
| Standard endpoint (at &lt;5M vectors) | ~4.6x cheaper per unit than Storage-Optimized | Need more units at very large vector counts |
| OSS embedding models (1024-dim) | Fewer Vector Search Units vs higher-dim models | Standard choice for English text workloads |
| TRIGGERED pipeline | Eliminates continuous compute | Must manually sync after data updates |
| Limit `columns_to_sync` | Reduces storage and sync costs | Only synced columns available in query results |
| Share endpoints across indexes | One endpoint hosts multiple indexes | All indexes share the same endpoint type and capacity |

---

## 3. Cost Optimization Recommendations

### Model Serving

1. **Enable scale-to-zero** for pilot and low-traffic environments. The cold-start surcharge is small compared to 24/7 idle concurrency costs.
2. **Right-size the workload** — start with the smallest size that accommodates peak concurrency. The calculator auto-recommends this.
3. **Consolidate endpoints** — serve all 5 recommendation phases from a single endpoint if the model is packaged as one artifact, rather than 5 separate endpoints.

### Vector Search

1. **Use Standard endpoints** — at the expected vector volumes (~1M), Standard is significantly cheaper ($201.60/mo vs $921.60/mo per unit) and delivers better latency (20-50ms). Revisit Storage-Optimized only if vector counts grow past ~5M+.
2. **Use TRIGGERED pipeline sync** — batch retraining cadence aligns naturally with manual sync.
3. **Limit `columns_to_sync`** — only sync columns needed in query results (e.g., `id`, `category`, `description`), not raw embeddings or large text fields.
4. **Share endpoints across indexes** — multiple indexes (strengths, needs, skills, goals) can share one Vector Search endpoint.

---

## 4. Service Limits

Both Vector Search and Model Serving have workspace-level limits that affect sizing decisions. Full details: [Databricks resource limits](https://docs.databricks.com/aws/en/resources/limits).

### Vector Search Limits

| Resource | Limit |
|----------|------:|
| Endpoints per workspace | 100 |
| Indexes per endpoint | 50 |
| Max embedding dimensions | 4,096 |
| Columns per index | 50 |
| Delta Sync capacity (1024-dim) | ~160M vectors |
| Delta Sync capacity (768-dim) | ~320M vectors |
| Max query results (ANN) | 10,000 |
| Max query results (hybrid search) | 200 |
| Bulk upsert/delete request size | 10 MB |
| Max response size | 10 MB |

### Model Serving Limits

| Resource | Limit |
|----------|------:|
| Payload size | 16 MB |
| Provisioned concurrency | 200 per endpoint/model |
| Throughput target | 200 QPS |

---

## References

- [Model Serving Cost Calculator (PCG)](https://docs.google.com/spreadsheets/d/1S2MH9BGWY921V20tEj-hHj6L0EhfjVLXYbJWR-XiUyA/edit?gid=1918366805#gid=1918366805)
- [Databricks Model Serving Documentation](https://docs.databricks.com/machine-learning/model-serving/)
- [Databricks Vector Search Documentation](https://docs.databricks.com/generative-ai/vector-search/)
- [Databricks Vector Search Pricing](https://www.databricks.com/product/pricing/vector-search)
- [Databricks Pricing](https://www.databricks.com/product/pricing)
