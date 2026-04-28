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

## Semantic Scholar MCP (Primary Academic Gateway)

**Repository:** https://github.com/xbghc/semanticscholar-mcp

Semantic Scholar indexes 200+ million academic papers and serves as the **primary gateway** to peer-reviewed literature from ACM DL, IEEE Xplore, DBLP, and other major CS venues. It provides a stable, programmatic API — avoiding the rate-limiting, paywalls, and crawling issues inherent in direct `WebSearch`/`WebFetch` access to publisher sites.

### Configuration

```json
{
  "mcpServers": {
    "semanticscholar": {
      "command": "npx",
      "args": ["-y", "@xbghc/semanticscholar-mcp"],
      "env": {
        "SEMANTIC_SCHOLAR_API_KEY": "your-api-key"
      }
    }
  }
}
```

### Available Tools

| Tool | Purpose |
|------|---------|
| `mcp__semanticscholar__search_papers` | Search 200M+ papers by keywords, venue, year, field of study |
| `mcp__semanticscholar__get_paper_details` | Get abstract, authors, venue, year, citation count for a paper |
| `mcp__semanticscholar__get_paper_citations` | Trace forward citation chains from a seminal paper |
| `mcp__semanticscholar__get_paper_references` | Trace backward reference chains from a paper |

### Search Strategy (for peer-reviewed CS literature)

1. Use `search_papers` with **venue filters** (SIGMOD, VLDB, ICDE, PODS, KDD, NeurIPS, OSDI, etc.)
2. Use **field of study filter**: "Computer Science"
3. Use `get_paper_citations` to trace citation chains **forward** from seminal papers to find recent follow-up work
4. Use `get_paper_references` to trace **backward** to find foundational literature
5. Use `get_paper_details` to extract structured metadata (abstract, authors, venue, year)

### Example Queries

```
# Core graph database topics
- "graph database" AND ("query optimization" OR "indexing")
  → Venue filter: SIGMOD, VLDB, ICDE

# Distributed graph processing
- "distributed graph processing" AND ("partitioning" OR "sharding" OR "consistency")
  → Venue filter: OSDI, SOSP, EuroSys, ICDE

# Graph neural networks in DB contexts
- "graph neural network" AND ("scalability" OR "inductive" OR "query optimization")
  → Field of study: Computer Science

# GQL standard and query languages
- "GQL" AND ("standard" OR "graph query language")
  → Venue filter: SIGMOD Record, PVLDB

# Benchmarking and performance
- "graph database" AND ("benchmark" OR "performance evaluation" OR "LDBC")
```

### Coverage

Semantic Scholar covers the following key venues comprehensively:
- **Database systems**: SIGMOD, VLDB/PVLDB, ICDE, EDBT, PODS, ICDT, CIDR
- **Data mining / ML**: KDD, WWW, NeurIPS, ICML, ICLR, AAAI
- **Distributed systems**: OSDI, SOSP, EuroSys, ATC, SoCC
- **General CS**: CACM, ACM Computing Surveys, ACM TODS, IEEE TKDE, VLDB Journal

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

## GitHub MCP (Open-Source Ecosystem & Engineering Data)

**Repository:** https://github.com/github/github-mcp-server

Collect engineering data on open-source and commercial graph database systems — license type, community activity, architecture documentation, and benchmark setups.

### Configuration

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "your-github-token"
      }
    }
  }
}
```

### Available Tools

| Tool | Purpose |
|------|---------|
| `mcp__github__search_repositories` | Discover graph database systems by keyword, topic, language, stars |
| `mcp__github__get_repository` | Get license, stars, last commit, contributors, description for a repo |
| `mcp__github__get_file_contents` | Read README, ARCHITECTURE.md, design docs, benchmark configs |

### Search Strategy

1. Use `search_repositories` with topic keywords (`graph-database`, `graph-processing`, `graph-neural-network`) to discover systems
2. For each system, use `get_repository` to populate the "Open-Source & License" column in Table 2:
   - License type (MIT, Apache 2.0, GPL-3.0, AGPL, BSL, etc.)
   - Star count and fork count (community adoption signal)
   - Last commit date (active maintenance signal)
   - Primary language and contributor count
3. Use `get_file_contents` to extract architecture documentation and benchmark setup details for hardware context

### Example Repository Targets

```
# Native graph databases
- github.com/neo4j/neo4j
- github.com/vesoft-inc/nebula
- github.com/memgraph/memgraph
- github.com/tigergraph/ecosys (docs, tools)

# Distributed graph processing
- github.com/apache/tinkerpop
- github.com/apache/giraph
- github.com/JanusGraph/janusgraph

# Graph neural network toolkits
- github.com/dmlc/dgl
- github.com/pyg-team/pytorch_geometric
```

---

## Source Selection Guide (Academic Survey Strategy)

For writing a rigorous academic survey, follow this priority order:

| Priority | Source | Role | MCP Tool |
|----------|--------|------|----------|
| **1** | **Semantic Scholar** | Primary gateway for all peer-reviewed papers across ACM DL, IEEE Xplore, DBLP, Springer; citation chaining for literature mapping | `mcp__semanticscholar__*` |
| **2** | **ArXiv** | Latest preprints not yet indexed elsewhere; bleeding-edge CS research | `mcp__arxiv-mcp-server__*` |
| **3** | **GitHub** | Open-source license verification, community activity metrics, architecture documentation | `mcp__github__*` |
| **4** | **Zotero** | Local reference management, existing organized collections, full-text access via institutional subscriptions | `mcp__zotero__*` |
| **5** | **WebSearch** | Supplementary only — used sparingly when MCP tools lack specific coverage | `WebSearch` |

> **Key Principle**: Do NOT use `WebSearch`/`WebFetch` to directly crawl ACM DL, IEEE Xplore, or DBLP publisher pages. These sites employ rate-limiting and paywalls; Semantic Scholar MCP provides a stable, sanctioned API that indexes the same papers. Reserve `WebSearch` exclusively for sources outside Semantic Scholar's coverage (e.g., industry white papers, official product documentation, standards committee websites).
