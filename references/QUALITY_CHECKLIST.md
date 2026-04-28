# Quality Checklist for Graph Database Literature Reviews

## Pre-Submission Checklist

### Structure
- [ ] Key Points present (3-5 bullets after title)
- [ ] Table per major section (Data Models, Systems, Benchmarks)
- [ ] Figure placeholders with detailed captions
- [ ] Consistent heading hierarchy (max 3 levels)
- [ ] Abstract within word limit

### Content Coverage
- [ ] All major system/method categories covered
- [ ] Limitations discussed for each category
- [ ] Future directions articulated
- [ ] Application context provided
- [ ] Standards landscape mentioned (GQL, SPARQL, RDF)

### Language & Style
- [ ] Hedging language used appropriately
  - "may", "suggests", "appears to"
  - "has shown promising results"
  - Avoid: "is the best", "proves", "definitely"
- [ ] Consistent terminology throughout
- [ ] All claims supported by citations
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
  - System, Data model, Query language, Storage, Distribution, Scalability
- [ ] Table 3: Benchmark Performance
  - System, Benchmark, QPS, Latency, Scale, Throughput

### Figures
- [ ] Figure 1: Review overview/taxonomy
- [ ] Figure 2: Evolution timeline of graph database systems
- [ ] Figure 3: System architecture comparison
- [ ] Figure 4: Query processing pipeline (optional)
- [ ] All figures have detailed captions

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
- [ ] Major systems surveyed
- [ ] Feature comparison table present
- [ ] Benchmark results included
- [ ] Open-source vs. commercial noted

### Discussion
- [ ] Current limitations synthesized
- [ ] Future directions specific and actionable
- [ ] Research gaps identified
- [ ] Standards and interoperability barriers discussed

### Conclusion
- [ ] Key findings summarized
- [ ] Main contributions restated
- [ ] Future outlook provided
