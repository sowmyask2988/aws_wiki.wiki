* Block storage Service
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
  * Manage Fast Snapshot Restore => Fast Snapshot Restore speeds up the process of creating volumes from snapshots. This must be enabled in each availability zone that you intend to create a volume in. EBS volumes restored from FSR enabled snapshots instantly receive their full performance
  * Create Image
  * Copy => To copy from one region to another region or to encrypt the Snapshot
  * Manage Permissions => To share it with other account
  * LifeCycle Manager
    * Automate the creation and deletion of EBS snapshots based on a schedule
    * It can be scheduled at perticular time
    * If snapshots is beyond some number the older snapshot will be deleted autometically
    * Copy to other region can also be scheduled

********
* EBS snapshots will be stored in S3
* 99.999% Availability
* Annual Failure rate => 0.1% - 0.2%
* Categories
  * SSD => Database & boot volumes(Performance depends on IOP's)
  * HDD => Log processing(Performance depends on MB's)
* io1 => Highest performance provisional IOPs SSD for latency-sensitive transactional workloads
* gp2 => General purpose SSD that balance price & performance for a wide variety of transactional data
* st1 => Throughput Optimized HDD for frequently accessed, throughput intensive workloads
* sc1 => Lowest cost cold HDD for less frequently accessed data
* EBS-optimized instance: Enables EC2 to fully use the IOP's provisioned on an EBS volume
* EBS-multi-attach(with io1)=> To allow a volume to be concurrently attached to upto 16Nitro based EC2 instances within same AZ


# AWS Backup
* Snapshots => EBS, RDS, Storage Gateway
* Backups => EC2, DynamoDB, EFS
* Incremental Backups
* Backup plan => policy expression that defines when & how to backup AWS services
* Data Lifecycle Manager
* Backup Vault => It is a logical backup container for recovery points