# Apache Spark – Week 6 Assignment

## Overview

This repository contains my **Week 6 Apache Spark Assignment**, completed using **PySpark**. The project focuses on Spark Architecture, DataFrame operations, file handling, and performance optimization techniques for large-scale data processing.

---

## Objectives

- Understand Spark Architecture (Driver, Cluster Manager, Executors)
- Learn Lazy Evaluation and DAG execution
- Read and process CSV & Parquet files
- Perform DataFrame transformations and filtering
- Handle schema inference and data type casting
- Create derived columns
- Process null values efficiently
- Compare CSV and Parquet storage formats
- Build a simple Spark data processing pipeline

---

## Dataset

A custom dataset (`source.csv`) containing **1000 records** was used for this assignment.

**Key Columns**

- order_id
- user_id
- product_id
- category
- price
- base_price
- amount
- status
- region
- priority
- order_date

---

## Assignment Tasks

- Read CSV with `header=True` and `inferSchema=True`
- Filter records using multiple conditions
- Select required columns
- Rename columns
- Cast data types
- Create calculated columns
- Handle null values
- Convert CSV to Parquet
- Read Parquet files
- Save processed data as CSV
- Study Spark Architecture and execution concepts

---

## Project Structure

```text
Week6-Spark-Assignment/
│
├── README.md
├── WEEK_6_TASK.ipynb
│
├── data/
│   └── source.csv
│
└── path/
    └── to/
        ├── input/      # Parquet Output
        └── output/     # Filtered CSV Output
```

---

## Technologies Used

- Python
- Apache Spark (PySpark)
- Google Colab
- VS Code
- Git & GitHub

---

## Key Concepts Covered

- Spark Architecture
- Lazy Evaluation
- Directed Acyclic Graph (DAG)
- Transformations & Actions
- Predicate Pushdown
- CSV vs Parquet
- DataFrame API
- Performance Optimization

---

## Learning Outcomes

Through this assignment, I gained practical experience in building Spark DataFrame pipelines, working with different file formats, applying transformations, and understanding Spark's execution model for efficient big data processing.

---

## Author

**Sahil REWAR**  
**B.Tech – Artificial Intelligence**