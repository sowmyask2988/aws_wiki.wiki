# EFS
* File Storage
* Autoscalable
* Fully Managed NFS file system
* Storage Classes
  * Standard Storage class
  * Infrequently Accessed class
* A singel EFS can have both storage class(files) using lifecycle management
* Parallel connection to 1000 EC2
* NFSv4 protocol
* Throughput modes => Burting and provisioned
* 1000 file systems per region
* General purpose and Max I/O performance modes
* Access Points
* EFS ID is global

# FSx for Windows File Server
* SMB protocol
* Multi AZ deployment
* Single AZ deployment
* FSx uses volume shadow copy service to make backups file system consistent
* To enable end-user to easily undo changes & compare file versions
* FSx supports restoring individual files & folders to previous versions using window shadow copies
* Storage types => HDD & SSD
* Storage type can't be changed on existing FSx, take backup and restore backup to a new FSx with different storage type
* Data de-duplication is a feature in windows service that reduces costs associated with redundant data by storing duplicated portions only once.

# FSx for Lustre
* Worlds popular high performance file system
* Use where speed matters
* Integrates with S3 => Transparently presents S3 objects as files & allow to write changed data backed up by S3
* Scratch file system => Short term data processing
* Persistent file system => Longer-term data processing