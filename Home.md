Welcome to the GoogleCloutChallenge wiki!

Big query related stuff 



![image](https://user-images.githubusercontent.com/40376691/219867620-7f3a5e28-f90c-4d02-9b43-0b3ac4387eb0.png)

7 Cost Optimization Practices for BigQuery
1. Choose the right pricing model
2. Set Table Expiration for short-term tables



1. Choose the right pricing model

BigQuery offers several pricing models for computing which has a direct impact on the cost. In general, BigQuery offers 2 pricing models with some additions.

[On-demand pricing](https://cloud.google.com/bigquery/pricing#on_demand_pricing): You pay for the number of bytes processed by each query ($5 per TB). You can directly reduce costs by reducing the number of bytes that the query processes.

[Flat-rate pricing](https://cloud.google.com/bigquery/pricing#flat-rate_pricing): You pay for dedicated query processing capacity, measured in slots ($2000/month/100slots). You can reduce costs by making your queries run more efficiently to use fewer slots.

In terms of choosing pricing models, Google gives the [following suggestions](https://cloud.google.com/blog/products/data-analytics/choosing-bigquery-pricing):

If you are just getting started with small volume of data, on-demand pricing model is good for you. You only pay for what you consume and the slots scale to zero if you are not querying. This model is also preferred if you have scheduled workflows with a predictable amount of scanned data (e.g. use reloading window in the query), because you know exactly how much you are gonna pay.
As your data grows, the cost also increases correspondingly. If you start to have more heavy workflows or ad-hoc requests, you might want to switch to flex-rate pricing model. It makes sure that you don’t get surprised by an unoptimized ad-hoc query. This can happen if your BigQuery project is open to the entire organization including people who don’t necessarily understand all those SQL best practices.
On-demand pricing model and flex-rate pricing model are not mutually exclusive. BigQuery introduces Flex Slots which reserves slots for the short term. You can use it for cyclical workloads that require extra capacity or workloads that need to process a lot of data in a short time. (e.g. reporting pipeline that needs to run once per month, during the national holiday due to certain user activities, etc).
It’s always hard to say what is the right moment to switch to another pricing model. But if you feel you are paying too much (e.g. more than $10K/month), you can always do a POC for the new pricing model and switch it back if it doesn’t meet your expectations.


2. Set Table Expiration for short-term tables
BigQuery has two prices for the storage:

$0.02/GB for active storage including table or table partition that has been modified in the last 90 days.
$0.01/GB for long-term storage that hasn’t been modified in the last 90 days.
You can control storage costs by setting the [expiration time](https://cloud.google.com/bigquery/docs/managing-tables#updating_a_tables_expiration_time) for your tables or [default table expiration](https://cloud.google.com/bigquery/docs/updating-datasets#table-expiration) for your datasets and the [partition expiration](https://cloud.google.com/bigquery/docs/managing-partitioned-tables#partition-expiration) for partitioned tables. This can be useful in several situations:

You have many daily snapshot tables and only want to keep the recent X days data. Then you can set the expiration time to X days for each new snapshot table.
You have a playground dataset that only contains temporary data. Then you can set the default expiration time for the entire dataset to X days.
You have a table that is partitioned on day level and you only want the recent X days data. Then you can set partition expiration.

![image](https://user-images.githubusercontent.com/40376691/219868118-9f096c3f-2017-4d35-a276-809ee414528a.png)

This simple practice automatically cleans up idle tables and saves storage costs.

3. Partitioning & Clustering
[Partitioning](https://cloud.google.com/bigquery/docs/partitioned-tables) your data can help reduce the cost of processing queries as well as improve performance. You can partition a table using ingestion time or any timestamp and date column and choose daily, hourly, monthly, and yearly as the granularity. For huge tables, it’s recommended to apply required partition filter so users will be enforced to reduce the amount of scanned data.

For example, you partition a weather table that contains the daily weather data in the last 12 months. And the partition field is date with monthly granularity. When you search for the weather of 2022–08–01, BigQuery only scans the data in august partition. You only pay for data in that partition, not the entire table.

![image](https://user-images.githubusercontent.com/40376691/219868139-f049fe40-90f0-4f3d-945a-9487c2ce37ed.png)

On top of that, you can [cluster your table](https://cloud.google.com/bigquery/docs/clustered-tables) based on a maximum of four columns. BigQuery sorts the data in each partition based on the order of columns specified. When your query searches these columns, BigQuery only scans the relevant blocks of the partition.

For example, we add 3 clustering fields to the weather table: date , country and city. When I search for the weather of Germany in august, BigQuery will only scan one partition and limited blocks where Germany data can be found.

![image](https://user-images.githubusercontent.com/40376691/219868149-82c25dc7-9494-4b83-b54b-00b7d03d0891.png)

A pro tip is to use the columns that are more likely to be filtered as clustering fields. Besides, a partition field can also be a clustering field. In the weather table, date is partitioned on monthly granularity and is sorted in each partition on the day level. It will improve query performance as well as reduce the cost.

4. Use incremental table update
When you build a data pipeline, an important step is to ingest data into BigQuery. If the table is small, you can fully reload a table on a regular basis. But if the table is large, doing a full refresh each time is very expensive and time-consuming, a common practice is to perform incremental table updates.

For example, the source table receives new records every day and a daily scheduled query captures changes in the source table and updates the target table accordingly. Performing full refresh is clearly a waste of money because the old data doesn’t change.

A solution is to define a reloading window. To not miss any data from the source table, normally the reloading window is larger than the update frequency of the source table. Let’s say we have a 3-day reloading window. Every day, the query only selects the most recent 3-day data from the source table and stores it in a CTE or a staging table. Later, the query can use MERGE statement to update the target table.

The MERGE statement in this example means ‘if staging table contains records with new date that doesn’t exist in the target table, then insert the record, otherwise update the target table.’ In this case, ‘update the target table’ doesn’t actually change anything, it just overwrites it with the same data.

![image](https://user-images.githubusercontent.com/40376691/219868160-63854288-38e5-4e59-a441-aed7e343ca19.png)
Having a reloading window can drastically reduce the amount of data to scan. You can leverage this technique in your data pipelines.

5. Avoid SELECT * whenever you can + LIMIT 100 is an illusion
[BigQuery stores data in columnar format](https://cloud.google.com/bigquery/docs/storage_overview#:~:text=BigQuery%20stores%20table%20data%20in,very%20large%20number%20of%20records.), meaning it stores each column separately. It also means SELECT * is a very expensive way to query data. A simple tip is to only select columns that you need. You can always use SCHEMA and PREVIEW tab to see what the data looks like for free.

Also note that applying the LIMIT clause doesn’t save any penny. If you want to scan fewer rows, then apply partition filters.

![image](https://user-images.githubusercontent.com/40376691/219868180-06e72679-811a-475c-b542-5f4adee92b79.png)

6. ORDER BY or JOIN on INT64 columns
In BigQuery, it is cheaper and more efficient to join columns using INT64 instead of STRING data types. Here is an interesting article about [How Column Types Affects Join Speeds In Data Warehouses?](https://towardsdatascience.com/how-do-column-types-effect-join-speeds-in-data-warehouses-5ddd1933211e)

7. Use materialized view
To answer analytics questions, you need a complex query that combines a lot of data from different tables. Some popular questions can be asked many times and it is a waste of money to run the same complex query multiple times. BigQuery provides [materialized views](https://cloud.google.com/bigquery/docs/materialized-views-intro) that let you roll up the data in aggregated fact tables. It’s a precomputed view that periodically caches the result of a query for increased performance and efficiency.

Instead of retrieving the data from the base tables, materialized views read only detla changes from the base tables to compute up-to-date results. And it is generally faster and scans less data.

![image](https://user-images.githubusercontent.com/40376691/219868197-30104026-2742-478c-9b0c-7e4971ea8b19.png)


For example, the materialized view can be used to aggregate streaming data, pre-filter data, or pre-join data with small tables. According to BigQuery, the view is recomputed in the background when the base tables change so that it can return fresh data.




https://charlesreid1.com/wiki/GCDEC/BigQuery/Notes#Serverless_Data_Analysis_with_BigQuery



![image](https://user-images.githubusercontent.com/40376691/219867558-8ac94af4-5de1-4e34-8624-924d4464417a.png)

BigQuery SQL Optimization 2: WITH Temp Tables to Fast Results

