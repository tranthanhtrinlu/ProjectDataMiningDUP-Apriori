# 🚀 DUP-Apriori: Efficient Frequent Itemset Mining with Duplicate Transactions

## 📌 Overview

This project presents an improved version of the classic **Apriori algorithm** used in **Data Mining** for mining **frequent itemsets** and **association rules**.

We propose a novel approach called **DUP-Apriori**, which optimizes performance by leveraging **duplicate transactions** in real-world datasets to reduce redundant computations.

---

## 🧠 Problem Statement

Frequent Itemset Mining is a core step in association rule mining.

Given a transactional dataset, the goal is to:
- Identify itemsets that appear frequently (based on `minsup`)
- Generate meaningful association rules (based on `minconf`)

However, the traditional **Apriori algorithm** suffers from:
- Multiple database scans
- High computational cost (exponential complexity)
- Inefficiency on large datasets

---

## 💡 Proposed Solution: DUP-Apriori

### 🔥 Key Idea

In real-world datasets, many transactions are **duplicated**.

Instead of processing each transaction individually:
- Group identical transactions
- Store their frequency using a new attribute: `dup`

👉 This allows computing support more efficiently without redundant scans.

---

## ⚙️ Algorithm Comparison

| Algorithm        | Key Idea                                  |
|----------------|-------------------------------------------|
| Apriori         | Classic BFS-based candidate generation     |
| NOV-Apriori     | Transaction reduction + bit representation |
| **DUP-Apriori** | Duplicate transaction aggregation         |

---

## 🚀 Performance Improvement

| Metric                  | NOV-Apriori | DUP-Apriori |
|------------------------|------------|------------|
| Transaction scans      | 18         | 10         |
| Reduction              | ❌         | ✅ ~44%     |
| Execution time         | Slower     | Faster     |
| Memory usage           | Higher     | Lower      |

👉 DUP-Apriori significantly improves performance, especially on datasets with **high duplicate ratios**.

---

## 🧪 Dataset

This project uses multiple datasets for evaluation:

### 📊 Real-world datasets
- **Kosarak** (UCI)
- **Retail dataset**

### 🧪 Synthetic datasets (IBM Almaden)
- T10I4D100K
- T40I10D100K

### 🛒 Online Retail Dataset
- 541,909 transactions
- Features include:
  - InvoiceNo
  - StockCode
  - Description
  - Quantity
  - InvoiceDate
  - UnitPrice
  - CustomerID
  - Country

---

## 📂 Project Structure
├── DUP_Apriori.ipynb # Main implementation (Python Notebook)
├── DUP-Apriori.docx # Research report
└── README.md # Project documentation


---

## ⚙️ Implementation Details

### Main steps:

1. Data preprocessing
2. Transaction transformation
3. Group duplicate transactions
4. Candidate generation (Apriori-style)
5. Support calculation using `dup`
6. Frequent itemset extraction
7. Performance comparison

---

## 📈 Visualization

The project includes:
- Support distribution visualization
- Duplicate transaction analysis
- Performance comparison charts (time & memory)
- Effect of different `minsup` values

---

## 🧮 Example

Original transactions:
T1: A B C
T2: A B C
T3: A C

After grouping:

(A, B, C): dup = 2
(A, C): dup = 1


👉 Faster support calculation with fewer scans.

---

## 📊 Key Insight

- DUP-Apriori performs best when:
  - Dataset has **high duplicate transaction ratio**

- Less effective when:
  - Data is highly unique (low duplication)

---

## 🏁 Conclusion

DUP-Apriori:
- Reduces redundant computation
- Improves runtime and memory usage
- Maintains correctness of frequent itemsets

👉 A practical optimization for frequent pattern mining in real-world datasets.

---

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Pandas
- Matplotlib / Visualization libraries

---

## 📚 References

- Agrawal & Srikant, 1994 - Apriori Algorithm
- UCI Machine Learning Repository
- IBM Almaden Synthetic Data Generator

---

## 👨‍💻 Authors

- Tran Thanh Tri
- Lam Chi Dung
- Pham Minh Quan
- Tran Thi Thuy Linh

---

## ⭐ Future Work

- Extend to distributed systems (Hadoop / Spark)
- Apply to large-scale Big Data environments
- Compare with DFS-based algorithms (FP-Growth)

---

## 📬 Contact

Feel free to reach out for discussion or collaboration!

---


