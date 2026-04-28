# Domain-Specific Method Categories

> **Last Updated**: 2026-04-28 &nbsp;|&nbsp; **Scope**: Graph databases and graph processing systems &nbsp;|&nbsp; **Target**: Academic survey papers (foundational references marked with ★)

## Graph Data Models

### Canonical References
- ★ Angles, R., Gutierrez, C. "Survey of graph database models." *ACM Computing Surveys*, 2008. (Foundational taxonomy of graph data models)
- ★ Angles, R. et al. "Foundations of modern query languages for graph databases." *ACM Computing Surveys*, 2017. (Formal foundations of property graph and RDF query languages)
- ★ Hogan, A. et al. "Knowledge graphs." *ACM Computing Surveys*, 2021. (Comprehensive survey of RDF, OWL, and knowledge graph standards)
- ISO/IEC 39075:2024 — GQL standard (Authoritative specification for property graph querying)

### Property Graph Model
- Labeled directed graphs with properties on vertices and edges
- Origin: Neo4j (2007), formally standardized in GQL (ISO/IEC 39075)
- Key features: schema-optional, typed relationships, path expressions

### RDF and Semantic Web
- Triple-based model (subject-predicate-object)
- Standards: RDF 1.1, OWL 2, RDFS, SPARQL 1.1
- Reasoning support: entailment regimes, ontology-based data access

### Emerging Models
1. Hypergraph model (edges connect >2 vertices)
2. Multigraph (multiple edges between same vertex pair)
3. Temporal/Temporal property graphs
4. Spatial graph models
5. Heterogeneous information networks

---

## Query Languages

### Canonical References
- ★ Wood, P.T. "Query languages for graph databases." *SIGMOD Record*, 2012. (First systematic comparison of graph query languages)
- ★ Angles, R. et al. "Foundations of modern query languages for graph databases." *ACM Computing Surveys*, 2017.
- ★ Francis, N. et al. "Cypher: An evolving query language for property graphs." *SIGMOD*, 2018. (Definitive paper on Cypher design and semantics)
- ★ Deutsch, A. et al. "Graph pattern matching in GQL and SQL/PGQ." *SIGMOD*, 2022. (Formal semantics of the ISO GQL standard)

### Pattern Matching Languages
1. Cypher (Neo4j, openCypher)
2. Gremlin (Apache TinkerPop, graph traversal)
3. GQL (ISO/IEC 39075, merging Cypher/Gremlin concepts)
4. SPARQL 1.1 (W3C standard for RDF)

### Subgraph Isomorphism & Pattern Matching
1. VF2 and variants (VF3, RI)
2. GraphQL-style matching (Cypher, GQL)
3. Regular path queries (RPQs)
4. Conjunctive/recursive queries (Datalog, fixpoint)

### Query Optimization
1. Cardinality estimation (histograms, sampling, ML-based)
2. Join ordering for graph queries
3. Index selection and access path planning
4. Cost-based vs. rule-based optimization
5. Adaptive query processing

---

## Storage and Indexing

### Canonical References
- ★ Robinson, I., Webber, J., Eifrem, E. "Graph Databases." *O'Reilly Media*, 2015. (Industry reference on native graph storage internals)
- ★ Sun, W. et al. "SQL Graph Resurgence: Is the relational database all you need?" *VLDB*, 2023. (Critical benchmark: DuckDB/SQL Server recursive CTE vs. native graph databases)
- ★ Besta, M. et al. "Slim graph: Practical lossy graph compression for approximate graph processing." *ACM TODS*, 2019.

### Graph Storage Layouts
1. Adjacency lists (linked lists, arrays)
2. Compressed Sparse Row (CSR) / Compressed Sparse Column (CSC)
3. Edge-centric storage (sorted adjacency)
4. Neighborhood compression (WebGraph, k2-tree)
5. Hybrid layouts (hot/cold separation)

### Index Structures
1. Vertex/edge property indexes (B-tree, hash)
2. Adjacency indexes (neighbor listing)
3. Full-text indexes (Lucene integration)
4. Spatial indexes (R-tree for geo-graphs)
5. Composite/graph-aware indexes (GRAIL, GraphBits)
6. Compressed graph indexes (k2-tree, LOUDS)

### Graph-oriented Database Internals
1. Write-ahead logging (WAL) for graph operations
2. Buffer management for graph workloads
3. Cache policies (vertex-centric, edge-centric)
4. Garbage collection for graph data

---

## Distributed Graph Processing

### Canonical References
- ★ Malewicz, G. et al. "Pregel: A system for large-scale graph processing." *SIGMOD*, 2010. (Seminal vertex-centric programming model)
- ★ Gonzalez, J.E. et al. "PowerGraph: Distributed graph-parallel computation on natural graphs." *OSDI*, 2012. (Vertex-cut partitioning and GAS model)
- ★ Gonzalez, J.E. et al. "GraphX: Graph processing in a distributed dataflow framework." *OSDI*, 2014. (Unification of graph and relational processing on Spark)
- ★ Zhu, X. et al. "Gemini: A computation-centric distributed graph processing system." *OSDI*, 2016. (State-of-the-art shared-memory + distributed hybrid)

### Graph Partitioning
1. Offline partitioning (METIS, KaHIP, LDG)
2. Streaming partitioning (HDRF, Fennel)
3. Vertex-cut vs. edge-cut strategies
4. Multi-level partitioning (coarse-to-fine)
5. Learned partitioning (GNN-based, RL-based)

### Distributed Architectures
1. Shared-nothing (Pregel, Giraph, GraphX)
2. Shared-disk / shared-memory
3. Distributed hash table (DHT) based
4. Master-worker vs. peer-to-peer
5. Cloud-native / serverless graph processing

### Distributed Query Processing
1. Query shipping vs. data shipping
2. Intermediate result management
3. Cross-partition join optimization
4. Distributed transaction protocols (2PC, OCC, hybrid)
5. Consistency models (sequential, causal, eventual)

### Graph Processing Frameworks
1. Vertex-centric (Pregel, Giraph)
2. Gather-Apply-Scatter (PowerGraph)
3. Subgraph-centric (Gemini, GraphX)
4. Block-centric (Blogel)
5. Asynchronous models (GraphChi, Ligra)

---

## Graph Algorithms and Analytics

### Canonical References
- ★ Page, L. et al. "The PageRank citation ranking: Bringing order to the web." *Stanford InfoLab*, 1999.
- ★ Brandes, U. "A faster algorithm for betweenness centrality." *Journal of Mathematical Sociology*, 2001.
- ★ Blondel, V.D. et al. "Fast unfolding of communities in large networks." *JSTAT*, 2008. (Louvain algorithm)
- ★ Traud, A.L. et al. "Social structure of Facebook networks." *Physica A*, 2012. (Community detection at scale)
- ★ Yan, X., Han, J. "gSpan: Graph-based substructure pattern mining." *ICDM*, 2002.

### Traversal and Path Queries
1. Breadth-first / depth-first search
2. Shortest paths (Dijkstra, A*, Bidirectional BFS)
3. All-pairs shortest paths (Floyd-Warshall, Johnson's)
4. Yen's K-shortest paths
5. Path enumeration with constraints

### Centrality and Importance
1. PageRank and variants (Personalized, HITS)
2. Betweenness centrality
3. Closeness centrality
4. Eigenvector centrality
5. Community-aware centrality

### Community Detection
1. Modularity optimization (Louvain, Leiden)
2. Label propagation
3. Spectral clustering
4. Infomap
5. Overlapping communities (BIGCLAM, DEMON)
6. Hierarchical community detection

### Graph Pattern Mining
1. Frequent subgraph mining (gSpan, FSG)
2. Motif counting and discovery
3. Graph summarization
4. Graph compression

### Other Core Algorithms
1. Connected components (union-find, BFS-based)
2. Triangle counting
3. Graph coloring
4. Maximum clique / independent set
5. Minimum spanning tree
6. Graph matching (exact/approximate)

---

## Graph Neural Networks (GNNs)

### Canonical References
- ★ Kipf, T.N., Welling, M. "Semi-supervised classification with graph convolutional networks." *ICLR*, 2017. (GCN — foundational message-passing architecture)
- ★ Hamilton, W.L. et al. "Inductive representation learning on large graphs." *NeurIPS*, 2017. (GraphSAGE — neighborhood sampling for scalability)
- ★ Veličković, P. et al. "Graph attention networks." *ICLR*, 2018. (GAT — attention-based neighbor aggregation)
- ★ Xu, K. et al. "How powerful are graph neural networks?" *ICLR*, 2019. (GIN — theoretical expressiveness limits of GNNs vs. WL test)
- ★ Wu, Z. et al. "A comprehensive survey on graph neural networks." *IEEE TNNLS*, 2021. (Broad survey of GNN architectures and applications)

### Message Passing Frameworks
1. GCN (Kipf & Welling, 2017)
2. GraphSAGE (Hamilton et al., 2017)
3. GAT (Veličković et al., 2018)
4. GIN (Xu et al., 2019)

### Scalable GNN Architectures
1. GraphSAGE (neighborhood sampling)
2. Cluster-GCN
3. GraphSAINT
4. Mini-batch training strategies
5. Distributed GNN training (DistDGL, PaSca)

### Heterogeneous and Temporal GNNs
1. Heterogeneous GNN (RGCN, HGT)
2. Temporal GNN (TGAT, TGN, EvolveGCN)
3. Knowledge graph embeddings (TransE, RotatE, ComplEx)

### GNN Applications in Graph Databases
1. Query optimization (learned cost models)
2. Index construction (learned indexes)
3. Graph partitioning (GNN-based)
4. Cardinality estimation
5. Anomaly detection in graph data

---

## Systems and Benchmarks

### Canonical References
- ★ Robinson, I. et al. "Graph Databases." *O'Reilly*, 2015. (Industry reference on native graph databases)
- ★ Angles, R. et al. "The LDBC social network benchmark." *VLDB*, 2019. (Definitive benchmark for graph OLTP)
- ★ Szárnyas, G. et al. "The LDBC social network benchmark: Business intelligence workload." *PVLDB*, 2022. (Graph OLAP benchmark)
- ★ Deutsch, A. et al. "TigerGraph: A native MPP graph database." *arXiv*, 2019. (System architecture paper)
- ★ Papailiou, N. et al. "Graph-aware, workload-adaptive SPARQL query caching." *SIGMOD*, 2015.

### Native Graph Databases
1. Neo4j (property graph, Cypher, Java)
2. TigerGraph (distributed, GSQL, C++)
3. Memgraph (in-memory, Cypher, C++)
4. NebulaGraph (distributed, nGQL, C++)
5. RedisGraph / FalkorDB (in-memory, Cypher, C)
6. AgensGraph (property graph + RDF, PostgreSQL-based)
7. Ultipa Graph (GPU-accelerated, C++)

### RDF Triple Stores
1. Apache Jena (TDB, Fuseki)
2. Virtuoso (OpenLink)
3. Blazegraph
4. GraphDB (Ontotext)
5. Stardog

### Graph Processing Frameworks
1. Apache TinkerPop (Gremlin)
2. Apache Giraph (Pregel-based)
3. GraphX / GraphFrames (Spark)
4. Apache Flink Gelly
5. JanusGraph (distributed graph, backend-agnostic)

### Benchmark Datasets
- LDBC Social Network Benchmark (SNB)
- Graph500 (breadth-first search, SSSP)
- SP2B (SPARQL Performance Benchmark)
- WatDiv (SPARQL benchmark, diverse query shapes)
- GTraph (graph transaction benchmark)
- LinkBench (Facebook social graph workload)
- TPCx-HS (Hadoop/Spark benchmark, graph queries)

### Performance Metrics
- **Throughput**: Queries per second (QPS), edges/sec processed
- **Latency**: Query response time (ms), p50/p95/p99
- **Scalability**: Speedup, scaleup on cluster size
- **Storage efficiency**: Compression ratio, bytes per edge
- **Concurrency**: Max concurrent queries, throughput under load
