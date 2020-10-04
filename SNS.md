* Amazon SNS is a managed messaging service that lets you to decouple publishers from subscribers.
* This is useful for system-to-system messaging for microservices, distributed architectures, and serverless applications

* If an initial delivery attempt doesn't result in a successful response from the subscriber, Amazon SNS attempts to re-deliver the message. Such a retry is an attempted delivery that occurs after the initial delivery attempt.

* Amazon SNS supports logging the delivery status of notification messages sent to topics with the following Amazon SNS endpoints:
  * HTTP
  * Lambda
  * Amazon SQS
  * Application

* The type of endpoint to subscribe
  * HTTP
  * HTTPS
  * Email
  * Email-JSON
  * SQS
  * Lambda
  * Platfrom Application Endpoint
  * SMS

* Topic
* Subscriber

* Platform Application
  * Amazon SNS lets you send push notifications to apps on mobile devices.
  * Push notification platform
    * Amazon Device Messaging
    * Apple IOS/VoIP/MAC
    * Baidu for Android
    * Firebase Cloud Messaging
    * Windows Phone 7+
    * Windows 8+/Windows Phone 8.1+
  * Then topic has to be selected
  
* Amazon SNS lets you send SMS text messages to any phone number.

* Publishing a message to a Topic can devilver to multiple subscibers(fan-out)