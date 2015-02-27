## Overview
When a data set (CSV, Spreadsheet) is uploaded to the Web API, it is stored as a BLOB in the postgres DB as a row in the "ImportFile" table.  The "ID" of this row is passed as a parameter to a Celery "task" (RPC call), using a Redis notification queue.  This task is split up into "subtasks" that process 

The backend worker processes 

## Web API 
* create_dataset
* save_raw_data
* get_column_mapping_suggestions

## Matching Algorithm 
