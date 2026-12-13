# Lab: Generative AI for Data Science

## Overview

This repository contains workflows, analytical notebooks, and SQL scripts developed for the **Generative AI for Data Science** lab. The project evaluates structured prompt engineering, iterative code generation, defect diagnosis, and query optimization using Large Language Models (LLMs) across three applied data science scenarios:

1. **Retail Inventory Management:** Python algorithm generation, edge-case debugging, and stock-threshold automation.
2. **Website Analytics:** Prompt-assisted data cleaning, session metric aggregation, and exploratory analysis in Python.
3. **Customer Segmentation:** Analytical SQL generation and optimization utilizing Common Table Expressions (CTEs) and tie-aware percentile ranking, paired with visual reporting in Tableau Public.

---

## Project Scenarios

### 1. Retail Inventory Management (Python Generation & Debugging)
* **Objective:** Develop automated inventory monitoring logic to track stock depletion, evaluate reorder thresholds, and flag stockout risks across product SKUs.
* **Workflow:**
  * Authored constraint-bound prompts specifying input data structures, business rules, and expected edge-case behavior.
  * Audited initial LLM-generated Python functions to identify logical defects, boundary-condition errors, and data-type mismatches.
  * Refactored and validated corrected scripts against test cases covering zero-stock, negative-adjustment, and high-turnover scenarios.

### 2. Website Analytics (Data Wrangling & Metric Computation)
* **Objective:** Process raw web traffic logs to compute engagement, retention, and conversion metrics across acquisition channels.
* **Workflow:**
  * Utilized iterative prompting to build reproducible data-cleaning pipelines in `pandas` and `numpy` (handling missing timestamps, duplicate session identifiers, and malformed categorical fields).
  * Verified generated aggregation logic for session duration, bounce rate, and funnel conversion rates against manual baseline calculations.
  * Consolidated exploratory outputs into structured summary tables for downstream visualization.

### 3. High-Value Customer Segmentation (SQL Optimization)
* **Objective:** Identify top-performing customer cohorts based on transactional spend and behavioral metrics using relational SQL.
* **Workflow:**
  * Evaluated baseline LLM-generated SQL queries for readability, execution efficiency, and boundary accuracy.
  * Refactored nested subqueries into modular **Common Table Expressions (CTEs)** to isolate customer-level aggregations from ranking logic.
  * Implemented **tie-aware percentile ranking** (`PERCENT_RANK()` / window-based quantile filtering) to ensure customers with identical qualifying metrics at threshold boundaries are consistently included without arbitrary row truncation.
  * Exported segmented customer cohorts and summary metrics to **Tableau Public** for interactive dashboard presentation.

---

## Prompt Engineering & Validation Protocol

All LLM-assisted artifacts in this repository follow a four-stage verification lifecycle:

1. **Schema & Constraint Framing:** Prompts explicitly define table schemas, column data types, SQL dialect/Python library versions, and edge-case rules prior to code generation.
2. **Decomposition:** Multi-step analytical tasks are broken into isolated sub-prompts (ingestion, transformation, metric calculation, and validation) rather than monolithic single-shot requests.
3. **Deterministic Verification:** Generated Python functions are tested against boundary inputs, and SQL query outputs are audited for row-count preservation, null-handling behavior, and tie-boundary integrity.
4. **Refactoring:** Verified code is cleaned to eliminate redundant passes, hard-coded literals, and non-idiomatic constructs.

---

## Repository Structure

```text
generative-ai-data-science/
├── data/                        # Raw and cleaned datasets for inventory, web logs, and customer transactions
├── notebooks/
│   ├── 01_retail_inventory_debugging.ipynb
│   ├── 02_website_analytics_pipeline.ipynb
│   └── 03_customer_segmentation_sql.ipynb
├── sql/
│   └── customer_segmentation_optimized.sql
├── outputs/                     # Exported extracts prepared for Tableau Public
├── requirements.txt             # Python dependencies
└── README.md