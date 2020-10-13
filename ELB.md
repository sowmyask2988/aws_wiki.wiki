* Elastic Load Balancer
* It automatically distributes incoming traffic across multiple targets(EC2, IP address, containers, Lambda functions)
* Application Load Balancer
  * It is best suited for load balancing of HTTP and HTTPS traffic and provides advanced request routing target at the delivery of modern application architecture
  * Can route traffic based on content of the request
  * Operates at Application Layer
  * Operating at the request level, It provide advanced routing and visibility features targeted at application architectures, including microservices and containers.
  * It can be Internal or Internet Facing
  * **Listener can be HTTP or HTTPS**
  * The load balancer routes traffic to the targets in these Availability Zones only.
  * You can specify only one subnet per Availability Zone.
  * Target Type can be **Instance, IP, Lambda**
  * Can have Health Check
* Network Load Balancer
  * It is best suited for load balancing of TCP, UDP and TLS traffic where extreme performance is required
  * Operates at Network Layer
  * Choose a Network Load Balancer when you need ultra-high performance, TLS offloading at scale, centralized certificate deployment, support for UDP, and static IP addresses for your application.
  * Operating at the connection level, Network Load Balancers are capable of handling millions of requests per second securely while maintaining ultra-low latencies.
  * **Listener TCP/TLS(Secure TCP)/UPD,TCP_UCP**
  * Target Type can be **Instance, IP**
  * Can have Health Check
* Classic Load Balancer
  * It provides basic load balancing across EC2
  * It operates both at request level and connection level
  * Choose a Classic Load Balancer when you have an existing application running in the EC2-Classic network.
  * Listener Configuration
    * TCP
    * HTTP
    * HTTPS
    * SSL (Secure TCP)
* ELB offers ability to load balance across AWS and On-premises resources using same load balancer
* **Sticky Sessions**
  * It is a mechanism to route requests from the same client to the same target
* ALB supports websockets
* Crosszone load balancing