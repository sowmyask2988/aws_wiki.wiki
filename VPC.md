* Amazon **Virtual Private Cloud (Amazon VPC)** enables you to launch Amazon Web Services (AWS) resources into a virtual network that you've defined. This virtual network closely resembles a traditional network that you'd operate in your own data center, with the benefits of using the scalable infrastructure of AWS. 
* **VPC endpoint** — Enables you to privately connect your VPC to supported AWS services and VPC endpoint services powered by PrivateLink without requiring an internet gateway, NAT device, VPN connection, or AWS Direct Connect connection. Instances in your VPC do not require public IP addresses to communicate with resources in the service. Traffic between your VPC and the other service does not leave the Amazon network. Ex: S3, DynamoDB
* AWS **PrivateLink** is a highly available, scalable technology that enables you to privately connect your VPC to supported AWS services
* A **subnet** is a range of IP addresses in your VPC. 
* A **route table** contains a set of rules, called routes , that are used to determine where network traffic from your VPC is directed.
* An **internet gateway** is a horizontally scaled, redundant, and highly available VPC component that enables communication between your VPC and the internet. One VPC will have one IGW
* A **NAT device** has an Elastic IP address and is connected to the internet through an internet gateway. This is used to connect private subnet with Internet
* **NAT instance** in a public subnet in your VPC to enable instances in the private subnet to initiate outbound IPv4 traffic to the internet or other AWS services, but prevent the instances from receiving inbound traffic initiated by someone on the internet. 
* An **egress-only internet gateway** is for use with IPv6 traffic only. To enable outbound-only internet communication over IPv4, use a NAT gateway instead.
* **Launch Wizard** => This will automatically create a VPC, subnets, Endpoints, NAT GateWay, two Route Tables(private and public), Internet GateWay, ACL, SG, 
* (*)  in Network ACL is catch-all rule in case it doesn't match any above rules
* **Endpoint Service** => Associating with Load Balancers, Other AWS principals can create a connection from their VPC to your endpoint service using an interface VPC endpoint.
* **AWS Outposts** offers you the same AWS hardware infrastructure, services, APIs, and tools to build and run your applications on premises and in the cloud.
* While creating VPC
  * VPC will be created
  * Subnets will not be created
  * Route Table will be created
  * Internet GateWay has tobe created
  * Network ACL will be created with 100 allow, * Deny
  * SG will not be created
* **VPC peering** - Connecting one VPC to another like there in same VPC. **VPC peering** connection between two VPCs that enables you to route traffic between them privately. Instances in either VPC can communicate with each other as if they are within the same network.
* VPC Flow Logs => Sends log to CloudWatch, S3 for accept, reject and all traffic flow in VPC
* VPC can't be shared but can be connected with peering but subnets can be shared with different accounts
***
|Security group|Network ACL|
| ------------- | ------------- |
|Operates at the instance level|Operates at the subnet level|
|Supports allow rules only|Supports allow rules and deny rules|
|Is stateful: Return traffic is automatically allowed, regardless of any rules|Is stateless: Return traffic must be explicitly allowed by rules|
|We evaluate all rules before deciding whether to allow traffic|We process rules in order, starting with the lowest numbered rule, when deciding whether to allow traffic|
|Applies to an instance only if someone specifies the security group when launching the instance, or associates the security group with the instance later on|Automatically applies to all instances in the subnets that it's associated with (therefore, it provides an additional layer of defense if the security group rules are too permissive)|

***
* An **elastic network interface(ENI)** is a virtual network interface that can include the following attributes: a primary private IPv4 address, one or more secondary private IPv4 addresses, one Elastic IP address per private IPv4 address, one public IPv4 address which can be auto-assigned to the network interface for eth0 when you launch an instance, one or more IPv6 addresses, one or more security groups, a MAC address, a source/destination check flag, a description
* A **carrier gateway** serves two purposes. It allows inbound traffic from a carrier network in a specific location, and it allows outbound traffic to the carrier network and the internet. There is no inbound connection configuration from the internet to a Wavelength Zone through the carrier gateway. A carrier gateway provides connectivity to the carrier network for resources in a Wavelength VPC.
* Bridge VPC & on-site IT infrastructure with AWS site-to-site VPN
* Amazon reserves 1st 4 IP address and last 1 IP address of every subnet for IP network
* **ACL** operates at subnet level and are stateless
* VPN can span AZ
* Subnets should be same AZ
* peered VPC should have non overlapping IP rages
* Transitive peering is not supported(VPC A and B are connected, B and C are connected. But A and C are not connected)
* **Transit Gateway (TGW)**
  * It is a network transit hub that interconnects attachments (VPCs and VPNs) within the same account or across accounts.
  * Gateway between two VPCs
  * It acts as a cloud router each new connection is only made once
  * Inter region peering encrypts all traffic
  * Multicast support distributes the same content to multiple specific destinations