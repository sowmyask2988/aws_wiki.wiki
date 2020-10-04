* NoSQL database service
* Stream details

* TTL is a mechanism to set a specific timestamp for expiring items from your table.

* Read/write capacity mode
  * Provisioned
    * To save on Throughput cost
  * On-Demand
    * Will pay only for Read-Write, no cost for capacity
 
 * GSI
  * Global Secondary Indexes (GSI) allow you to query efficiently over any field (attribute) in your DynamoDB table.
  * GSIs can treat any table attribute as a key, even attributes not present in all items.
    
* Global Tables enable you to use DynamoDB as a fully-managed, multi-region, multi-master database
* You can assign multiple tables to a single group to manage your resources
* Backups will be stored in S3

* Create a Replica table in other region
* Backup and Restore

* Trigger
  * DynamoDB triggers connect DynamoDB streams to Lambda functions.
  * Whenever an item in the table is modified, a new stream record is written, which in turn triggers the Lambda function and causes it to execute.
  
* Access control

* Amazon DynamoDB Accelerator (**DAX**) is a fully-managed, highly-available, in-memory caching service for DynamoDB.
* DynamoDB Accelerator (DAX) delivers fast response times for accessing eventually consistent data with microsec latency.
* A DAX cluster consists of one or more nodes. Each node runs its own instance of the DAX caching software. One of the nodes serves as the primary node for the cluster. Additional nodes (if present) serve as read replicas
* To create a DAX cluster, you use the AWS Management Console. Unless you specify otherwise, your DAX cluster runs within your default VPC. To run your application, you launch an Amazon EC2 instance into your Amazon VPC. You then deploy your application (with the DAX client) on the EC2 instance.
* At runtime, the DAX client directs all of your application's DynamoDB API requests to the DAX cluster. If DAX can process one of these API requests directly, it does so. Otherwise, it passes the request through to DynamoDB.
