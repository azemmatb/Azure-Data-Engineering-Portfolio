# End-to-End ELT Pipeline on Azure (Data Factory · Azure SQL · Power BI)

**Author:** Bilal Azemmat · January 2026

---

## Why this project?

I built this project to practise a complete ELT chain on Microsoft Azure.
The goal was to start from raw files and end with a usable dashboard, with the whole process automated.

## Tech stack

* **Azure Data Factory:** orchestration and data copy
* **Azure SQL Database:** structured storage
* **Mapping Data Flow:** data cleansing (duplicates and NULL values)
* **Power BI:** final visualisation

## What I implemented

1. **Automation:** the pipeline runs automatically every morning at 08:00.
2. **Data quality:** customers without a city get the default value "Inconnue" (unknown), and duplicates are removed.
3. **Monitoring:** I receive an alert if the pipeline fails.
4. **Advanced SQL:** a stored procedure using `MERGE` handles the upsert (update if the row exists, insert if it is new) and keeps the data unique. See [`proc_stockee_upsert.sql`](proc_stockee_upsert.sql).

## Result

My Power BI dashboard connected to the SQL database:

![Power BI dashboard](Publication%20Power%20BI.png)
