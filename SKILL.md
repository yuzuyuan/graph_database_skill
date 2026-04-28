---
name: graph-database-review
description: >
  Write comprehensive literature reviews for graph database research.
  Use when writing survey papers, systematic reviews, or literature analyses
  on topics like graph data models, query languages, storage engines,
  distributed graph processing, graph algorithms, or graph neural networks.
  Triggers on requests for "review paper", "survey", "literature review",
  "综述", "systematic review", or mentions of writing academic reviews on
  graph databases, graph processing, or graph data management.
metadata:
  author: user
  version: "2.0.0"
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
  - Grep
  - Bash
  - WebSearch
  - WebFetch
  - Task
  - mcp__arxiv-mcp-server__search_papers
  - mcp__arxiv-mcp-server__download_paper
  - mcp__arxiv-mcp-server__read_paper
  - mcp__zotero__zotero_search_items
  - mcp__zotero__zotero_get_item_fulltext
---

# Graph Database Literature Review Skill

Write comprehensive literature reviews following a systematic 7-phase workflow.

## Quick Start

1. **Initialize project** with three core files:
   - `CLAUDE.md` - Writing guidelines and terminology
   - `IMPLEMENTATION_PLAN.md` - Staged execution plan
   - `manuscript_draft.md` - Main manuscript

2. **Follow the 7-phase workflow** (see [references/WORKFLOW.md](references/WORKFLOW.md))

3. **Use domain-specific templates** (see [references/DOMAINS.md](references/DOMAINS.md))

---

## Core Principles

### Writing Style
- **Hedging language**: "may", "suggests", "appears to", "has shown promising results"
- **Avoid absolutes**: Never say "X is the best method"
- **Citation support**: Every claim needs reference
- **Limitations**: Each method section needs a Limitations paragraph

### Required Elements
- **Key Points box** (3-5 bullets) after title
- **Comparison table** for each major section
- **Performance metrics**: QPS, query latency (ms), throughput (edges/sec), scalability (nodes)
- **Figure placeholders** with detailed captions
- **References**: 80-120 typical, organized by topic

### Paragraph Structure
```
Topic sentence (main claim)
  → Supporting evidence (citations + data)
  → Analysis (critical evaluation)
  → Transition to next paragraph
```

---

## Literature Sources

Use multi-source strategy for comprehensive coverage:

| Source | Best For | Tools |
|--------|----------|-------|
| ArXiv | Latest graph algorithms, GNN, distributed systems | `search_papers`, `read_paper` |
| ACM DL | Peer-reviewed database/systems papers | `WebSearch`, `WebFetch` |
| IEEE Xplore | Systems, distributed computing | `WebSearch`, `WebFetch` |
| DBLP | Comprehensive bibliographic search | `WebSearch`, `WebFetch` |
| Zotero | Existing library, organized refs | `zotero_search_items` |

For MCP configuration details, see [references/MCP_SETUP.md](references/MCP_SETUP.md).

---

## Standard Review Structure

```markdown
# [Title]: State of the Art and Future Directions

## Key Points
- [3-5 bullets summarizing main findings]

## Abstract

## 1. Introduction
### 1.1 Background and Motivation
### 1.2 Technical Challenges
### 1.3 Scope and Contributions

## 2. Graph Data Models and Standards
### 2.1 Property Graph Model
### 2.2 RDF and Semantic Web
### 2.3 Emerging Models (Hypergraph, Multigraph)

## 3. Query Languages
### 3.1 Declarative Languages (Cypher, Gremlin, SPARQL, GQL)
### 3.2 Pattern Matching and Subgraph Isomorphism

## 4. Storage and Indexing
### 4.1 Graph Storage Layouts
### 4.2 Index Structures
### 4.3 Query Optimization

## 5. Distributed Graph Processing
### 5.1 Graph Partitioning
### 5.2 Distributed Query Processing
### 5.3 Consistency and Transactions

## 6. Graph Algorithms and Analytics
### 6.1 Traversal and Path Queries
### 6.2 Centrality and Community Detection
### 6.3 Graph Neural Networks

## 7. Systems and Benchmarks (Table 3)
### 7.1 System Comparison
### 7.2 Benchmark Datasets and Standards

## 8. Applications

## 9. Discussion
### 9.1 Current Limitations
### 9.2 Future Directions

## 10. Conclusion

## References
```

---

## Method Description Template

```markdown
### 3.X [Method/System Category]

[1-2 paragraph introduction with motivation]

**[System/Method Name]:** [Author] et al. [ref] proposed [method], which [innovation]:
- [Key component 1]
- [Key component 2]
Achieves [metric] of [value] on [benchmark/dataset].

**Limitations:** Despite advantages, [category] methods face:
(1) [limit 1]; (2) [limit 2].
```

---

## Citation Patterns

```markdown
# Data citation
"...achieved throughput of 10M edges/sec [23]"

# System citation
"Angles et al. [45] proposed..."
"Neo4j [ref] introduced..."

# Multi-citation
"Several studies demonstrated... [12, 15, 23]"

# Comparative
"While [12] focused on..., [15] addressed..."
```

---

## Reference Files

| File | Purpose |
|------|---------|
| [references/WORKFLOW.md](references/WORKFLOW.md) | Detailed 7-phase workflow |
| [references/TEMPLATES.md](references/TEMPLATES.md) | CLAUDE.md and IMPLEMENTATION_PLAN.md templates |
| [references/DOMAINS.md](references/DOMAINS.md) | Domain-specific method categories |
| [references/MCP_SETUP.md](references/MCP_SETUP.md) | MCP server configuration |
| [references/QUALITY_CHECKLIST.md](references/QUALITY_CHECKLIST.md) | Pre-submission quality checklist |
