# Multi-Signal Anomaly Detection

## Abstract

Detecting coordinated or fraudulent loan applications is challenging when individual applications appear normal but collectively exhibit suspicious patterns.

This project proposes a **multi-signal anomaly detection framework** that identifies potential anomalies by combining **text similarity, word-level similarity, and behavioral signals** such as IP addresses and page interaction logs.

By integrating multiple signals and modeling relationships between applications as a graph, the system identifies **collective anomalies** that may indicate coordinated activity.

---

## Problem Statement

Loan applications manipulated by brokers or automated systems often contain **repeated textual structures and similar behavioral patterns**.

Traditional anomaly detection methods typically focus on **individual anomalies**, but coordinated submissions often appear as **groups of highly similar applications** rather than isolated outliers.

This project addresses the problem by detecting **collective anomalies** through multi-signal analysis.

---

## Proposed Approach

The system combines **content-based signals** and **behavioral signals** to detect suspicious patterns.

### Content-Based Signals

- Text embedding similarity
- Word-level similarity patterns

### Behavioral Signals

- IP address similarity
- Page interaction logs

These signals are integrated to identify **clusters of applications that exhibit unusually similar characteristics**.

---

## System Pipeline

Loan Application Data
│
├── Text Processing
│ ├─ Sentence Segmentation
│ └─ Chunk Generation
│
├── Embedding Generation
│
├── Similarity Computation
│
├── Graph Construction
│
├── Community Detection
│
└── Multi-Signal Analysis
│
▼
Suspicious Pattern Detection


---

## Methodology

### 1. Data Preprocessing

Loan application text is cleaned and structured into a CSV format.  
Each application is treated as an independent data entry.

---

### 2. Sentence Chunking

Application texts are segmented into sentences and converted into overlapping chunks.

Configuration:

window size = 2
overlap = 1


This approach captures local semantic relationships within the text.

---

### 3. Text Embedding

Each chunk is converted into a dense embedding vector.

These embeddings enable semantic comparison between applications.

---

### 4. Similarity Computation

Pairwise similarity between applications is calculated using the dot product between embeddings.
similarity(row_i, row_j) = embedding_i · embedding_j

Applications with similarity above a threshold are considered related.

---

### 5. Graph Construction

A graph is constructed where:

- **Nodes** represent loan applications
- **Edges** represent high similarity relationships

This structure allows relationships between applications to be modeled effectively.

---

### 6. Graph Clustering

Community detection algorithms are applied to identify clusters of applications with strong internal similarity.

Clusters may indicate **coordinated or suspicious activity patterns**.

---

### 7. Multi-Signal Analysis

Beyond text similarity, additional signals are incorporated:

- word-level similarity
- IP address similarity
- page interaction behavior

Combining these signals improves detection of **coordinated anomalies across multiple dimensions**.

---

## Key Concept: Collective Anomaly Detection

Unlike traditional anomaly detection, which focuses on individual outliers, this project targets **collective anomalies**.

These occur when a **group of data points share abnormal similarity patterns**.

Examples include:

- coordinated submissions
- template-based applications
- automated text generation patterns

Graph clustering helps identify these abnormal groups.

---

## Potential Applications

This framework can be applied to domains requiring coordinated pattern detection:

- financial fraud detection
- spam or bot activity detection
- duplicate content detection
- coordinated behavioral analysis

---

## Keywords
Anomaly Detection
Collective Anomaly Detection
Graph Clustering
Text Similarity
Fraud Detection
Multi-Signal Analysis


---

## Future Work

Potential extensions include:

- temporal behavioral analysis
- graph neural networks for anomaly detection
- integration of additional behavioral metadata

---

## Repository Structure
data/
loan_application_data.csv

preprocessing/
text_cleaning.py
chunk_generation.py

embedding/
embedding_generation.py

similarity/
similarity_computation.py

graph/
graph_construction.py
community_detection.py

analysis/
anomaly_detection.py

---

## Summary

This project introduces a **multi-signal framework for detecting collective anomalies in loan applications** by combining textual similarity, behavioral signals, and graph-based clustering.
