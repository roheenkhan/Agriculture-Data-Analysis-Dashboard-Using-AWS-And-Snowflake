# Agriculture Data Analysis Dashboard using AWS and Snowflake

## Project Overview

The Agriculture Data Analysis Dashboard is an end-to-end data analytics project developed using Amazon S3, Snowflake, and Microsoft Power BI.

The project focuses on analyzing agricultural data to understand the relationship between rainfall, temperature, humidity, crop yields, soil types, irrigation methods, seasons, and geographical locations.

Agricultural data is stored in Amazon S3, integrated with Snowflake for data loading and transformation, and finally connected to Power BI to create interactive dashboards and generate meaningful agricultural insights.

## Problem Statement

Agricultural productivity depends on several environmental and geographical factors, including rainfall, temperature, humidity, soil type, irrigation methods, and seasonal variations.

Analyzing these factors manually can make it difficult to identify patterns and understand their impact on crop production.

This project aims to transform raw agricultural data into meaningful insights using cloud-based data integration, SQL transformations, and interactive Power BI visualizations. It helps analyze environmental conditions, compare crop yields, and understand agricultural trends across different years, seasons, crops, and locations.

## Dataset Description

The agricultural dataset contains the following columns:

| Column | Description |
|---|---|
| Year | Agricultural data year |
| Location | Geographical location |
| Area | Agricultural land area |
| Rainfall | Rainfall measurement |
| Temperature | Temperature measurement |
| Soil Type | Type of soil |
| Irrigation | Irrigation method |
| Yields | Crop yield |
| Humidity | Humidity measurement |
| Crops | Crop category |
| Price | Crop price |
| Season | Agricultural season |

## Tools & Technologies Used

- **Amazon S3:** Cloud storage for uploading and storing agricultural datasets.
- **AWS IAM:** Created IAM roles and configured permissions for secure access.
- **Snowflake:** Cloud data warehouse for data integration, storage, querying, and transformation.
- **Snowflake SQL:** Used for data exploration, aggregation, filtering, and data transformation.
- **Storage Integration:** Configured Snowflake external storage integration with Amazon S3.
- **Microsoft Power BI:** Developed interactive dashboards and visualizations.

## Project Workflow

### 1. AWS S3 Configuration

- Created an Amazon S3 bucket to store the agricultural dataset.
- Uploaded the `data_season` dataset to the S3 bucket.
- Created an IAM role in AWS to provide secure access to S3.
- Configured the required permissions and trust policy.

### 2. Snowflake Storage Integration

Created a storage integration object to establish a secure connection between Snowflake and Amazon S3.

```sql
CREATE OR REPLACE STORAGE INTEGRATION PBI_Integration
TYPE = EXTERNAL_STAGE
STORAGE_PROVIDER = 'S3'
ENABLED = TRUE
STORAGE_AWS_ROLE_ARN =
'arn:aws:iam::825765422200:role/powerbi.role'
STORAGE_ALLOWED_LOCATIONS =
('s3://powerbi.project/')
COMMENT = 'Optional Comment';
```

Verified the integration configuration:

```sql
DESC INTEGRATION PBI_Integration;
```

### 3. Database and Table Creation

Created a Snowflake database and schema to organize agricultural data.

```sql
CREATE DATABASE PowerBI;

CREATE SCHEMA PBI_Data;
```

Created the agricultural dataset table:

```sql
CREATE TABLE PBI_Dataset (
    Year INT,
    Location STRING,
    Area INT,
    Rainfall FLOAT,
    Temperature FLOAT,
    Soil_Type STRING,
    Irrigation STRING,
    Yields INT,
    Humidity FLOAT,
    Crops STRING,
    Price INT,
    Season STRING
);
```

### 4. External Stage Creation and Data Loading

Created an external stage to access the dataset stored in Amazon S3.

```sql
CREATE STAGE PowerBI.PBI_Data.pbi_stage
URL = 's3://powerbi.project/'
STORAGE_INTEGRATION = PBI_Integration;
```

Loaded the agricultural dataset into Snowflake using the COPY INTO command.

```sql
COPY INTO PBI_Dataset
FROM @pbi_stage
FILE_FORMAT = (
    TYPE = CSV
    FIELD_DELIMITER = ','
    SKIP_HEADER = 1
)
ON_ERROR = 'CONTINUE';
```

Verified the loaded data:

```sql
SELECT * FROM PBI_Dataset;

LIST @pbi_stage;
```

### 5. Data Exploration Using Snowflake SQL

Performed initial data exploration to understand the dataset and identify patterns.

Operations included:

- Sorting records in ascending and descending order.
- Exploring agricultural data across different years.
- Grouping records by year.
- Understanding rainfall, temperature, humidity, and yield distributions.

Example SQL query:

```sql
SELECT Year, COUNT(*)
FROM PBI_Dataset
GROUP BY Year
ORDER BY Year;
```

### 6. Data Transformation Using Snowflake SQL

Created a separate copy of the original dataset to perform transformations without modifying the source table.

```sql
CREATE TABLE Agriculture AS
SELECT * FROM PBI_Dataset;
```

**Rainfall Transformation – Increased by 10%**

```sql
UPDATE Agriculture
SET Rainfall = 1.1 * Rainfall;
```

**Area Transformation – Reduced by 10%**

```sql
UPDATE Agriculture
SET Area = 0.9 * Area;
```

**Year Group Classification**

Created a new column to categorize years into groups.

```sql
ALTER TABLE Agriculture
ADD Year_Group STRING;
```

Year groups:

- Y1: 2004–2009
- Y2: 2010–2015
- Y3: 2016–2019

Example:

```sql
UPDATE Agriculture
SET Year_Group = 'Y1'
WHERE Year >= 2004 AND Year <= 2009;
```

Similar updates were performed for Y2 and Y3.

**Rainfall Group Classification**

Created a rainfall category column to classify rainfall levels:

- Low: 255–1200
- Mid: 1200–2800
- High: 2800–4103

These classifications help compare agricultural conditions across different rainfall ranges.

## Power BI Dashboard Features

Connected Power BI to Snowflake and imported the transformed agricultural dataset to develop interactive visualizations.

### 1. Rainfall Analysis

- Average Rainfall by Year.
- Average Rainfall by Season.
- Average Rainfall by Crop.
- Average Rainfall by Location.

### 2. Temperature Analysis

- Average Temperature by Year.
- Average Temperature by Season.
- Average Temperature by Crop.
- Average Temperature by Location.

### 3. Humidity Analysis

- Average Humidity by Year.
- Average Humidity by Season.
- Average Humidity by Crop.
- Average Humidity by Location.

### 4. Crop Yield Analysis

- Average Crop Yield by Year.
- Average Crop Yield by Season.
- Average Crop Yield by Crop.
- Average Crop Yield by Location.

## Key Insights

The dashboard is designed to identify:

- Rainfall variations across different years and seasons.
- Temperature and humidity patterns across agricultural locations.
- Crop yield differences across various crops and seasons.
- Relationships between environmental conditions and agricultural productivity.
- Differences in agricultural performance across geographical locations.
- The distribution of rainfall across low, medium, and high categories.

## Conclusion

The Agriculture Data Analysis Dashboard demonstrates an end-to-end cloud-based data analytics workflow by integrating Amazon S3, Snowflake, and Power BI.

Amazon S3 provides cloud storage, Snowflake enables secure data integration and SQL-based transformations, and Power BI converts the processed data into interactive visualizations.

The project provides a structured approach to analyzing agricultural trends and understanding how environmental and seasonal factors relate to crop productivity.

---

**Project Category:** Data Analytics | Cloud Data Engineering | Business Intelligence

**Technologies:** AWS S3 | AWS IAM | Snowflake SQL | Microsoft Power BI

**Author:** Roheen Masood Khan
