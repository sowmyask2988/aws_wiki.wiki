* CloudWatch monitors your Amazon Web Services (AWS) resources and the applications you run on AWS in real time.
* You can create alarms that watch metrics and send notifications or automatically make changes to the resources you are monitoring when a threshold is breached.
* Amazon CloudWatch is basically a metrics repository
* An AWS service—such as Amazon EC2—puts metrics into the repository, and you retrieve statistics based on those metrics.
* The following terminology and concepts are central to your understanding and use of Amazon CloudWatch:
  * **Namespaces** => A namespace is a container for CloudWatch metrics. Metrics in different namespaces are isolated from each other, so that metrics from different applications are not mistakenly aggregated into the same statistics. 
  * **Metrics** => Metrics are the fundamental concept in CloudWatch. A metric represents a time-ordered set of data points that are published to CloudWatch
  * **Dimensions** => A dimension is a name/value pair that is part of the identity of a metric. You can assign up to 10 dimensions to a metric. 
  * **Statistics** => Statistics are metric data aggregations over specified periods of time.
  * **Percentiles** => A percentile indicates the relative standing of a value in a dataset.
  * **Alarms** =>  An alarm watches a single metric over a specified time period, and performs one or more specified actions, based on the value of the metric relative to a threshold over time.
* CloudWatch **Events is now Amazon EventBridge**
* **Events** is a stream of system events describing the changes in AWS resources
  * It will call lambda, Kinesis stream, SNS
* Rules are event driven, when certain action is performed it will call lambda, SNS, etc.
* Logs Insights => Will run query on log_groups.
* CloudWatch **ServiceLens** gives you unified access to metrics, logs, traces and canaries, enabling performance monitoring from end user interaction to infrastructure layer insights.
* CloudWatch Container Insights collects, aggregates, and summarizes metrics and logs from your containerized applications and microservices.
* Use **Synthetics** to monitor complete transactions for broken or dead links, step by step task completions, page load errors, load latencies for UI assets, and more complex wizard flows, or checkout flows.
  * Canaries are configurable scripts that follow the same routes and perform the same actions as a customer. They give you an outside-in view of your customers’ experiences, and your service’s availability from their point of view.
* Contributor **Insights** => Pinpoint outliers, find the heaviest traffic patterns, and rank the top processes affecting your system or application performance. It is a interactive & integrated log analytics(using queries)
* Cross-account cross-region log is also supported
* Types of logs
  * Vended log => VPC flowlogs & Route53 logs
  * Logs published by AWs services
  * Custom logs
* **Anamaly Detection**

