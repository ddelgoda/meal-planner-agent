# Azure AI Search setup (DEC-50)

The dietitian's guidance (`Weekly_Food_Formula_v1.pdf`) is indexed in Azure AI Search, so the agent can ground its explanations in the guidance.

The agent reads the index through the Azure AI Search connector's read-only action **Search vectors with natural language**, added as the tool "Search dietitian guidance" (vector field `text_vector`, k = 3). Copilot Studio's Knowledge picker did not offer Azure AI Search in this layout. Embeddings use text-embedding-3-small in a Foundry project. Keys were used in this single-user dev tenant; production would use managed identity and Key Vault (DEC-50).

## Service

| Setting | Value |
|---|---|
| Service | `srch-mealplanner-1125` |
| Resource group | `rg-mealplanner-dev` |
| Region | Australia East |
| Pricing tier | Free (1 replica, 1 partition) |
| Created | 12 November 2026 |

![Service overview](../images/azure-search-01-overview.png)

## Pipeline

```
Azure Blob Storage (guidance container)
  -> guidance-datasource
  -> guidance-indexer (1/1 docs, 0 errors)
  -> guidance index (chunked + vectorised)
```

![Data source](../images/azure-search-03-data-source.png)
![Indexer](../images/azure-search-04-indexer.png)

## Index: `guidance`

The PDF is split into chunks, and each chunk is embedded as a 1536-dimension vector, so the index supports both keyword and vector (semantic) search.

| Field | Type | Purpose |
|---|---|---|
| `chunk_id` | String (key) | Unique ID per chunk |
| `parent_id` | String, filterable | Links chunks back to the source document |
| `chunk` | String, searchable | Chunk text |
| `title` | String, searchable | Source file name |
| `text_vector` | Collection(Single), 1536 dims | Embedding for vector search |

![Index fields](../images/azure-search-02-index-fields.png)

Search explorer showing a retrieved chunk from `Weekly_Food_Formula_v1.pdf`:

![Search explorer](../images/azure-search-05-search-explorer.png)

## Status

All Azure resources were deleted in December 2026 when the trial ended. The screenshots are the record of the setup.
