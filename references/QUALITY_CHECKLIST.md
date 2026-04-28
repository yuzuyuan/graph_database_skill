# Quality Checklist for Graph Database Literature Reviews

## Pre-Submission Checklist

### Structure
- [ ] Key Points present (3-5 bullets after title)
- [ ] Declaration of Originality present (before Abstract)
- [ ] Table per major section (Data Models, Systems, Benchmarks)
- [ ] Figure placeholders with detailed captions
- [ ] All figures use Mermaid.js syntax (flowchart, gantt, graph, etc.)
- [ ] Consistent heading hierarchy (max 3 levels)
- [ ] Abstract within word limit

### Content Coverage
- [ ] All major system/method categories covered
- [ ] Limitations discussed for each category
- [ ] Future directions articulated
- [ ] Application context provided
- [ ] Standards landscape mentioned (GQL, SPARQL, RDF)

### Language & Style
- [ ] Assertive, objective language appropriate for CS/systems research
  - Use: "outperforms", "achieves a throughput of", "reduces latency by", "demonstrates"
  - When data is inconclusive: "reports comparable performance", "shows mixed results"
  - Avoid medical/biology hedging: "may", "suggests", "appears to", "has shown promising results"
  - Avoid absolutes without data: "is the best", "proves", "definitely"
- [ ] Consistent terminology throughout
- [ ] All claims supported by citations and quantitative data where available
- [ ] Smooth transitions between sections

### References
- [ ] 80-120 references total
- [ ] Recent literature included (>50% from last 3 years)
- [ ] Seminal/foundational works cited
- [ ] Organized by topic in reference list
- [ ] Consistent citation format

### Tables
- [ ] Table 1: Data Model Comparison
  - Model, Representation, Schema approach, Standards, Typical systems
- [ ] Table 2: System Comparison
  - System, Data model, Query language, Storage, Distribution, Scalability, Open-Source & License
  - License and activity data sourced from GitHub MCP (`get_repository`)
- [ ] Table 3: Benchmark Performance
  - System, Benchmark, QPS, Latency, Scale, Throughput, Hardware/Environment
  - Every performance number includes hardware context (CPU, RAM, cluster, disk)

### Figures
- [ ] Figure 1: Review overview/taxonomy (Mermaid flowchart)
- [ ] Figure 2: Evolution timeline of graph database systems (Mermaid gantt or timeline)
- [ ] Figure 3: System architecture comparison (Mermaid flowchart)
- [ ] Figure 4: Query processing pipeline (Mermaid flowchart, optional)
- [ ] All figures have detailed captions
- [ ] Mermaid syntax is valid and renders correctly

### Technical Accuracy
- [ ] Performance metrics consistent (QPS, latency ms, throughput edges/sec)
- [ ] Benchmark specifications accurate
- [ ] System descriptions technically correct
- [ ] Abbreviations defined on first use
- [ ] Standards references accurate (ISO/IEC 39075, W3C specs)

---

## Per-Section Checklist

### Introduction
- [ ] Domain background with motivating examples
- [ ] Technical challenges clearly stated
- [ ] Scope and limitations defined
- [ ] Contributions summarized
- [ ] Section 1.4: 3-5 top academic institutions profiled (with key labs and scholars)
- [ ] Section 1.4: 3-5 core industry companies profiled (with products and focus areas)
- [ ] Section 1.4: Representative scholars and their primary contributions identified

### Data Models Section
- [ ] All major models covered (Property Graph, RDF, etc.)
- [ ] Formal definitions where appropriate
- [ ] Comparison of expressiveness
- [ ] Standards and specifications referenced

### Query Languages Section
- [ ] All major languages covered (Cypher, Gremlin, SPARQL, GQL)
- [ ] Language feature comparison
- [ ] Expressiveness analysis
- [ ] Complexity classes mentioned

### Storage and Indexing Section
- [ ] Storage layouts compared
- [ ] Index strategies analyzed
- [ ] Trade-offs discussed (read vs. write performance)
- [ ] Limitations paragraph at end

### Distributed Processing Section
- [ ] Partitioning strategies covered
- [ ] Consistency models discussed
- [ ] Scalability analysis included
- [ ] Limitations paragraph at end

### Systems Section
- [ ] Major systems surveyed (academic and industrial)
- [ ] Feature comparison table present (including Open-Source & License)
- [ ] Benchmark results included (with Hardware/Environment context)
- [ ] System architecture descriptions follow the System Architecture Template
- [ ] Open-source vs. commercial noted with license details from GitHub MCP

### Critical Analysis and Author's Insights
- [ ] Section titled "Critical Analysis and Author's Insights" (NOT plain "Discussion")
- [ ] Written from first-person / researcher perspective (not passive third-party summary)
- [ ] Deep, subjective critical thinking evident — goes beyond recapitulating prior work
- [ ] At least 2-3 non-obvious, arguable theses presented (e.g., "benchmark inflation", "pseudo-requirements", "GNN hype vs. real gains in DB contexts", "native graph vs. relational superiority debate")
- [ ] Current limitations framed critically (not as a bland list of "more research needed")
- [ ] Future directions are specific, actionable, and opinionated — not generic wishlists
- [ ] Standards and interoperability barriers discussed with a critical lens

### Conclusion
- [ ] Key findings summarized
- [ ] Main contributions restated
- [ ] Future outlook provided
