# Azure 
## Ingestion 
### Data Flows
Mapping data flow - visualy designed
Data Wrangling utilizes Power Query


### Azure data Factory
It is a data pipeline and orchestrator.
Core concepts:
- Pipeline
    - Logical grouping
    - Perform tasks
- Activity
    - Processing steps in pipelines
    - 3 types of activities
        - data movement
        - data transformation
        - control
- Datasets:
    - data structures within data stores
    - where data you need for inputs or outputs lives
- Linked services:
    - connections string needed to connect to data

Cleansing data 
It is analasing to clean up data:
- Data Quality Services (DQS)
- Clean Missing Data Module (in Azure Machine Learning)
- Mapping data flows in Data Factory

Shreding JSON
Parsing JSON into SQL Database by T-SQL INSERT statements

Encoding and decoding
For example to UTF-8.
We can use:
- Copy Activity
- Azure Function

Error handling
Continue on error:
- transaction commit
- output reject data
Conditional split:
- custom logic

Normalizing and Denormalizing values

Performing Data Exploratory Analysis
Initial investigation of data
We can use Azure Data explorer

## Store  
### Azure Data Lake Gen2
It is Azure Blob
Two Types of data: Structured - SQL and Unstructured - NoSQL.
For Data Lakes in Blob we need hierachical Namespace
Zones for store data:
1 RAW - ingest raw data 
2 Processed - place data after processing
3 Curated - the data prepared for specific usage or users

To create:
- Create Azure Storage Account with datalake and hirarchical namespaces enabled

Folder structure:
- Zones:
    - Landing - raw data
    - Staging - preprocesed data
    - Curated - transformed into consumable data sets
    - Production - easy access point for consumers
    - Experimental - a sandbox for data scientists
- Folder:
    - Simple
    - Appropriately granular
    - Thoughful partitioning
    - Group similar items
Example: \Raw\DataSurce\Entity\YY\MM\DD\file.parquet
Sensativity level can be additional: general, user data, etc: \Raw\General\DataSoure  \Staging\Sensative

File types:
- Avro row-based storage
- Parquet - column-based storage
- ORC - clumnar storage but has stripes. Has ACID properties

Partitioning
Imporves scalability, performance, security, availability, cost savings
Strategies:
- Vertical - distribute data according to its pattern of use
- Functional - aggregate data by purpose within a bounded context

Azure Synapse is massive parallel processing. By default, 60 distributions. 100 partitions x 60 distributions = 6000 Partitions
Best practices:
- Be focused - scope queries to as few partitions as posible. Avoid cross-partition joins or transactions
- Utilize partition operations - use partitio switching, mergins
- Don't Over-Partition - generaly, you want 10s ot 100s of partitions, not 1000s. Each scenario will be different

Distributing data
60 databases or distributions.
Types:
- Round-robin - random fasiot
- Hash distribution - data distributed deterministically by using a hash function
- replicated - a full copy of the table is replicated to every Compute Node

Archiving:
- hot frequent access - staging data
- cool store at least 30 days - short-term data
- archive store at least 180 days - long-term backup

Pruning
Dynamic File pruning(DFP):
- spark.databrick.optimazer.dynamicPartitionPuring Default: true
- spark.databrick.optimazer.deltaTablesSizeThreshold Default: 10 000 000 000 (10 GB)
- spark.databrick.optimazer.deltaTablesFilesThreshold Default: 10

Compressing
Types:
- rowstore
    - row compression
    - page compression
- columnstore
    - columnstore compression
    - columnstore archival compression

Sharding
Strategies:
- lookup
- range
- hash

Data redundancy
**LRS** - localy redundant storage
**ZRS** - zone redundant storage
**GRS** - geo redundant storage
**GZRS** - geo-zone redundant storage
**RA-GRS** - read-access geo-redundant storage
**RA-GZRS** - read-access geo-redundant storage

## Transformation   
### External transformations in Azure Data Factory
HDInsight Hive Activity
HDInsight Pig Activity
HDInsight MapReduce Activity
HDInsight Streaming activity
HDInsight Spark Activity
ML Studio (classic) Activities
Stored Procedure Activity
Data Lake Analytics U-SQL Activity
Azure Synapse Notebook Activity
Databricks Notebook Activity
databricks Jar Activity
Databricks Python Activity
Custom .NET Activity

### Transact-SQL T-SQL
It can be utilized within Azure Machine Learning using the Apply SQL Transformation module.

### Azure Synapse Pipelines
It is similat with Data Factory and built on the same technologies.
It can monitor Spark Jobs but don't have Azure Monitoring Integration
Mostly for analytics

### Azure Databricks  
ETL Tool
3 main functions:
- Databrick SQL
- Databrick Data Engineering
- Databrick Machine Learning

Databrick Data Engineering
Clusters: Group of compute resources
    - Workspaces: The cabinets
    - Notebooks: The folders
    - Cells: Individual pieces of code
    - Libraries: Packages or modules
    - Tables: Storage for structured data

### Azure Synapse Analytics
It is SQL
Data Integration, Enterprise Data Warehousing, and Big data Analytics.
Core concepts:
- Ingest:
    - Data Factory
- Store:
    - Data Lake
    - BLob Storage
    - SQL Database
- Prep and Train:
    - Databrick
    - Azure Machine Learning
- Model and Serve:
    - SQL Data Warehouse

## Batch
Batch is cheaper than Streaming, has better transformation options, and data consistency.


## Streaming  
### Azure Stream Analytics
Core concepts:
- Input:
    - Even hub
    - IOT Hubs
    - Blob Storage
- Query:
    - Transformation
- Output:
    - Store and save results

Additionally could be
- Windowing:
    - Sliding
    - Tumbling
    - Hopping

# Tips & Tricks