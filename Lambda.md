* Lambda Application
  * Applications page shows you a list of applications that have been deployed using AWS CloudFormation, or other tools including the AWS Serverless Application Model.
  * An AWS Lambda application is a combination of Lambda functions, event sources, and other resources that work together to perform tasks.
  
* Lambda Function
  * Designer
    * Add Trigger
    * Add Destination => An SQS queue, SNS topic, Lambda function, or EventBridge event bus.
    * Add Layer
  * Environment variables
  * Tags
  * Lambda Handler => this is the first file which will be called
  * Monitoring tools
    * CloudWatch
    * XRay
  * File system => Lambda can be connected to File System
  * Concurrency
  * Asynchronous invocation
  * Database proxies
  * Execution role
  * Monitoring
  
  * Throttle
    * This action will set the reserved concurrency for my-function to zero, which will throttle all future invocations of this function.
  * Versions
    * Publishing a new version saves a snapshot of the code
  * Aliases
    * An alias is a pointer to one or two versions.
  * Lambda@Edge
    * Will use CloudFront to call Lambda Functions
    * On deploy a new version of this function will be published with the above trigger and replicated across all available AWS regions.
    * Triggers on Origin Request, Origin Response, Viewer Request, Viewer Response 
  * Test

* Layers
  * Create layers to separate your function code from its dependencies.
  * A layer is a ZIP archive that contains libraries, a custom runtime, or other dependencies.
  * With layers, you can use libraries in your function without needing to include them in your deployment package. 

* Step Function State Machine - State Functions Service
  * AWS Step Functions is an orchestration service that lets you connect your Lambda functions into serverless workflows, called state machines.
  * Build long-running workflows for IT automation and human-approval use cases, or create high-volume short-duration workflows for streaming data processing and ingestion
  * Chaning, Try-Catch, Parallel, Branching

* It is charged for every 100ms of code execution
* Stateless
* It can be executed between 1s to 15min
* Regional Service
* LAMBDA@Edge with cloudfront is Global
* Max Retry attempts is 2 
* DLQ(Dead Letter Queue) => uses SQS, SNS
* Max age of event is 6hr => Max time to keep unprocessed event in queue