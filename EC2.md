* **EC2 is a web service that provides secure, resizable compute capacity in the cloud.**
* Regional Service
* Types of Instance
  * On-Demand
  * Spot
  * Dedicated
  * Reserved

* Events => Due to Hardware upgrade or failure if instance needs to **rebooted** then those instance details will come here scheduled time window can be changed according to our convenience.

* Tags => Are used to manage Instance tags, tags can be **added/removed at bluk**.

* Limits => We can **view the limit** applied to instance/AMI/EBS/Launch configuration/Networking/Auto Scaling and to **request limit increase**

* Instances => To Launch and mange launched instances
  * Connect => To get password for windows instance.
  * Session Manager => Browser based shell without need to open port, ssh keys, bastion host
    * This uses IAM to give permission to access.
    * Access Logs can be audited.
    * Commands run on that mission can be logged.
    * Can be accessed even if the instance doesn't have public IP.
  * EC2 Instance Connect (browser-based SSH connection) 
* Launch Templates => When lauching new instance we will give info from those info template can be craeted, which can be used to Launch a new instance without providing the same info again
* Get Windows Password
* Create Template from Instance
* Launch more like this
* Instance State
  * Start (Turn On)
  * Stop (ShoutDown)
  * Stop - Hibernate (To reduce the bootup time) => Saves the instance RAM's data to root volume. Can be enabled only while creating the instance
  * Reboot (Restart)
  * Terminate (Release the resource)
* Instance Settings
  * Add/Edit Tags
  * Attach to AutoScaling Group
  * Attach or Replace IAM Role
  * Change Instance Type
  * Change Termination Protection
  * View/Change UserData => Can be changed only when instance is in stop state. This is the data which would be excuted on launch. After change this data cann't be excuted.
  * Change ShutDown Behaviour => If the instance is shutdown then we can mention whether to stop or terminate 
  * Change T2/T3 unlimited => This is used to enable CPU burst feature. Here if CPU utilization is less for 24hr, then instance cost is less and viceversa
  * Get System Log
  * Get Instance ScreenShot
  * Modify Instance Placement
  * Modify Capacity Reservation settings
* Image
  * Create Image
  * InstanceStore AMI(Bundle instance) => InstanceStore cann't be stoped, it can be only terminated
* Networking
  * Change Security Groups
  * Attach Network Interface
  * Detach Network Interface
  * Disassociate Elastic IP address
  * Change Souce/Destination Check
  * Manage IP address => Allocate Elastic IP address, change private IP address
* CloudWatch Monitoring
  * Enable detailed Monitoring => with 1 min interval, addtional charge applies
  * Disable detailed Monitoring => 5min interval, basic
  * Add/Edit Alarams => Alarams based on cloudwatch metrics
* Launching an Instance
  * Instance can be lauched in an autoSacling group
  * Spot Instance can be launched (Validity can also be provided)
  * VPC, subnet, Elastic IP address requirement
  * Instance can be launched in an existing/new placement group
    * Cluster
    * Spread
    * Partition
  * IAM role
  * Stop-Hibernate Behaviour
  * CloudWatch Detailed Monitoring
  * Elastic Graphics => Elastic Graphics provides flexible, low-cost, workstation-quality graphics acceleration to some EC2 instance types. Elastic Graphics enables hardware-based 3D graphics acceleration suitable for batch rendering jobs and streaming workstation applications that use OpenGL.
  * MetaData accessibility
  * MetaData Version => V1 and V2 or only V2(token required)
  * UserData => To run a script or configure an instance
  * Add Storage
    * Delete On termination
    * Encryption
    * Add additional storage
    * For Additional storage snapshot can be mentioned
    * gp2(General Perpose SSD), io1(Provissioned IOPS SSD), io2(Provissioned IOPS SSD), magnetic(std), sc1(Clod HDD), st1(Throughput Optimized HDD)
  * Tags
  * Security Groups
  
* Status Checks
  * System Status Check (Hardware Check)
  * Instance Status Check (Operating System Check)

* Instance Types => To get info of all instances types with its supported features

* Launch Templates => To automate instance launches, simplify permission policies

* Spot Requests => Request Spot Instance
  * Load balancing workloads => Launch instances of the same size, in any Availability Zone. Good for running web services.
  * Flexible workloads => Launch instances of any size, in any Availability Zone. Good for running batch and CI/CD jobs.
  * Big data workloads => Launch instances of any size, in a single Availability Zone. Good for MapReduce jobs.
  * Defined duration workloads => Launch instances into a Spot block for 1 to 6 hours.

* Savings Plans => 
  * Compute Savings Plans => Provides fixibity with family, size, Availability Zone, Region, OS, or tenancy
  * EC2 Instance Savings Plans => For individual instance families in a region
 
* Reserved Instances

* Dedicated Hosts

* Scheduled Reserved Instances => allow you to reserve Amazon EC2 instances on a recurring schedule

* Capacity reservations

* AMI's
  * Private Image
  * Public Image
  * Image owned by me
  * Launch
  * Spot Request => Lauch Spot Instance from this AMI
  * Deregister => Delete AMI
  * Register New AMI
  * Copy AMI => To copy AMI to diffrent region, to encrypt the AMI's EBS snapshot
  * Modify Image Permissions => To make it as public/private, to share image to other account
  * Add/Edit Tags => Add Tag to AMI
  * Modify Boot Volume Setting => To set gp1 as default volume type for launched via console
  * EC2 Image Builder => To automate AMI creation
  
* EBS
  * Volumes
    * Types of Volumes
      * gp2(General Perpose SSD)
      * io1(Provissioned IOPS SSD)
      * io2(Provissioned IOPS SSD)
      * magnetic(std)
      * sc1(Clod HDD)
      * st1(Throughput Optimized HDD)
    * Create Volume
      * Size, Encryption, IOPS, Throughput, Snapshot, Availablity Zone
    * Modify Volume
      * Volume Type
      * Size
      * IOPS
    * Create Snapshot => Cann't be encrypt while creating Snapshot
    * Delete Volume
    * Attach Volume
    * Detach Volume
    * Force Detach Volume
    * Change Auto-Enable IO setting
    * Add/Edit Tags
  * Snapshots
    * When a AMI is created a Snapshot is also created along with that
    * Create Snapshot
      * Resource Type => Volume or Instance
    * Delete
    * Manage Fast Snapshot Restore => Fast Snapshot Restore speeds up the process of creating volumes from snapshots. This must be enabled in each availability zone that you intend to create a volume in.
    * Create Image
    * Copy => To copy from one region to another region or to encrypt the Snapshot
    * Manage Permissions => To share it with other account
  * LifeCycle Manager
    * Automate the creation and deletion of EBS snapshots based on a schedule
    * It can be scheduled at perticular time
    * If snapshots is beyond some number the older snapshot will be deleted autometically
    * Copy to other region can also be scheduled
  
* Security Groups
  * If inbound is allowed, then by default outbound rule is also enabled.
  * SG's are stateless
  * SG's explicit deny is not there
  
* Elastic IP

* Placement Groups

* Key Pairs

* Network Interface
  * An elastic network interface is a logical networking component in a VPC that represents a virtual network card
  * Each instance will have one Network Interface by default
  * An **Elastic Fabric Adapter** is a network device that you can attach to your instances to reduce latency and increase throughput for distributed High Performance Computing (HPC) and Machine Learning (ML) applications.
  * While creating Network Interface EFA can be attached.
  * Attach
  * Detach
  * Delete
  * Manage IP address => To attach Elastic IP address
  * Associate Address
  * Deassociate Address
  * Change Termination Behaviour
  * Change Security Group
  * Change Src/Des Check
  * Add/Edit Tag
  * Change Description
  * Create Flow Log
    * Destination can be CloudWatch or S3
    * Get log of Accept and Reject trafic
    * Log Format can be custom

* Load Balancers
  * Types
    * Application Load Balancer
      * Operates at Application Layer
      * Operating at the request level, It provide advanced routing and visibility features targeted at application architectures, including microservices and containers.
      * It can be Internal or Internet Facing
      * **Listener can be HTTP or HTTPS**
      * The load balancer routes traffic to the targets in these Availability Zones only.
      * You can specify only one subnet per Availability Zone.
      * Target Type can be **Instance, IP, Lambda**
      * Can have Health Check
    * Network Load Balancer
      * Operates at Network Layer
      * Choose a Network Load Balancer when you need ultra-high performance, TLS offloading at scale, centralized certificate deployment, support for UDP, and static IP addresses for your application.
      * Operating at the connection level, Network Load Balancers are capable of handling millions of requests per second securely while maintaining ultra-low latencies.
      * **Listener TCP/TLS(Secure TCP)/UPD,TCP_UCP**
      * Target Type can be **Instance, IP**
      * Can have Health Check
    * Classic Load Balancer
      * Choose a Classic Load Balancer when you have an existing application running in the EC2-Classic network.
      * Listener Configuration
        * TCP
        * HTTP
        * HTTPS
        * SSL (Secure TCP)
  * Edit Attribute
  * Edit Health Check
  * Edit Subnet
  * Edit IP address Type
  * Edit Instance
  * Edit Listener
  * Edit Security Group
  * Delete

* Target Groups
  * Your load balancer routes requests to the targets in a target group and performs health checks on the targets.
  * Target Type
    * Group of Instance
    * Group of Lambda
    * Group of IP address

* Lauch Configuration
  * Instead of using launch configurations to create your EC2 Auto Scaling groups, we recommend that you use **launch templates** to make sure that you’re getting the latest features from EC2.

* Auto Scaling Groups
  * An Auto Scaling group is a collection of Amazon EC2 instances that are treated as a logical unit
  * Desired Capacity
  * Min Capacity
  * Max Capacity
  * Requires Launch Template
  * Percentage can be provided of Spot and On-Demand
  * Load Balancer
  * LifeCycle Hooks
    * Which performs some action on Creation/Termination like calling Lambda/SNS/SQS
