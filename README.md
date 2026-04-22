# airflow-s3-snowflake-pipeline
Production-style Apache Airflow pipeline that uploads data to AWS S3 and loads it into Snowflake using Dockerized orchestration.
Architecture 
Local files / generated data
        ↓
Airflow DAG
        ↓
Amazon S3 (free-tier bucket)
        ↓
Snowflake stage
        ↓
Snowflake table

**Tools used:**
Apache Airflow
Amazon S3
Snowflake
Python

**Project structure layout**

airflow_s3_snowflake_project/

├── dags/
│   └── s3_to_snowflake_dag.py
│
├── scripts/
│   └── generate_sample_data.py
│
├── requirements.txt
├── docker-compose.yaml
└── README.md
