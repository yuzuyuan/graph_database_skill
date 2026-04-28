# Domain-Specific Method Categories

## Graph Data Models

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
