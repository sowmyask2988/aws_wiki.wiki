* Amazon Route 53 is a highly available and scalable Domain Name System (DNS) web service.
* Translate names like www.example.com into IP address like 192.0.2.1
* It uses anycast network
* To route traffic to your resources, you create records, also known as resource record sets, in your hosted zone
* alias record => A type of record that you can create with Amazon Route 53 to route traffic to AWS resources such as Amazon CloudFront distributions and Amazon S3 buckets.
* authoritative name server => A name server that has definitive information about one part of the Domain Name System (DNS) and that responds to requests from a DNS resolver by returning the applicable information.
* hosted zone => A container for records, which include information about how you want to route traffic for a domain (such as example.com) and all of its subdomains (such as www.example.com, retail.example.com, and seattle.accounting.example.com)
* name servers => Servers in the Domain Name System (DNS) that help to translate domain names into the IP addresses that computers use to communicate with one another.
* Route 53 supports the following routing policies:
  * Simple routing policy – Use to route internet traffic to a single resource that performs a given function for your domain, for example, a web server that serves content for the example.com website.
  * Failover routing policy – Use when you want to configure active-passive failover.
  * Geolocation routing policy – Use when you want to route internet traffic to your resources based on the location of your users.
  * Geoproximity routing policy(Using Traffic Flow) – Use when you want to route traffic based on the location of your resources and, optionally, shift traffic from resources in one location to resources in another. (latitude and logitude)
  * Latency routing policy – Use when you have resources in multiple locations and you want to route traffic to the resource that provides the best latency.
  * Multivalue answer routing policy(Same as Simple Routing with Health Check) – Use when you want Route 53 to respond to DNS queries with up to eight healthy records selected at random.
  * Weighted routing policy – Use to route traffic to multiple resources in proportions that you specify.
* subdomain => A domain name that has one or more labels prepended to the registered domain name. For example, if you register the domain name example.com, then www.example.com is a subdomain.
* Routing traffic to other AWS resources => API Gateway, EC2, S3, RDS, CloudFront, VPC, Elastic Beanstalk, Lightsail, WorkMail
* A (Address) records – associate a domain name or subdomain name with the IPv4 address (for example, 192.0.2.3) of the corresponding resource
* AAAA (Address) records – associate a domain name or subdomain name with the IPv6 address (for example, 2001:0db8:85a3:0000:0000:abcd:0001:2345) of the corresponding resource
* Mail server (MX) records – route traffic to mail servers
* CNAME records – reroute traffic for one domain name (example.net) to another domain name (example.com) (You can't create a CNAME record for example.com, but you can create an alias record for example.com that routes traffic to www.example.com. )
* NS(Name Server) and SOA(Start Of Authority) records => The NS record identifies the four name servers that you give to your registrar or your DNS service so that DNS queries are routed to Route 53 name servers.
* CAA(Certificate Authority Authorization)
* MX(Mail Exchange) record
* NAPTR(Name Authority Pointer) record
* PTR(Pointer) record
* SPF(Sender Policy Framework)
* SRV(Sevice Locator)
* TXT(Text) record
* **Traffic policy**
* **Policy record**
* **DNS failover**