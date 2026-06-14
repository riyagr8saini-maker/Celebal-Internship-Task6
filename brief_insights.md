# Data Processing & Spark Architecture Insights

## 1. Spark Architecture & Execution Modes
Apache Spark operates on a distributed master-worker architecture:
* **The Driver:** The central controller that translates user code into tasks and maintains the Spark Session.
* **Cluster Manager:** Allocates physical resources (CPU/RAM) across the system.
* **Executors:** The worker nodes that carry out the actual data processing and store data in memory.

## 2. Lazy Evaluation & The DAG
Spark does not execute code immediately. When we apply transformations (like `.filter()` or `.withColumn()`), Spark simply builds a **Lineage Graph (DAG - Directed Acyclic Graph)**. It only executes the pipeline when an **Action** (like `.show()` or `.write()`) is called. This allows Spark's Catalyst Optimizer to find the most efficient execution plan before moving any data.

## 3. Performance Concepts: Pushdown & Shuffling
* **Predicate Pushdown:** By placing our `.filter()` conditions early in the pipeline, Spark smartly pushes this filter down to the data source, reading only the necessary rows from the disk and saving massive amounts of memory.
* **Narrow vs. Wide Transformations:** * *Narrow transformations* (like renaming columns or casting types) are fast because they happen entirely on a single partition without moving data. 
  * *Wide transformations* (like `.groupBy()`) require a **Shuffle**, meaning data must be physically moved and reorganized across the network between different Executors.

## 4. Optimized File Formats: CSV vs. Parquet
* **CSV:** A simple, human-readable row-based format. It is slow for large datasets because it requires parsing text, handling quotes/escapes, and inferring schemas on every read.
* **Parquet:** A highly optimized, machine-readable **columnar** storage format. It stores schema natively, compresses data efficiently, and allows Spark to read only the specific columns it needs, drastically improving query speed and reducing storage space.