# Real-Time-Retail-Data-Platform-with-Fraud-Detection-Lambda-Architecture
Built a real-time retail data platform using Azure and PySpark with batch and streaming pipelines. Implemented Medallion/Lambda architecture and integrated ML-based fraud detection. Data is processed and stored in Snowflake for analytics. Currently improving scalability, performance, and model accuracy.

**Problem Statement :**

**Retail systems require:**
Real-time fraud detection to reduce financial risk
Accurate inventory tracking across multiple stores
Live analytics dashboards for monitoring business metrics

**Architecture:**

**The system follows a Lambda Architecture with three layers:**

Batch Layer: Processes historical data using Azure Data Factory and Databricks
Speed Layer: Processes real-time events using Event Hub and Spark Streaming
Serving Layer: Provides analytics via Snowflake and Power BI dashboards

As shown in the architecture diagram (page 3 of the project) , batch and streaming pipelines work together to provide unified analytics and real-time insights.

Data Pipeline
Batch Pipeline
Data ingestion from CSV/NDJSON sources into ADLS
Transformation using PySpark (Bronze → Silver → Gold)
Aggregated datasets loaded into Snowflake for analytics
Streaming Pipeline
Real-time ingestion using Azure Event Hub
Databricks Structured Streaming processes events
Fraud scoring and inventory updates applied in real time
Results stored in Snowflake for live dashboards

The data flow diagram (page 4) shows integration of batch and streaming pipelines.

**Data Processing:**
Bronze Layer
Raw data ingestion into ADLS
No transformation applied

**Silver Layer:**
Data cleaning and standardization
Null handling, deduplication
PII masking (email, phone, pincode)

**Gold Layer:**
Aggregations (sales by store, region, product)
Fraud feature engineering
Inventory health metrics

**Machine Learning (Fraud Detection):**
Model: Linear Regression for fraud score prediction
Features: Transactional, customer, product, and channel data
Model tracking and deployment using MLflow
Real-time inference applied in streaming pipeline

As described in the ML section (page 18) , the model predicts fraud probability and integrates directly into streaming workflows.

**Technology Stack:**
Processing: PySpark, Databricks
Streaming: Azure Event Hub
Orchestration: Azure Data Factory
Storage: Azure Data Lake Storage (ADLS)
Data Warehouse: Snowflake
ML: Scikit-learn, MLflow
Visualization: Power BI

**Key Features:**
Real-time fraud detection using streaming pipelines
Lambda Architecture (batch + speed layer integration)
Scalable distributed processing with Spark
Data privacy through PII masking
Live dashboards for sales, fraud, and inventory monitoring

**Current Work:**
Improving real-time fraud detection accuracy
Optimizing streaming pipeline latency and throughput
Enhancing data quality checks and monitoring
Exploring advanced ML models for fraud prediction

**Future Improvements:**
Deploy pipeline using Kubernetes / Azure AKS
Add anomaly detection models for inventory
Implement automated alerting system
Improve model performance using advanced algorithms
