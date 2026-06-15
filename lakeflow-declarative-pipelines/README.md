# Advanced Techniques for Lakeflow Spark Declarative Pipelines

| Field           | Details       | Description                                                                 |
|-----------------|---------------|-----------------------------------------------------------------------------|
| Duration        | 240 minutes   | Estimated duration to complete the lab(s). |
| Level           | 300 | Target difficulty level for participants (100 = beginner, 200 = intermediate, 300 = advanced). |
| Lab Status      | Active | See descriptions in main repo README. |
| Course Location | N/A           | Indicates where the lab is hosted. <br> - **N/A** - Lab is only available in this repo. <br> - **Course name** - Lab has been moved into a full Databricks Academy course. |
| Developer       | Peter Styliadis, Samarth Goel | Primary developer(s) of the lab, separated by commas.  |
| Reviewer        | Aleksandra Chashchina, Tomasz Bacewicz, Isaac Gritz  | Subject matter expert reviewer(s), separated by commas.|
| Product Version         | N/A          | Specify a product version if applicable If not, use **N/A**. | 
---

## Description  
This folder provides a growing collection of **lecture notebooks**, **follow-along demonstrations**, and **hands-on labs** focused on **Advanced Techniques for Lakeflow Declarative Pipelines**.

This advanced course provides experienced data engineers and architects with comprehensive hands-on experience implementing complex streaming data pipelines using Lakeflow Spark Declarative Pipelines (SDP). Through practical demonstrations and real-world scenarios, learners will master advanced patterns for multi-source ingestion, data quality enforcement, change data capture automation, and cross-platform analytics integration.

The course emphasizes enterprise-scale architectures including medallion patterns, liquid clustering optimization, Iceberg compatibility, automated CDC processing, and advance data quality check and expectation. Each module builds upon previous concepts while introducing sophisticated techniques for handling complex data engineering challenges in production environments.


## Learning Objectives
- Design and implement multi-flow ingestion architectures that consolidate data from multiple sources with different formats into unified streaming tables while handling schema conflicts and data quality issues
- Build advanced multiplex streaming pipelines that demultiplex single data streams into domain-specific tables using VARIANT data types and automated event routing with Delta sinks and Iceberg compatibility
- Implement automated Change Data Capture (CDC) with SCD Type 2 patterns using AUTO CDC INTO functionality to maintain complete historical records while processing inserts, updates, and deletes with comprehensive data quality constraints
- Optimize pipeline performance and governance through liquid clustering, materialized views, incremental processing, and Unity Catalog integration including tagging strategies and cross-platform analytics enablement
- Apply enterprise-scale data engineering patterns including medallion architecture implementation, streaming checkpoint management, pipeline monitoring, and production-ready error handling across complex multi-domain data landscapes

## Requirements & Prerequisites

Before starting this lab, make sure you have:
- A **Databricks workspace** with **Serverless V4** compute enabled  
- **Write access** to a catalog you own in **Unity Catalog**  
- Access to the **Databricks Marketplace** with permission to install datasets  
- Working knowledge of **Lakeflow Spark Declarative Pipelines**, including:
  - Building streaming tables and materialized views using the multi file editor
  - Implementing CDC SCD Type 1 with `AUTO CDC INTO`
  - Defining and validating data quality expectations
  - Prior completion of the Databricks Academy course *Build Data Pipelines with Lakeflow Spark Declarative Pipelines*
- **Intermediate SQL skills**, including aggregations and window functions

## Contents  
This repository includes: 
- **1 Lecture - Introduction to Multi Flows, Expectation and Liquid Clustering in SDP**
- **2 Demo - Multi Flow Data Pipeline with Liquid Clustering and Data Quality** follow along training demonstration
- **3 Lecture - Introduction to Multiplex Streaming, Delta Sinks and  Iceberg Reads**
- **4 Demo - Multiplex Streaming SDP with Delta Sinks and Iceberg Reads** follow along training demonstration
- **5 Lecture - Change Data Capture (CDC) Review** lecture notebook 
- **6 Demo - Automating SCD Type 2 with AUTO CDC in Lakeflow Spark Declarative Pipelines** follow along training demonstration
- **7 Lecture - Advanced Data Quality Checks and Expectations in SDP**
- **8 Demo - Advanced Data Quality Check and Expectation in SDP** follow along training demonstration
- **9 Lab - Building Multi-Source Ecommerce Pipeline with SDP** 
- Images and supporting materials


## Getting Started  
1. Open any of the notebooks on a topic you want to learn and follow along.
