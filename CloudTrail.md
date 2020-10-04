* Use CloudTrail to meet your governance, compliance, and auditing needs for your AWS accounts.
* Continuously log your AWS account activity

### Steps
1. Capture => Record activity in AWS services as AWS CloudTrail events
2. Store => AWS CloudTrail delivers events to the AWS CloudTrail console, Amazon S3 buckets, and optionally Amazon CloudWatch Logs
3. Act => Use Amazon CloudWatch Alarms and Events to take action when important events are detected
4. Review => View recent events in the AWS CloudTrail console, or analyze log files with Amazon Athena

### Benefits and features
* You can simplify your compliance audits by recording and storing event logs for actions that occur in your AWS account.
* You can identify which users, roles, and accounts called AWS, the source IP address of calls, and when the calls occurred. You can also use AWS CloudTrail Insights to detect unusual activity in your account.
* With Amazon CloudWatch Events integration, you can define workflows that notify you when specific events are detected in your log activity.
* You can discover and troubleshoot security and operational issues by capturing an ongoing record of activity and changes in your AWS account. You can use AWS CloudTrail Insights to detect unusual activity in your account.

### Important Points
* **Event history** shows you the last 90 days of events related to creation, modification, or deletion of resources (such as IAM users or Amazon EC2 instances) in your AWS account.
* AWS **CloudTrail Insights** helps AWS users identify and respond to unusual activity associated with write API calls by analyzing CloudTrail management events.
* Trails are used to deliver the events to S3/CloudWatch
* Trails will have details the S3 bucket that is the destination for the trail's log files, the prefix (also known as a folder) in the S3 bucket where the log files are stored, a CloudWatch Logs log group if applicable, and whether the trail is logging or not logging.