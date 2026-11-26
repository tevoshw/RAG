# RAG

## 1. What RAG is, and why we use it

**RAG (Retrieval-Augmented Generation)** joins a **retrieval** system with an **LLM (Large Language Model)**.

The model still writes the answer. Before it writes, the system searches an external collection of documents and puts the relevant pieces into the prompt. The model then answers from that supplied text, not only from what was stored in its weights during training (**parametric knowledge**).

We use RAG to **cut down hallucination** on questions the model was never reliably taught: private documents, recent facts, and exact policies. We also use it so that knowledge can change by updating the documents, without retraining the model.

**Basic flow:**

1. The user asks a question (the **query**).
2. The system searches a database for the most relevant passages (**retrieval**).
3. Those passages become **context** and are inserted into the prompt (**augmentation**).
4. The LLM writes the answer using that context (**generation**).

Analogy: an open-book exam. The student may still remember the subject, but they look up the exact passage before they write.

## 2. What a hallucination is

A **hallucination** is an answer that sounds fluent and confident, but is false, invented, or not supported by a real source.

Training teaches the model which tokens tend to follow which other tokens. It does not give the model a checked database of facts, and it does not give the model a reliable signal for "I do not know this." At generation time the model only continues the text in a likely way.

So when the question asks for a fact that was missing, rare, or outdated in training, the model still produces a complete sentence. That sentence can be a plausible invention: a policy that does not exist, a date that was never published, a citation that was never written. The model was trained to speak; it was not trained to know that particular fact. The gap is filled with text that only *looks* like knowledge.

## 3. How RAG reduces that

RAG does not make the model honest by itself. It changes what the model is allowed to see at answer time.

1. The question is turned into a search.
2. The search returns passages that actually exist in your documents.
3. Those passages are placed in the prompt, next to the question.
4. The model is asked to answer from those passages.

The fact no longer has to live in the weights. It is written in the prompt, so the model can copy, paraphrase, and stay inside it. If the refund policy for 2024 is in the retrieved page, the model can use that page instead of inventing a policy.

RAG fails open when retrieval fails: the right chunk is missing, the wrong chunk is retrieved, or the model ignores the context and falls back to parametric memory. The mechanism that helps is still the same: **put the source in the prompt before generation.**

## 4. Stages of a RAG pipeline

Every RAG system passes through the same three stages. What changes from one design to another is how each stage is implemented. We will study the techniques inside each stage later. For now, the map is:

### 1. Pre-retrieval

Work done **before** the search. The raw question is rewritten, expanded, split, or turned into a hypothetical answer so the search has a better chance of hitting the right chunks.

### 2. Retrieval

The search itself. The prepared query is compared with stored chunks, and the closest chunks are returned. This stage branches into dense, sparse, and hybrid search, and into the distance metrics below.

### 3. Post-retrieval

Work done **after** the search and **before** generation. The retrieved list is reranked, deduplicated, compressed, or filtered. The pipeline does not "stop when the answer looks right." It applies rules that were fixed in advance: how many chunks, which score cutoff, which filters.

## 5. Vector databases

### Database

A **database** is an organized store you can insert into and query later. A **vector database** stores **embeddings**: lists of numbers that represent the meaning of a text. A query is embedded with the same model, and the database returns the stored vectors closest to that query vector.

### Chunk

A **chunk** is one piece of a source document: a paragraph, a sliding window of tokens, a page section. The document is split before indexing because a whole PDF is too large and too mixed to embed as one vector. Each chunk is stored as:

- the vector (the embedding),
- the original text,
- metadata (source file, page, collection, date).

Search returns chunks, not whole documents. Those chunks are what later enter the prompt.

### Collection

A **collection** is a named group of chunks that share the same setup: same embedding dimension, same distance metric, same indexes. One vector database holds **many collections**. They are separated on purpose: a product manual does not sit in the same collection as a legal archive, and two embedding models do not share one index, because their vectors are not comparable.

A collection plays the role a **table** plays in a relational database. The database is the server (or the project). Each collection is one table. Each chunk is one row. The vector, the text, and the metadata are the columns.

| Relational database | Vector database |
| --- | --- |
| Database / schema | Vector database |
| Table | Collection |
| Row | Chunk (point / record) |
| Column | Vector, text, metadata |

### Systems you will see

- **Pinecone** — managed vector database, hosted.
- **ChromaDB** — embedded or client/server vector store, common in local prototypes.
- **Qdrant** — vector database with payload filters, dense indexes, and sparse indexes.

## 6. How a vector database is structured: indexes

### What an index is

An **index** is a data structure that organizes vectors so a query can find neighbors without a design that is naive for the collection size. The chunks remain the data. The index is only a way of arranging their vectors for search.

A collection is created with an index configuration: vector size, distance metric, and algorithm. Two collections in the same database can use different index configurations. Vectors from one collection are never searched through the index of another.

### More than one index on one collection

A collection can hold **more than one index** over the same chunks. Typical case: one **dense** index (semantic embeddings) and one **sparse** index (keyword-style vectors) so the same records support hybrid search. Another case: two vector fields on each chunk, each with its own index.

The chunks are not copied into separate collections. Each index is a separate organization of the vectors that belong to that collection.

### If a collection has two indexes, do all chunks follow both?

The chunks follow **every index that was built for that collection**, as long as the chunk has the vector that index expects.

- Same records. Different organization.
- A dense index and a sparse index do not store the same list of numbers. Each chunk carries one dense vector and one sparse vector, and each index organizes its own vector.
- A chunk inserted into the collection is added to each of those indexes. You do not assign half the chunks to index A and half to index B.
- A chunk that is missing a vector (no sparse weights, for example) cannot enter the index that requires that vector. Every complete chunk is in all of the collection's indexes.

So two indexes do not mean two different memberships. They mean two ways of organizing the same set of chunks.

## 7. Search metrics

A **search metric** is the function that scores how close the query vector is to a stored vector. The index is built for one metric; mixing metrics after the fact does not preserve neighbor order. Names only, for now:

- **Cosine similarity** — compares the angle between two vectors. Length is ignored.
- **Dot product** — compares angle and magnitude together.
- **Euclidean distance (L2)** — straight-line distance between the two points.
- **Manhattan distance (L1)** — sum of absolute differences on each dimension.

Cosine and dot product are usually ranked **higher is closer**. L2 and L1 are ranked **lower is closer**.

## 8. Families of indexes

These are the families. The concrete algorithms (Flat, HNSW, IVF, sparse) come in the next section.

- **KNN (k-nearest neighbors), exact** — the *k* stored vectors that truly are the closest under the metric. The usual structure is a **flat** list: every vector is compared with the query. The result is exact. Cost grows in a straight line with the number of chunks.
- **ANN (approximate nearest neighbors)** — a structure (a graph, clusters, trees) that visits a small part of the collection and returns neighbors that are very close, not always the exact closest. Used when an exact scan is too slow. **HNSW** and **IVF** are the ANN algorithms we study below.
- **Sparse** — an index over **sparse vectors**, where almost every dimension is zero (BM25, SPLADE, and similar). The index stores, per dimension, the list of chunks that are non-zero there, and the query only touches dimensions it actually uses. This is the keyword side of hybrid search. It is not the same structure as a dense HNSW graph.

## 9. Algorithms

### Flat (exact KNN)

Flat is the exact index. There is no graph and no shortcut.

The vectors of the collection sit in one **list**, stored contiguously, position after position. A search **walks that list from the first vector to the last**, in order, without skipping:

1. Embed the query.
2. Take the next vector in the list.
3. Compute the metric (cosine, dot product, or L2) between the query and that vector.
4. Keep a small set of the *k* best scores seen so far.
5. Repeat until the list ends.
6. Return those *k* vectors.

Because every vector is scored, the *k* results are the true nearest neighbors. Nothing is missed by a bad graph edge. The price is the continuous scan: time is proportional to the number of chunks. Flat is the right index for small collections, and it is the baseline that ANN methods are measured against.

### HNSW

**HNSW (Hierarchical Navigable Small World)** is an ANN index. The vectors are nodes in a **stack of graphs**, called layers. Search jumps along edges toward the query instead of reading the whole list.

**Layers**

- **Layer 0** is the bottom. **Every** chunk has a node there, with edges to nearby vectors. This is the layer that can actually return a neighbor.
- **Upper layers** hold fewer and fewer nodes. A node that exists on layer *L* also exists on every layer below *L*. Edges on a high layer are long: they connect vectors that are relatively close among the small set of nodes that reached that layer. Those edges are highways across the collection.
- How high a new node climbs is random, with a sharply decreasing probability. Most nodes live only on layer 0. Very few reach the top. The distribution is the same idea as a skip list.

Each layer is its own graph. There is no edge that leaves layer 2 and arrives on layer 1. The layers meet only because the same vector is a node on every layer it belongs to.

**Entry point**

The index keeps an **entry point**: a node that sits on the current top layer. Search always starts there.

**How a search walks down**

1. Start at the entry point, on the top layer.
2. Look at that node's neighbors on **this layer only**. Move to the neighbor closest to the query.
3. Repeat until no neighbor on this layer is closer than the node you are on. The search is stuck in a local minimum of this layer. The upper graph has nothing more to offer, so this layer is left behind.
4. The node where you stopped **becomes the entry point of the layer below**. You drop one layer, using that same vector, and greedy search starts again on the denser graph.
5. This continues until layer 0. On layer 0 the search keeps a wider candidate list (`efSearch`) and returns the *k* closest candidates it found.

Upper layers are used only to arrive in the right region. Layer 0 does the fine search. Because high layers are sparse, a few hops cross a large collection. Because the result comes from a partial walk, a nearer vector on the other side of the graph can be missed. That is the approximation.

**How a new vector can become the entry point**

Insertion uses the same top-down walk:

1. Draw the new node's maximum layer *l*.
2. Start at the current entry point and greedy-search downward.
3. On layers **above** *l*, the node does not exist. The walk only finds the closest node, and that node is the door into the next layer.
4. From layer *l* down to layer 0, the new node is inserted. It is linked to its nearest neighbors on that layer (about *M* links), and those neighbors may drop one of their older links so the graph stays sparse and navigable.
5. If *l* is **higher than the top layer that exists today**, the new node is now the highest node in the index. It **replaces the entry point**. Later searches start from this node, because it is the one that sits on the new top layer.

If the new node's layer is lower than the current top, the entry point does not change. The new node is simply linked into the layers it reached, from *l* down to 0.

### IVF (Inverted File)

**IVF** is the other common ANN index. The same idea is also written **IF** (inverted file). It does not build a graph. It splits the collection into groups and only reads the groups near the query.

**Build**

1. Pick a number of groups, `nlist`.
2. Run k-means on the vectors. Each centroid is the center of one group. The groups are Voronoi cells: every point in space belongs to the nearest centroid.
3. Assign every chunk to its nearest centroid.
4. Store one **inverted list** per centroid: the chunks that fell into that cell. In **IVF-Flat**, the list keeps the original vectors, so the distance computed inside a list is exact.

The "inverted" part is the layout. You do not start from the chunk. You start from the centroid, and the centroid points at the list of chunks inside it. Same shape as a keyword inverted index (term → documents), with centroids in the role of terms.

**Search**

1. Embed the query.
2. Compare the query only with the centroids, a short list.
3. Open the `nprobe` closest cells. `nprobe = 1` reads a single list. A larger `nprobe` reads the neighboring cells too.
4. Scan those lists the way Flat scans the whole collection: score every vector in the opened lists, keep the best *k*.
5. Cells you did not open are ignored.

The approximation is **which cells you open**, not the math inside them. A true neighbor that k-means placed in a cell just outside the probed set is missed. Raising `nprobe` finds more of those neighbors and costs more, until `nprobe = nlist` and the search has become a flat scan.

IVF is a good fit when the collection is large, inserts can be batched into the lists, and you can tune `nlist` and `nprobe` instead of maintaining a graph.

### Sparse

A **sparse** index is for vectors that are almost all zeros. A dense embedding of size 768 has a number in every position. A sparse vector has a size in the tens of thousands (one dimension per token) and only a handful of non-zero weights. BM25 and SPLADE produce this kind of vector.

The structure is an inverted list per dimension:

- Dimension "refund" points at the chunks where that weight is non-zero, with the weight.
- The query also has only a few non-zero dimensions.
- Search walks **those** lists, adds up the matching weights (a dot product), and returns the *k* largest scores.
- Dimensions the query does not use are never read.

That is the whole shortcut. There is no layer graph and no centroid probe. Overlap on shared terms is what ranks the chunks, which is why a sparse index is the lexical half of hybrid search, next to a dense HNSW or IVF index on the same collection.
