# SnowFamily
* Physical devices to migrate data into and out of AWS
* **Snowball** => It is a data migration & edge computing devices that comes in two device options
  * Storage Optimized
  * Compute Optimized
* **Snowmobile**
  * Moves upto 100PB of data in a 45 foot long shipping container
  * Use case => Data center shutdown
* **AWS Ops Hub**
  * Graphical user interface that can be used to mange snowball devices(Windows, MAC)
* **Snowball Edge client**
  * Terminal application for Snowball edge that can be used to unlock, setup & administer device
* **S3 Adapter**

# Storage Gateway
* It is a hybrid cloud storage service that gives op-premises access to virtually unlimited cloud storage.
* Use cases
  * Moving tape backups to cloud
  * Reducing op-premises storage with cloud based files share
  * Providing low latency access to data in AWS for on-premises application
* Types of Gateway
  * Tape Gateway => S3
  * File Gateway => S3
  * Volume Gateway => EBS snapshots
    * Modes
      * Cached => Caching data locally for low latency access
      * Stored => These seamlessly connect on-premises applications to cloud storage
* Applications connect to service through
  * Virtual Machine
  * Hardware Gateway
* File gateway doesn't support accelerated enabling