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

#### 2. Semantic Scholar MCP (Primary: Peer-reviewed Papers)

Best for: Published papers from top venues (SIGMOD, VLDB, ICDE, PODS, ICDT, EDBT)

**Priority**: Use Semantic Scholar MCP as the **primary gateway** to ACM DL, IEEE Xplore, and DBLP papers. Semantic Scholar indexes these venues comprehensively and provides a stable API — avoiding direct web crawling that may be rate-limited or blocked.

**Search Strategy:**
1. Use `mcp__semanticscholar__search_papers` with venue filters for premier database conferences
2. Use `mcp__semanticscholar__get_paper_citations` to trace citation chains forward from seminal papers
3. Use `mcp__semanticscholar__get_paper_references` to trace reference chains backward
4. Use `mcp__semanticscholar__get_paper_details` to extract abstracts, authors, venue, and year

**Example Queries:**
- `"graph database query optimization"` with venue filter: SIGMOD, VLDB, ICDE
- `"distributed graph processing" AND ("partitioning" OR "consistency")`
- `"graph neural network" AND ("scalability" OR "inductive learning")`
- `"SPARQL" AND ("benchmark" OR "performance evaluation")`

**Key Venues:**
- SIGMOD, VLDB, ICDE (database systems)
- PODS, ICDT, EDBT (database theory)
- KDD, WWW, NeurIPS (graph analytics and GNN)
- OSDI, SOSP, ATC (distributed systems)

#### 3. GitHub MCP (System Engineering Data)

Best for: Gathering engineering data on open-source and commercial graph systems

**Use `mcp__github__search_repositories` to:**
- Discover emerging graph database systems not yet covered in academic literature
- Find reference implementations of published algorithms
- Collect real-world adoption metrics (stars, forks, contributors)

**Use `mcp__github__get_repository` to:**
- Extract license type for the "Open-Source & License" column in Table 2
- Record repository activity (last commit, release cadence)
- Identify main contributors and organizational backing

**Use `mcp__github__get_file_contents` to:**
- Retrieve README, ARCHITECTURE.md, or design docs for system architecture descriptions
- Extract benchmark setup scripts and configuration for hardware context

#### 4. Zotero (Existing Library & Organization)

Best for: Managing collected references, existing collections

**Workflow:**
1. Connect to Zotero API or use Zotero-MCP
2. Browse existing collections by topic
3. Export metadata for citation management

### Collection Workflow

**Actions:**
1. **ArXiv search** - Latest methods and architectures (50-100 papers)
2. **Semantic Scholar search** - Published conference papers via ACM DL / IEEE Xplore / DBLP (50-100 papers)
3. **Semantic Scholar citation chaining** - Forward/backward citation tracking from seminal papers (30-50 papers)
4. **GitHub repository search** - Open-source graph systems, reference implementations, engineering data (10-20 repos)
5. **Zotero check** - Existing relevant collections
6. **WebSearch** - Supplementary sources only when MCP tools lack coverage
7. **Categorize** papers by method/application
8. Create literature matrix:

| Category | Subcategory | Key Papers | Count | Source |
|----------|-------------|------------|-------|--------|
| Data Models | Property Graph, RDF | [refs] | N | ArXiv/ACM |
| Query Languages | Cypher, SPARQL, GQL | [refs] | N | ACM DL |
| Storage | CSR, Indexing | [refs] | N | ArXiv |
| Distributed | Partitioning, Consistency | [refs] | N | ACM DL |
| GNN | GCN, GAT, GraphSAGE | [refs] | N | ArXiv |
| Systems | Neo4j, TigerGraph, ... | [refs] | N | GitHub / Mixed |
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
- Table 2: System Comparison (includes Open-Source & License from GitHub MCP)
- Table 3: Benchmark Performance (includes mandatory Hardware/Environment column)

**Figure placeholders — use Mermaid.js syntax for all diagrams:**
- Figure 1: Review overview/taxonomy (`flowchart TD` or `graph LR`)
- Figure 2: Evolution timeline of graph systems (`gantt` or `timeline`)
- Figure 3: System architecture comparison (`flowchart LR` with subgraphs)
- Figure 4: Query processing pipeline (`flowchart TD`, optional)

> **Mermaid syntax is mandatory**: All diagrams must use Mermaid.js for consistent rendering, version control (plain text), and cross-platform compatibility. Example:
> ```mermaid
> flowchart TD
>     A[Graph Query] --> B{Parser}
>     B --> C[Cypher/GQL AST]
>     C --> D[Semantic Analysis]
>     D --> E{Cost-Based Optimizer}
>     E --> F[Physical Plan]
>     F --> G[Traversal Engine]
>     G --> H[Result Set]
> ```

## Phase 6: Quality Assurance

**Structure check:**
- [ ] Key Points present
- [ ] All sections have summary tables
- [ ] Consistent heading hierarchy

**Content check:**
- [ ] All major systems/methods covered
- [ ] Declaration of Originality present and well-written
- [ ] Section 1.4 institutions and scholars profiled
- [ ] Limitations discussed
- [ ] Future directions articulated

**Language check:**
- [ ] Assertive, objective CS language (no medical/biology hedging)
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
