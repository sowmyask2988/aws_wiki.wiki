* **API Gateway**
  * Enables to create and deploy REST and websocket API's at any scale
* **AppMesh**
  * Makes it easy to monitor and control microservices running on AWS
  * It is a service mesh that provides application level network to make it easy for services to communicate with each other across multiple types of compute infrastructure
  * This makes easy to quickly pinpoint the exact location of errors & automaticaally re-route network traffic when there are failures on when code change need to be deployed
  * This uses open source envay proxy
  * Used with ECS, EKS, Fargate, Kubernates, EC2
  * ELB to handle all internet traffic & traffic from clients that are not within your trust boundary
  * For internal services that connect to other services within AWS region
  * AppMesh provides flexibility consistency and a greater degree of control & monitoring for services communications
* **Cloud Map**
  * Lets you name and discover cloud resources
  * It is a cloud resources discovery service
  * It automatically updated the location of these dynamically changing resources
  * This increases application availability because applications always discover the most up-to-date locations of its resources. 
* **CloudFront**
  * Speed up distribution of static & dynamic web content such as HTML, CSS, PHP, image, media files using edge locations
* **Direct Connect**
  * Links internal network to AWS direct connect location over standard 1GB or 10GB ethernet fiber optic cable
  * It is cloud service solution that makes it easy to establish a dedicated network connection from premises to AWS
  * Origin can be on-premise datacenter for cloudfront
* **ELB**
  * Automatically distributes load across targets
  * Types
    * Application Load Balancers
    * Network Load Balancers
    * Classic Load Balancers
* **Global Accelerators**
  * It is a network layer service in which you create accelerators to improve availability and performance for internet applications used by a local or global audience
  * It provides static IP address that act as a fixed entry-point to application endpoints in a single or multiple AWS regions
  * DDOS
  * It will automatically check the health of application and routes traffic only to healthy application endpoints
* **Route53**
  * Highly available and scalable DNS web service
* **VPC**
  * Enables to launch AWS resources into a virtual network that you have defined
* **VPN**
  * Lets to establish a secure and private tunnel from you network or device to AWS cloud
* **Private Link**
  * It simplifies the security of data shared with cloud based applications by eliminating the exposure of data to the public internet
  * AWS privatelink provides private connectivity between VPC and AWS services & On-premises applications securely on the Amazon network