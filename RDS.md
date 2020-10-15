* RDS is not serverless, exception Aurora
* Serverless Aurora doesn't have cluster, there no read_replicas, multiA-Z
* Engine options
  * Amazon Aurora
    * MySQL and PostgreSQL compatible
    * Up to 5 times the throughput of MySQL and 3 times the throughput of PostgreSQL
    * Up to 64TB of auto-scaling SSD storage
    * 6-way replication across three Availability Zones
    * Up to 15 Read Replicas with sub-10ms replica lag
    * Automatic monitoring and failover in less than 30 seconds
  * MySQL
    * Supports database size up to 64 TiB.
    * Supports General Purpose, Memory Optimized, and Burstable Performance instance classes.
    * Supports automated backup and point-in-time recovery.
    * Supports up to 5 Read Replicas per instance, within a single Region or cross-region.
  * MariaDB
    * Supports database size up to 64 TiB.
    * Supports General Purpose, Memory Optimized, and Burstable Performance instance classes.
    * Supports automated backup and point-in-time recovery.
    * Supports up to 5 Read Replicas per instance, within a single Region or cross-region.
    * Supports global transaction ID (GTID) and thread pooling.
    * Developed and supported by the MariaDB open source community.
  * PostgreSQL
    * High reliability and stability in a variety of workloads.
    * Advanced features to perform in high-volume environments.
    * Vibrant open-source community that releases new features multiple times per year.
    * Supports multiple extensions that add even more functionality to the database.
    * Supports General Purpose, Memory Optimized, and Burstable Performance instance classes.
    * The most Oracle-compatible open-source database.
  * Oracle
  * Microsoft SQL Server
  
* Web Service Data API
  * Enable the SQL HTTP endpoint, a connectionless Web Service API for running SQL queries against this database.
  * When the SQL HTTP endpoint is enabled, you can also query your database from inside the RDS console (these features are free to use).
  * Need to use Secret Manger to provide access
  * Database SQL query can be excuted using CLI, API without connected to database
  
* RDS Multi-AZ
  * For high availability and a more resilient DR strategy.
  * Automatic Failover

* Database Performance Tuning
  * Quickly assess load on your DB and take faster action with an easy-to-use performance dashboard using RDS Performance Insights, at no additional cost.

* RDS Read replicas
  * Elastically scale out beyond the capacity constraints of a single DB instance for read-heavy database workloads.

* Aurora Global Database
  * For low-latency reads and fast global disaster recovery.
  
* Query
  * In UI query can be run
  * For this Data API has to be enabled
  
* Add region

* Take Snapshot

* Restore DB Cluster/ Restore to Point-in-time

* Set capacity

* restoring from S3

* Performance Insights
  * Database performance dashboard designed to help customers quickly assess performance on their relational database workloads and guide customers as to when and where to take action.
  
* Restore Snapshot
  * To craete new database from snapshot
* Copy Snapshot
  * To copy to other region
* Share Snapshot
  * To share to other accounts
* Export to S3
  * Delete Snapshot
* Automated backups
* Reserved instances
* Proxies
  * Proxy makes applications more scalable, more transparent to database failures, and more secure.
  * RDS proxy sits between application & RDB to efficiently manage connections to the DB & improve scalability of the application
* Subnet groups
* Parameter groups
* Option groups
* Custom Availability Zones
* Events => Actions Taken Log
* Event subscriptions


* Custom Database Endpoints
* Parallel query
* Backtrack => move DB to prior point in time
* Encryption
* Global DB
  * It is designed for globally distributed application allowing a single Aurora database to spam multiple AWS region
* RDS can be chosen between 2 SSD backed storage options
  * Optimized for high performance OLTP applications
  * Cost effective general purpose
* RDS on Outposts