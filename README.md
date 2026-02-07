Question 1: What is count of records for the 2024 Yellow Taxi Data?

    - SELECT COUNT(*) FROM `ny_taxi.yellow_tripdata_external`;
    - OUTPUT: 20332093


Question 2: Write a query to count the distinct number of PULocationIDs for the entire dataset on both the tables. What is the estimated amount of data that will be read when this query is executed on the External Table and the Table?
 
    - SELECT COUNT(DISTINCT PULocationID) FROM `ny_taxi yellow_tripdata_external`;
    - OUTPUT: 0 MB Estimated
    - SELECT COUNT(DISTINCT PULocationID) FROM `ny_taxi yellow_tripdata_regular`;
    - OUTPUT: 155.12 MB Estimated


Question 3: Write a query to retrieve the PULocationID from the table (not the external table) in BigQuery. Now write a query to retrieve the PULocationID and DOLocationID on the same table.
Why are the estimated number of Bytes different?

    - SELECT PULocationID FROM `ny_taxi.yellow_tripdata_regular`;
    - OUTPUT: 155.12 MB Estimated
    - SELECT PULocationID, DOLocationID FROM `ny_taxi.yellow_tripdata_regular`;
    - OUTPUT: 310.24 MB Estimated


Question 4: How many records have a fare_amount of 0?

    - SELECT COUNT(*) FROM `ny_taxi.yellow_tripdata_regular` WHERE fare_amount = 0;
    - OUTPUT: 8333

Question 5: What is the best strategy to make an optimized table in Big Query if your query will always filter based on tpep_dropoff_datetime and order the results by VendorID (Create a new table with this strategy)

    - CREATE OR REPLACE TABLE `terraform-project-485222 ny_taxi_yellow_tripdata_clustered` PARTITION BY DATE(tpep_dropoff_datetime) CLUSTER BY VendorID AS SELECT * FROM `ny_taxi.yellow_tripdata_external`;


Question 6: Write a query to retrieve the distinct VendorIDs between tpep_dropoff_datetime 2024-03-01 and 2024-03-15 (inclusive). Use the materialized table you created earlier in your from clause and note the estimated bytes. Now change the table in the from clause to the partitioned table you created for question 5 and note the estimated bytes processed. What are these values?

    - SELECT COUNT(DISTINCT VendorID) FROM `ny_taxi.yellow_tripdata_regular` WHERE tpep_dropoff_datetime BETWEEN '2024-03-01' AND '2024-03-15';
    - OUPUT: 310.24 MB Estimated
    - SELECT COUNT(DISTINCT VendorID) FROM `ny_taxi.yellow_tripdata_clustered` WHERE tpep_dropoff_datetime BETWEEN '2024-03-01' AND '2024-03-15';
    - OUPUT: 26.84 MB Estimated