# 7-Phase Literature Review Workflow

## Phase 1: Project Initialization

Create project structure:
```
project_root/
├── CLAUDE.md              # Writing guidelines
├── IMPLEMENTATION_PLAN.md # Staged plan
├── manuscript_draft.md    # Main manuscript
└── figures/               # Figure placeholders
```

**Actions:**
1. Create `CLAUDE.md` from template (see TEMPLATES.md)
2. Create `IMPLEMENTATION_PLAN.md` with stages
3. Initialize empty `manuscript_draft.md`

## Phase 2: Literature Collection

### Data Sources

#### 1. ArXiv MCP (Latest Graph Research)

Best for: Cutting-edge algorithms, GNNs, distributed systems preprints

**Search Strategy:**
```
Query: "[topic] AND (graph database OR graph processing OR graph neural network)"
Categories: cs.DB, cs.DC, cs.LG, cs.DS
Date: Last 2-3 years for recent methods
Max results: 50-100 per query
```

**Workflow:**
1. Use `search_papers` with topic keywords
2. Review titles and abstracts for relevance
3. Use `download_paper` for key papers
4. Use `read_paper` to extract method details

**Example Queries:**
- `"graph database query optimization"`
- `"distributed graph processing partitioning"`
- `"graph neural network scalability"`
- `"SPARQL performance benchmark"`
- `"GQL standard graph query language"`

#### 2. Semantic Scholar / ACM DL / DBLP (Peer-reviewed Papers)

Best for: Published papers from top venues (SIGMOD, VLDB, ICDE, PODS, ICDT, EDBT)

**Search Strategy:**
- Use venue filters for premier database conferences
- Focus on peer-reviewed proceedings
- Track citation chains from seminal papers

**Key Venues:**
- SIGMOD, VLDB, ICDE (database systems)
- PODS, ICDT, EDBT (database theory)
- KDD, WWW, NeurIPS (graph analytics and GNN)
- OSDI, SOSP, ATC (distributed systems)

#### 3. Zotero (Existing Library & Organization)

Best for: Managing collected references, existing collections

**Workflow:**
1. Connect to Zotero API or use Zotero-MCP
2. Browse existing collections by topic
3. Export metadata for citation management

### Collection Workflow

**Actions:**
1. **ArXiv search** - Latest methods and architectures (50-100 papers)
2. **ACM DL / DBLP search** - Published conference papers (50-100 papers)
3. **Semantic Scholar search** - Citation-chained related work (30-50 papers)
4. **Zotero check** - Existing relevant collections
5. **WebSearch** - Supplementary sources (Google Scholar, IEEE Xplore)
6. **Categorize** papers by method/application
7. Create literature matrix:

| Category | Subcategory | Key Papers | Count | Source |
|----------|-------------|------------|-------|--------|
| Data Models | Property Graph, RDF | [refs] | N | ArXiv/ACM |
| Query Languages | Cypher, SPARQL, GQL | [refs] | N | ACM DL |
| Storage | CSR, Indexing | [refs] | N | ArXiv |
| Distributed | Partitioning, Consistency | [refs] | N | ACM DL |
| GNN | GCN, GAT, GraphSAGE | [refs] | N | ArXiv |
| Systems | Neo4j, TigerGraph, ... | [refs] | N | Mixed |
| Benchmarks | LDBC, Graph500 | [refs] | N | Mixed |

8. **Gap analysis** - Identify missing topics or time periods
9. **Targeted search** - Fill gaps with additional queries

## Phase 3: Outline Development

**Actions:**
1. Define section headings based on literature categories
2. Map papers to sections
3. Plan comparison tables
4. Design figure placeholders

**Output:** Detailed outline in IMPLEMENTATION_PLAN.md

## Phase 4: Section Writing

For each major section:

1. **Write introduction** (1-2 paragraphs on motivation)
2. **Describe methods/systems** using standard template
3. **Add performance data** with consistent metrics
4. **Write limitations** paragraph
5. **Create comparison table**
6. **Update references**

**Progress tracking:** Use TodoWrite for each section

## Phase 5: Tables and Figures

**Required tables:**
- Table 1: Data Model Comparison
- Table 2: System Comparison
- Table 3: Benchmark Performance (if applicable)

**Figure placeholders:**
- Figure 1: Review overview/taxonomy
- Figure 2: Evolution timeline of graph systems
- Figure 3: System architecture comparison
- Figure 4: Query processing pipeline (optional)

## Phase 6: Quality Assurance

**Structure check:**
- [ ] Key Points present
- [ ] All sections have summary tables
- [ ] Consistent heading hierarchy

**Content check:**
- [ ] All major systems/methods covered
- [ ] Limitations discussed
- [ ] Future directions articulated

**Language check:**
- [ ] Hedging language used
- [ ] Terminology consistent
- [ ] Transitions smooth

**Reference check:**
- [ ] 80-120 references
- [ ] Recent literature included
- [ ] Organized by topic

## Phase 7: Incremental Updates

When new literature becomes available:

1. **Categorize** new papers
2. **Update CLAUDE.md** reference sources
3. **Update IMPLEMENTATION_PLAN.md** with new stage
4. **Identify insertion points** in manuscript
5. **Update sections** with new systems/methods
6. **Add new sections** if new paradigm emerges
7. **Update tables** with new data
8. **Expand references**

**Version control:**
```markdown
## Change Log
### [Date] - v1.1
- Added Section 5.X [New Topic]
- Updated Table 2 with N new systems
- Added references #XX-#YY
```
