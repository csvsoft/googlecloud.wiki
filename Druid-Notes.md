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

### Historical Node
Historical Nodes are the workhorses of Druid. 
They work with zookeeper to load the segments from deep storage.
Each historical node maintains its local segment cache to serve

## Broker
The Broker is the node to route queries to if you want to run a distributed cluster; it also maintain a local cache of segments.

## Middle Manager
The middle manager node is a worker node that executes submitted tasks. Middle Managers forward tasks to peons that run in separate JVMs. 

## Overlord
The overlord node is responsible for accepting tasks, coordinating task distribution, creating locks around tasks, and returning statuses to callers.

### Coordinator
The Druid coordinator node is primarily responsible for <span style="color:blue">**segment management and distribution**</span>
The Druid coordinator runs periodically.

More specifically, the Druid coordinator node communicates to historical nodes to load or drop segments based on configurations. The Druid coordinator is responsible for loading new segments, dropping outdated segments, managing segment replication, and balancing segment load.

## Deep Storage
Deep storage is where segments are stored, it supports HDFS, S3, Google Cloud Storage

## Metadata Store
Metadata store is used to store druid's metadata, MySQL/PostGreSQL

## Zookeeper
Druid uses zookeeper to manage cluster state.
* Coordinator leader election
* Overlord leader election
* Segment "publishing" protocol from Historical and Realtime
* Segment load/drop protocol between Coordinator and Historical

Indexing Service task management