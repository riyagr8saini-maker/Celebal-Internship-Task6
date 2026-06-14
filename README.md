# PySpark Architecture & Data Optimization Pipeline

## 📌 Objective
This repository demonstrates advanced Apache Spark data processing techniques, focusing on internal architecture (Driver, Executors, Cluster Manager), performance optimization, and efficient file formats. The pipeline handles data ingestion, schema enforcement, transformations, and writes optimized outputs while leveraging Spark's lazy evaluation and Catalyst Optimizer.

## 🛠️ Technologies Used
* **Language:** Python
* **Framework:** Apache Spark (PySpark)
* **Environment:** Google Colab / Jupyter Notebook
* **Storage Formats:** CSV, Parquet

## 🚀 Key Concepts Demonstrated
1. **Spark Architecture:** Managing the Driver and Spark Session to distribute workloads.
2. **Lazy Evaluation & DAG:** Utilizing Directed Acyclic Graphs (DAGs) to plan execution routes before triggering Actions.
3. **Schema Handling & Cleaning:** Explicitly casting data types and filtering null values for data integrity.
4. **Performance Optimization:**
   * **Predicate Pushdown:** Filtering data at the source level to minimize memory usage.
   * **Transformation Management:** Distinguishing between narrow transformations (e.g., `.filter()`) and wide transformations (e.g., `.groupBy()`) to minimize network shuffles.
5. **Optimized File Formats:** Transitioning data from row-based CSVs to highly efficient, columnar Parquet files for faster read/write speeds.

## 📂 Repository Structure
* `task6.ipynb` - The primary PySpark notebook containing the ETL pipeline and architectural implementations.
* `execution_results.txt` - Raw ASCII output tables confirming the success of the data transformations and aggregations.
* `brief_insights.md` - Theoretical documentation explaining Spark's execution modes, lazy evaluation, and the performance differences between CSV and Parquet formats.

## ⚙️ How to Run
1. Clone this repository to your local machine.
2. Upload `task6.ipynb` to Google Colab.
3. Upload your raw dataset (`.csv`) into the Colab session storage.
4. Run the notebook cells sequentially to execute the Spark pipeline and generate the optimized `.parquet` output.
