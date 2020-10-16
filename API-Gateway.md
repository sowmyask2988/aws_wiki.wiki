Amazon API Gateway is an AWS service for creating, publishing, maintaining, monitoring, and securing REST, HTTP, and WebSocket APIs at any scale.
* Format => https://restAPI_id.excute-api.region.amazonaws.com/stage/[resource]

***

Types of API
* HTTP API
  * Build low-latency and cost-effective REST APIs with built-in features such as OIDC and OAuth2, and native CORS support.
  * Works with the following: Lambda, HTTP backends
* Websocket API
  * Build a WebSocket API using persistent connections for real-time use cases such as chat applications or dashboards.
  * Works with the following: Lambda, HTTP, AWS Services
* REST API
  * Develop a REST API where you gain complete control over the request and response along with API management capabilities.
  * Works with the following: Lambda, HTTP, AWS Services
* REST API(private)
  * Create a REST API that is only accessible from within a VPC.
  * Works with the following: Lambda, HTTP, AWS Services

***
Features of API Gateway
* Support for stateful (WebSocket) and stateless (HTTP and REST) APIs. 
* Powerful, flexible authentication mechanisms, such as AWS Identity and Access Management policies, Lambda authorizer functions, and Amazon Cognito user pools. 
* Canary release deployments for safely rolling out changes.(Canary release is a technique to reduce the risk of introducing a new software version in production by slowly rolling out the change to a small subset of users before rolling it out to the entire infrastructure and making it available to everybody)
* Integration with AWS WAF for protecting your APIs against common web exploits.
* Swagger => It is a industry standard way to document and design API's 
***

* https://api-id.execute-api.region.amazonaws.com/stage
* A resource is a logical entity that an app can access through a resource path.(EX: /incomes)
* A method corresponds to a REST API request that is submitted by the user of your API(EX: POST /incomes)
* In a WebSocket API, the client and the server can both send messages to each other at any time. 
* API deployment => A point-in-time snapshot of your API Gateway API. 
* API stage => A logical reference to a lifecycle state of your API (for example, 'dev', 'prod', 'beta', 'v2')
* Edge-optimized API endpoint => Using Cloudfront
* For HTTP proxy integration, API Gateway passes the entire request and response between the frontend and an HTTP backend. For Lambda proxy integration, API Gateway sends the entire request as input to a backend Lambda function. API Gateway then transforms the Lambda function output to a frontend HTTP response.
* In REST APIs, proxy integration is most commonly used with a proxy resource, which is represented by a greedy path variable (for example, {proxy+}) combined with a catch-all ANY method.
* (+) sign indicated whichever child resources are appended to it
* API caching is available in REST API
* In a Lambda non-proxy integration (also called a "custom integration"), you configure the way the parameters, headers, and body of the client's request are translated into the format that your backend Lambda function requires. And you configure the way the Lambda function output is translated back to the format that's required by the client. 
* Integration point for method
  * Lambda Function
  * HTTP
  * Mock
  * AWS Service
  * VPC Link
* Test Result include
  * Request
  * Status
  * Latency
  * Response Body
  * Response Headers
* While testing if any resources is added/deleted it is permanent
* While testing log will not be logged in cloudwatch

* Client => Browser or APP which calls the API
* Method Request => Authentication
* Integration Request => Modifications of params as required by backend
* Integration Response => Changing the params as required by client
* Method Response => Response status_code, response_body, response_header
* Mapping templates: client <=> backend(format)
* Mock is used when backend is not ready
* Controlling and managing access to an HTTP API in API Gateway 
  * Lambda authorizers
  * JWT authorizers 
  * Standard AWS IAM roles and policies
  1. AWS IAM
  2. Lambda Authorization(custom(token, request params) authorization)
  3. Lambda Authentication
  4. AWS Cognito
* Gateway Responses => To modify default response behaviour
* API Keys => Key name and value pair
* A usage plan specifies who can access one or more deployed API stages and methods—and also how much and how fast they can access them.
* The plan uses API keys to identify API clients and meters access to the associated API stages for each key.
* A throttling limit is a request rate limit that is applied to each API key that you add to the usage plan.
* Uses Token Bucket Algorithm for Throttling
* Throttling settings order
  1. Per-Client, per-method => API stage
  2. Per-client => Usage plan
  3. Default per-method => API stage
  4. Account level limit
* A quota limit is the maximum number of requests with a given API key that can be submitted within a specified time interval. 
* Documentation => On how to use
* Resource Policy => JSON policy documents that you attach to an API to control whether a specified principal (typically an IAM user or role) can invoke the API.
* In API Gateway, a **model** defines the data structure of a payload.
* Mapping templates => Template of how client is expecting the response to be.
* Types of Endpoints
  * Edge Optimized Endpoint => Inbuilt Cloudfront
  * Regional Endpoint => Custom Cloudfront
  * Private Endpoint => VPC
* It supports caching(size => 0.5GB to 237GB; TTL => 0 to 1Hr)