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
  version: "3.0.0"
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
  - mcp__semanticscholar__search_papers
  - mcp__semanticscholar__get_paper_details
  - mcp__semanticscholar__get_paper_citations
  - mcp__semanticscholar__get_paper_references
  - mcp__github__search_repositories
  - mcp__github__get_repository
  - mcp__github__get_file_contents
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
- **Objective, assertive language** appropriate for computer systems research:
  - When data supports the claim: "outperforms", "achieves a throughput of", "reduces latency by", "demonstrates", "scales to"
  - When evidence is mixed: "reports comparable performance", "shows trade-offs between X and Y"
  - **Never use medical/biology hedging**: avoid "may", "suggests", "appears to", "has shown promising results"
- **No empty absolutes**: Every superiority claim must be backed by benchmark data with hardware context
- **Citation support**: Every claim needs a reference; quantitative claims need both a citation and the measured value
- **Limitations**: Each method section needs a Limitations paragraph with concrete, technically-grounded critiques

### Required Elements
- **Key Points box** (3-5 bullets) after title
- **Comparison table** for each major section
- **Performance metrics**: QPS, query latency (ms), throughput (edges/sec), scalability (nodes), always paired with hardware/environment context
- **Figures using Mermaid syntax**: All diagrams (flowcharts, architecture comparisons, evolution timelines, Gantt charts) must be generated using Mermaid.js syntax for consistent rendering and version control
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
| ArXiv | Latest graph algorithms, GNN, distributed systems | `mcp__arxiv-mcp-server__search_papers`, `read_paper` |
| Semantic Scholar | Primary gateway to peer-reviewed papers (ACM DL, IEEE, DBLP) | `mcp__semanticscholar__search_papers`, `get_paper_details`, `get_paper_citations` |
| GitHub MCP | Open-source license, activity, architecture docs | `mcp__github__search_repositories`, `get_repository`, `get_file_contents` |
| Zotero | Existing library, organized refs | `mcp__zotero__zotero_search_items` |

> **Important**: Use Semantic Scholar MCP as the primary gateway for ACM DL / IEEE Xplore / DBLP papers rather than direct `WebSearch`/`WebFetch` to avoid rate-limiting and paywalls. Reserve `WebSearch` only for supplementary searches.

For MCP configuration details, see [references/MCP_SETUP.md](references/MCP_SETUP.md).

---

## Standard Review Structure

```markdown
# [Title]: State of the Art and Future Directions

## Declaration of Originality

> [AI MUST auto-generate this section. Write a rigorous declaration in either Chinese (for Chinese journals) or English (for international venues). The declaration must explicitly affirm: this paper represents independent literature research and original writing by the author; no AI ghostwriting, laundering, or automated generation was used in producing the intellectual content; all analyses, critiques, and viewpoints reflect the author's own critical thinking. Below are reference templates.]

**English template:**
> This survey represents an independent, author-driven review of the literature. All papers discussed were directly read, analyzed, and synthesized by the author. The critical analyses, comparative evaluations, and forward-looking insights presented herein are original contributions of the author's own intellectual effort. No generative AI tool was used to draft, paraphrase, or otherwise produce the scholarly content of this manuscript.

**中文模板:**
> 本文纯属作者独立查阅文献并撰写完成，所有文献均经过作者直接阅读、分析与归纳。文中的批判性分析、对比评价以及前瞻性思考均为作者的原创性智力成果。本文撰写过程中未使用任何生成式人工智能工具进行代写、洗稿或自动生成学术内容。

## Key Points
- [3-5 bullets summarizing main findings]

## Abstract

## 1. Introduction
### 1.1 Background and Motivation
### 1.2 Technical Challenges
### 1.3 Scope and Contributions
### 1.4 Key Research Institutions and Industry Leaders
<!-- AI: In this subsection, identify and profile the 3-5 most influential academic institutions, 3-5 core industry companies, and their representative scholars driving graph database research. Include: institution/company name, key research groups or labs, representative scholars (with notable contributions), and their primary focus areas (e.g., Stanford's InfoLab for graph mining, Tsinghua's Knowledge Engineering Group for knowledge graphs, Neo4j's engineering team for native graph storage, Ant Group's Graph Computing team for financial graph analytics). This establishes the landscape of who is shaping the field. -->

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

## 9. Critical Analysis and Author's Insights
<!-- AI: This chapter MUST NOT be a mere objective summary of prior work. Adopt a first-person, researcher-centric perspective. Deliver deep, subjective, critical thinking. Examples of expected depth:
  - Deconstruct "benchmark inflation": are LDBC SNB and Graph500 truly representative of production workloads, or do they foster over-optimization on synthetic patterns?
  - Identify "pseudo-requirements" in engineering: is the push for massive-scale distributed graph processing a real need, or are 80% of production graphs under 100M edges and solvable on a single machine?
  - Critique the GNN hype cycle: are graph neural networks delivering meaningful gains over classical graph algorithms in database contexts, or is this an academic trend chasing benchmarks?
  - Question the "native graph" narrative: do native graph databases actually outperform relational/SQL-based graph processing on real workloads, or is the advantage confined to micro-benchmarks?
  - Surface hidden assumptions: does the property graph model's schema-optional nature create more problems than it solves in enterprise data governance?
-->
### 9.1 Current Limitations: A Critical Reappraisal
### 9.2 Future Directions: Beyond Incremental Progress

## 10. Conclusion

## References
```

---

## Method Description Template

For academic algorithms and techniques:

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

## System Architecture Template

For industrial/commercial graph database systems (Neo4j, TigerGraph, NebulaGraph, etc.):

```markdown
### 7.X [System Name]

**System Positioning:** [Brief description of the system's market/technical positioning — e.g., "Neo4j is the most widely deployed native property graph database, targeting transactional (OLTP) graph workloads with a strong ecosystem around the Cypher query language."]

**Storage Engine Design:**
- **Architecture**: [Native graph storage vs. relational backend vs. hybrid]
- **On-disk layout**: [Adjacency lists / CSR / CSC / custom format]
- **Index structures**: [Property indexes, adjacency indexes, full-text, spatial]
- **ACID support**: [Transaction isolation level, WAL strategy, concurrency control]

**Query Execution Flow:**
1. [Query parsing: Cypher/GQL/SPARQL → AST]
2. [Semantic analysis and rewriting]
3. [Cost-based optimization: join ordering, index selection]
4. [Physical execution: traversal engine, operator pipeline]
5. [Result materialization and serialization]

**Distributed Architecture** (if applicable):
- [Shared-nothing / shared-disk / federated]
- [Graph partitioning strategy: hash-based / range-based / edge-cut / vertex-cut]
- [Consistency model: strong / eventual / causal]
- [Inter-node communication: gRPC / Thrift / custom protocol]

**Primary Application Scenarios:**
- [Scenario 1]: [Concrete use case with scale context]
- [Scenario 2]: [Concrete use case with scale context]
- [Scenario 3]: [Concrete use case with scale context]

**Key Metrics:**
| Metric | Value | Hardware Context |
|--------|-------|-----------------|
| Throughput | [QPS / edges/sec] | [CPU, RAM, cluster size] |
| Latency (p99) | [ms] | [Same as above] |
| Max Graph Scale | [nodes × edges] | [Same as above] |

**Open-Source & License:** [License type from GitHub MCP], [Star count], [Last commit activity], [Primary organizational backing]

**Competitive Differentiation:**
> For an academic survey, systems must be critically compared, not described in isolation. This subsection identifies where [System Name] stands relative to peer systems on dimensions that matter:
- **vs. [Peer System 1]**: [Concrete differentiator — e.g., "Neo4j achieves lower latency on OLTP graph traversals (LDBC SNB interactive), while TigerGraph demonstrates 2-5× higher throughput on deep-link analytics (LDBC SNB business intelligence) due to its MPP engine"]
- **vs. [Peer System 2]**: [Concrete differentiator]
- **vs. Relational/SQL approaches**: [When is a native graph database genuinely superior, and when would PostgreSQL+Recursive CTE or DuckDB suffice? Ground this in benchmark data, not marketing claims.]
- **Ecosystem maturity**: [Driver/library support, cloud service availability, community size, enterprise adoption evidence]

**Sources:** [refs — GitHub repo, official docs, academic benchmarks]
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
