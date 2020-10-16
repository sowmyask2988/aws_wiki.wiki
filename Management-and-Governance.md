* **Autoscaling**
  * To scale application using cloudwatch
  * It monitors application & automatically adjust the capacity to maintain steady predictable performance at lowest possible cost.
  * EC2, EC2 Spot fleets, ECS, DynamoDB, Aurora
  * Predictive scaling for EC2(analysis previous traffic)
* **Chatbot**
  * It is an interactive agent that makes it easy to monitor and interact with AWS resources in Slack or Amazon Chime
  * We can receive alerts, run commands(read only) to return diagnostic information invoke AWS Lambda to create a support cases
  * Process SNS notification and forwards to slack or Amazon Chime chat room
* **Cloudformation**
  * To create and provision AWS infrastructure deployments predictably and repeatedly
* **CloudTrail**
  * To administrator who used AWS resources(IP address)
* **CloudWatch**
  * Provides a reliable, scalable and flexible monitoring solution that you can start using
* **CLI**
  * To interact with AWS resources using shell
  * With just one tool to download & configure, you can control multiple AWS services & automate them through scripts
* **Compute Optimizer**
  * Helps to reduce cost and improve performance by using ML to analyze historical utilization metrics
* **Config**
  * Provides a detailed view of the resources associated to account
  * It is a service that enables to assess, audit & evaluate the configurations of AWS resources
  * Config Rule => desired configuration
  * Conformance Pack => It is a collection of config rules & remediation actions that is built using a common framework & packaging model in AWS config
  * Aggregater => multiple account
  * Configuration Item(CI) => It is configuration of a resource at a given point-in-point
* **Control Tower**
  * Service that enables to enforce & manage governance rules of security, operation & compliance
  * The easiest way to setup & govern a new, secure multi-account AWS environment
  * Guardrails => Rules
  * Landing Zone => It is a well architecture multi-account AWS environment that's based on security & compliance best practices
  * Control Tower automates the setup of a new landing zone
  * Account factory => Automates provisioning of a new accounts in orgaization
* **Data Lifecycle Manager**
  * Mange Life cycle of resources
* **Health/Personal Health Dashboard**
  * Provides personalized information about events that can affect infrastructure, guides through scheduled charges and accelerates the troubleshooting of issues that affect AWS resources and account
  * provides alerts & remediation guidance when AWS is experiencing events that may impact you
  * EX: The event of lost EBS volume associated with one of EC2 you would gain quick visibility into the status of specific service you are using, helping save precious time troubleshooting to determine root cause
  * Level of architecture support => Developer, Business, Enterprise
* **License Manager**
  * Streamlines the process of bringing software vendor licenses to the cloud
  * It makes easier to manage software licenses from software vendors
  * Lets administrators create customized licensing rules that emulate the terms of their licensing agreements & then enforces these rules when an instance of EC2 gets launched.
  * Can specify their dedicated host management preferences for host allocation & host capacity utilization
* **OpsWorks**
  * Provides a simple and flexible way to create & manage stacks and application
  * It is a configuration management service that provides managed instances of chef & puppet
  * **chef** => Configuration management, compliance & security & continuous deployment
  * **puppet** => Puppet for infrastructure & application management
  * OpsWorks stacks is a application & server management service
  * Charged based on number of nodes & EC2 hourly based
* **Organizations**
  * It is an account management service that lets you consolidate multiple AWS accounts into an organization that you can create and centrally manage
  * Single payment method(master account)
* **Service Quotes**
  * Limits on AWS resources
* **Systems Manager**
  * To organize, monitor & automate management tasks on AWS resources
  * GroupResources => Visualize data => take action
  * AppConfig => Helps to deploy application configuration in a managed & monitored way just like code deployments, but without need to deploy the code if a configuration value changes
  * Run Command => Provides secure remote management of instances at scale without SSH
  * Session Manager => Browser based interactive shell & CLI for managing window & Linux EC2 instance
  * Patch Manager => Automation
  * Maintenance window
  * Inventory
  * Distributor
  * Insights Dashboard
  * State Manager
  * Explores
  * Parameter store => To store passwords
  * Resource Group
  * OpsCenter
* **Tools for Powershell**
  * SDK's(modules)
* **Trusted Advisor**
  * Online tool that provides real time guidance to help to provision resources following AWS best practices
* **Well Architected Tool**
  * To review workloads against AWS architectural best practices.
  * It measures the workload and provides recommendations on how to improve architecture
  * 5 pillers of well architected
    * Operation excellence
    * Security
    * Reliability
    * Performance Efficiency
    * Cost optimization
  * Workload is a collection of resources & code that makeup a cloud application
* **Console Mobile Application**
  * Allows to monitor resources through a dedicated dashboards & view configuration details, metrics & alarms of AWS services(in phones)
* **AWS management console**
  * Everything you need to access & manage the AWS cloud-in one web interface
* **AWS managed services(AMS)**
  * AWS operates AWS infrastructure on behalf of enterprise customers & partners
* **Service Catalog**
  * It allows organizations to create & manage catalogs of IT services that are approved for use on AWS
  * Create cloudformation templates and defines relationships between resources & the parameters that the end user can plug in what they launch the product
  * Portfolio is a collection of products 