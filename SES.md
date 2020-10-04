* SES is regional service
* Amazon Simple Email Service enables you to send and receive email using a reliable and scalable email platform.
* Manage Identities => Verify email addresses and domains, send a test email, and configure email-sending settings
* Monitor Email Sending => View metrics for bounces, complaints, deliveries, and the number of emails you have sent with respect to your sending limits.
* Configure Email Receiving => Set up rules that specify what you want Amazon SES to do with emails it receives on your behalf.

* Verify Email Address
* First SES will have sandbox access.(From and to address has to verified)
* To get prod access In **Sending Statistics** we have send request to AWS to enable this access.
* By default, Amazon SES sends your email from Amazon SES IP addresses (IPs) that are shared with other Amazon SES customers. At an extra cost, you can reserve IPs dedicated to your exclusive use.
* Dedicated IPs enable you to:
  * Fully control your email sending reputation.
  * Isolate the reputation of your separate mail streams.
  * Use a set of known, unchanging IP addresses for whitelisting or security purposes.
* Amazon SES enables you to publish email sending events (bounces, complaints, deliveries, sent emails, and rejected emails) to Amazon CloudWatch and Amazon Kinesis Firehose.
*  If you try to send an email through Amazon SES to an address that is on the suppression list, the call to Amazon SES succeeds, but Amazon SES treats the email as a hard bounce instead of attempting to send it. Like any hard bounce, suppression list bounces count towards your sending quota and your bounce rate. An email address can remain on the suppression list for up to 14 days. 
* Cross-Account Notifications => If you have been authorized to send emails using identities that you do not own, you can use this page to configure notifications for those identities.
* Email Templates
* Rules Set => When you use Amazon SES to receive messages on behalf of your verified domains, you can configure Amazon SES to deliver your messages to an Amazon S3 bucket, call your custom code via an AWS Lambda function, or publish notifications to Amazon SNS. You can also configure Amazon SES to drop or bounce messages you do not want to receive.
* IP address filters => It is optional and enable you to specify whether to accept or reject mail originating from an IP address or range of IP addresses