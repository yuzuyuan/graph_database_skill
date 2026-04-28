# MCP Server Configuration for Literature Collection

## ArXiv MCP (Preprints & Latest Research)

**Repository:** https://github.com/blazickjp/arxiv-mcp-server

### Configuration

```json
{
  "mcpServers": {
    "arxiv": {
      "command": "uvx",
      "args": ["arxiv-mcp-server"],
      "env": {
        "ARXIV_STORAGE_PATH": "~/.arxiv-mcp-server/papers"
      }
    }
  }
}
```

### Available Tools

| Tool | Purpose |
|------|---------|
| `search_papers` | Search by keywords with date range and category filters |
| `download_paper` | Download paper by arXiv ID |
| `list_papers` | List all downloaded papers |
| `read_paper` | Read downloaded paper content |

### Search Strategy

```
Query: "[topic] AND (graph database OR graph processing OR graph neural network)"
Categories: cs.DB, cs.DC, cs.LG, cs.DS
Date: Last 2-3 years for recent methods
Max results: 50-100 per query
```

### Example Queries

- `"graph database query optimization"` (cs.DB, cs.DC)
- `"distributed graph processing partitioning"` (cs.DC, cs.DB)
- `"graph neural network scalability"` (cs.LG, cs.DB)
- `"SPARQL query optimization"` (cs.DB)
- `"GQL standard graph query language"` (cs.DB)
- `"graph traversal algorithms benchmark"` (cs.DS, cs.DB)

---

## Semantic Scholar MCP (Broad Academic Coverage)

**Repository:** https://github.com/AKSW/semanticscholar-mcp

Access 200+ million academic papers across all fields.

### Configuration

```json
{
  "mcpServers": {
    "semanticscholar": {
      "command": "uvx",
      "args": ["semanticscholar-mcp@latest"]
    }
  }
}
```

### Search Tips

- Use field of study filter: "Computer Science"
- Combine with venue filters (SIGMOD, VLDB, ICDE, PODS)
- Filter by year for recent literature

### Example Queries

- `"graph database" AND ("query optimization" OR "indexing")`
- `"distributed graph processing" AND ("partitioning" OR "sharding")`
- `"graph neural network" AND ("scalability" OR "inductive")`

---

## Zotero Integration

Access local Zotero database via API or Zotero-MCP.

### Direct API Access

```bash
# List collections
curl -s "http://localhost:23119/api/users/[USER_ID]/collections"

# Get items from collection
curl -s "http://localhost:23119/api/users/[USER_ID]/collections/[KEY]/items"
```

### Zotero-MCP (Recommended)

**Repository:** https://github.com/54yyyu/zotero-mcp

Provides structured access to:
- `zotero_search_items` - Search by keywords
- `zotero_get_item_fulltext` - Get full paper text
- `zotero_get_annotations` - Get user highlights/notes

### Extractable Fields

- title, abstractNote, date
- creators, publicationTitle
- DOI, tags, collections

---

## Source Selection Guide

| Source | Best For | Strengths |
|--------|----------|-----------|
| **ArXiv** | Latest graph algorithms, GNN, distributed systems | Preprints, fast access, CS focus |
| **Semantic Scholar** | Broad coverage, citation analysis | 200M+ papers, citation graph, recommendations |
| **ACM DL** | Peer-reviewed DB/systems papers (SIGMOD, VLDB) | Curated, top-venue proceedings |
| **IEEE Xplore** | Distributed computing, networks | IEEE conferences and journals |
| **DBLP** | Comprehensive CS bibliography | Author/venue indexing, citation links |
| **Zotero** | Organized collections, existing library | Local management, annotations |
