# Project File Templates

## CLAUDE.md Template

```markdown
# [Topic] Literature Review Writing Guidelines

## Terminology Standardization

| Unified Term | Avoid Using |
|--------------|-------------|
| [standard term 1] | [variant 1], [variant 2] |
| [standard term 2] | [variant 1], [variant 2] |
```

## Reference Sources

### ArXiv MCP (Latest Methods)
```
Search queries:
- "[topic] graph database query optimization" (cs.DB)
- "[topic] distributed graph processing" (cs.DC)
- "[topic] graph neural network" (cs.LG)
Date range: 2022-present
Downloaded papers: [list paper IDs]
```

### Semantic Scholar MCP (Broad Coverage)
```
Queries:
- "graph database" AND "[domain]"
- "[method]" AND "graph processing"
Filters: Computer Science, SIGMOD/VLDB/ICDE
```

### Zotero Database
```
API: http://localhost:23119/api/users/[USER_ID]/
Collections:
- [Collection 1]: collections/[KEY]/items
- [Collection 2]: collections/[KEY]/items
```

### Literature Categories
1. **[Category 1]**: [description, N papers]
2. **[Category 2]**: [description, N papers]
3. **[Category 3]**: [description, N papers]

## Key Methods to Cover

| Category | Methods | Status |
|----------|---------|--------|
| [Cat 1] | [Method A], [Method B] | [ ] |
| [Cat 2] | [Method C], [Method D] | [ ] |

## Performance Data Summary

| Method/System | Benchmark | QPS | Latency (ms) | Scale | Source |
|---------------|-----------|-----|-------------|-------|--------|
| [System 1] | [Benchmark] | N | N | N nodes | [ref] |

## Quality Checklist

### Structure
- [ ] Key Points section (3-5 bullets)
- [ ] Table per major section
- [ ] Figure placeholders with captions

### Content
- [ ] All major systems/methods covered
- [ ] Limitations for each category
- [ ] Future directions articulated

### Language
- [ ] Hedging language used
- [ ] Consistent terminology
- [ ] All claims cited
```

---

## IMPLEMENTATION_PLAN.md Template

```markdown
# Implementation Plan: [Review Title]

## Overview
- **Topic**: [specific topic]
- **Target journals**: [journal 1], [journal 2]
- **Target length**: [word count], [ref count]

## Stage 1: Literature Collection
**Goal**: Gather comprehensive corpus
**Status**: Not Started

### ArXiv MCP (Latest Methods)
- [ ] Search "[topic] graph database" in cs.DB
- [ ] Search "[topic] distributed graph processing" in cs.DC
- [ ] Search "[topic] graph neural network" in cs.LG
- [ ] Download key papers (target: 50-100)
- [ ] Extract method details from downloaded papers

### Additional Sources
- [ ] Search ACM DL for SIGMOD/VLDB/ICDE papers
- [ ] Search IEEE Xplore for [keywords]
- [ ] Search Semantic Scholar for [keywords]
- [ ] Check DBLP for [author/conference]
- [ ] Check Zotero existing collections

### Organization
- [ ] Export all to Zotero
- [ ] Categorize by method/application
- [ ] Gap analysis

## Stage 2: Outline Development
**Goal**: Define paper structure
**Status**: Not Started

- [ ] Draft section headings
- [ ] Map literature to sections
- [ ] Plan comparison tables
- [ ] Design figure placeholders

## Stage 3: Section 1-2 (Introduction, Data Models)
**Goal**: Write foundation sections
**Status**: Not Started

- [ ] 1.1 Background and Motivation
- [ ] 1.2 Technical Challenges
- [ ] 1.3 Scope and Contributions
- [ ] 2.1 Property Graph Model
- [ ] 2.2 RDF and Semantic Web
- [ ] 2.3 Emerging Models

## Stage 4: Section 3-5 (Query Languages, Storage, Distributed)
**Goal**: Write technical core sections
**Status**: Not Started

- [ ] 3.1 Query Languages
- [ ] 3.2 Query Optimization
- [ ] 4.1 Storage Layouts
- [ ] 4.2 Index Structures
- [ ] 5.1 Graph Partitioning
- [ ] 5.2 Distributed Architectures
- [ ] System comparison table (Table 2)

## Stage 5: Section 6-8 (Algorithms, Systems, Applications)
**Goal**: Write analytics and application sections
**Status**: Not Started

- [ ] 6.1 Graph Algorithms
- [ ] 6.2 Graph Neural Networks
- [ ] 7.1 System Comparison (Table 3)
- [ ] 7.2 Benchmarks
- [ ] 8. Applications

## Stage 6: Section 9-10 (Discussion, Conclusion)
**Goal**: Write synthesis sections
**Status**: Not Started

- [ ] 9.1 Current Limitations
- [ ] 9.2 Future Directions
- [ ] 10. Conclusion

## Stage 7: Integration & Polish
**Goal**: Finalize manuscript
**Status**: Not Started

- [ ] Unify terminology
- [ ] Cross-reference check
- [ ] Language polish
- [ ] Reference formatting

## Key Literature Mapping

| Section | Key Papers |
|---------|------------|
| 3.1 | [Paper A], [Paper B] |
| 4.2 | [Paper C], [Paper D] |

## Literature Sources Summary

| Source | Query/Collection | Papers | Status |
|--------|------------------|--------|--------|
| ArXiv | [query 1] | N | [ ] |
| ArXiv | [query 2] | N | [ ] |
| ACM DL | [search terms] | N | [ ] |
| Zotero | [collection name] | N | [ ] |
```

---

## Comparison Table Templates

### Data Model Comparison Table
```markdown
**Table 1. Graph Data Model Comparison**

| Model | Representation | Schema | Standards | Typical Systems |
|-------|---------------|--------|-----------|----------------|
| Property Graph | Labeled directed graph | Schema-optional | openCypher, GQL | Neo4j, TigerGraph |
| RDF | Triples (SPO) | RDFS/OWL | W3C (RDF, SPARQL) | Jena, Virtuoso |
```

### System Comparison Table
```markdown
**Table 2. Graph Database Systems Comparison**

| System | Data Model | Query Language | Storage | Distribution | Scalability | Source |
|--------|-----------|---------------|---------|--------------|-------------|--------|
| [Name] | [Model] | [Language] | [Type] | [Strategy] | [Nodes/Edges] | [ref] |
```

### Benchmark Performance Table
```markdown
**Table 3. Benchmark Performance Comparison**

| System | Benchmark | QPS | p99 Latency (ms) | Scale | Throughput | Source |
|--------|-----------|-----|-----------------|-------|-----------|--------|
| [Name] | [Bench] | N | N | N nodes | N edges/sec | [ref] |
```
