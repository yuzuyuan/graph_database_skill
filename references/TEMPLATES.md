# Project File Templates

## Declaration of Originality Template

Place this section immediately after the title and before Key Points.

```markdown
## Declaration of Originality

> **AI INSTRUCTION**: Auto-generate this section. Choose the appropriate language template below based on the target journal. The declaration must sound personal and specific — not generic boilerplate.

**English (for international venues / SCI journals):**
> This survey represents an independent, author-driven review of the literature on [TOPIC]. All papers discussed herein were directly read, analyzed, and synthesized by the author. The critical analyses, comparative evaluations, taxonomies, and forward-looking insights presented are original contributions of the author's own intellectual effort. No generative AI tool was used to draft, paraphrase, rewrite, or otherwise produce the scholarly content of this manuscript. All viewpoints expressed reflect the author's independent critical thinking and are not the product of automated summarization or text generation.

**中文（适用于中文核心期刊 / 中文学报）：**
> 本文纯属作者独立查阅并研读相关文献后撰写完成。文中涉及的所有文献均经过作者直接阅读、深入分析与自主归纳。文中的分类体系、批判性分析、系统对比评价以及前瞻性思考，均属于作者的原创性智力劳动成果，不代表自动摘要或文本生成工具的产物。本文在撰写全过程中，严格未使用任何生成式人工智能工具进行代写、改写、洗稿或自动生成学术内容。所有论点与观点均为作者独立思辨之结果。
```

---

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
- [ ] Assertive, objective CS language used (no medical hedging)
  - Use: "outperforms", "achieves a throughput of", "demonstrates"
  - Avoid: "may", "suggests", "appears to"
- [ ] Consistent terminology
- [ ] All claims cited with quantitative data where available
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
- [ ] Search Semantic Scholar for SIGMOD/VLDB/ICDE papers
- [ ] Search Semantic Scholar for [keywords] with citation chaining
- [ ] Search GitHub for open-source graph systems and reference implementations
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

## Stage 3: Section 1-2 (Declaration, Introduction, Data Models)
**Goal**: Write foundation sections
**Status**: Not Started

- [ ] Declaration of Originality
- [ ] 1.1 Background and Motivation
- [ ] 1.2 Technical Challenges
- [ ] 1.3 Scope and Contributions
- [ ] 1.4 Key Research Institutions and Industry Leaders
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

## Stage 6: Section 9-10 (Critical Analysis, Conclusion)
**Goal**: Write synthesis sections
**Status**: Not Started

- [ ] 9.1 Current Limitations: A Critical Reappraisal
- [ ] 9.2 Future Directions: Beyond Incremental Progress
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
| Semantic Scholar | [search terms] | N | [ ] |
| GitHub | [repo search terms] | N | [ ] |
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

| System | Data Model | Query Language | Storage | Distribution | Scalability | Open-Source & License | Source |
|--------|-----------|---------------|---------|--------------|-------------|----------------------|--------|
| [Name] | [Model] | [Language] | [Type] | [Strategy] | [Nodes/Edges] | [License, GitHub stars/activity] | [ref] |

> **GitHub MCP Instruction**: Use `mcp__github__get_repository` to retrieve license type (MIT, Apache 2.0, GPL, etc.), star count, last commit date, and contributor count for each open-source system. Use `mcp__github__search_repositories` to discover emerging systems not yet covered in academic literature.
```

### Benchmark Performance Table
```markdown
**Table 3. Benchmark Performance Comparison**

| System | Benchmark | QPS | p99 Latency (ms) | Scale | Throughput | Hardware/Environment | Source |
|--------|-----------|-----|-----------------|-------|-----------|---------------------|--------|
| [Name] | [Bench] | N | N | N nodes | N edges/sec | [CPU/RAM/Cluster/Disk] | [ref] |

> **Hardware/Environment column is mandatory**: Performance numbers are meaningless without hardware context. Always record CPU model & cores, RAM size, cluster node count (if distributed), disk type (SSD/HDD), and network bandwidth (if relevant). Example: "2× Xeon Gold 6248R (48 cores), 384 GB RAM, 4-node cluster, NVMe SSD".
```
