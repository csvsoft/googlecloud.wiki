## What is Druid?
Druid is a data store designed for high-performance slice-and-dice analytics ("OLAP"-style) on large data set.

## Features
* Columnar storage format. 
* Massively parallel processing. 
* Realtime or batch ingestion. 
* Self-healing, self-balancing, easy to operate; no planned down time;
* Cloud-native, fault-tolerant architecture that won't lose data. (Deep storage copy)
* Indexes for quick filtering: CONCISE or Roaring compressed bitmap indexes 
* Approximate algorithms. Druid includes algorithms for approximate count-distinct, approximate ranking, and computation of approximate histograms and quantiles. 
* Automatic summarization at ingest time. Druid optionally supports data summarization at ingestion time.

## Architecture
![architecture](http://druid.io/docs/img/druid-architecture.png)

## Concept
### DataSource
 * Datasource is the like the table in relational database.
 * It is partitioned by time, optionally further partitioned by other attributes; each time range is called "chunck", each chunk is partitioned into "segement" , each segment is a file.
### Segment lifecycle
 * Starts off being created on the middlemanager, mutable
 * Building process involves
   *  Convert data into columnar format
   *  Build bitmap indexes
   *  Compress data
 * Commit the segment to deep storage, once committed, it becomes immutable;A metadata entry is created in the metasore



### Coordinator
The Druid coordinator node is primarily responsible for <span style="color:blue">**segment management and distribution**</span>
The Druid coordinator runs periodically.

More specifically, the Druid coordinator node communicates to historical nodes to load or drop segments based on configurations. The Druid coordinator is responsible for loading new segments, dropping outdated segments, managing segment replication, and balancing segment load.