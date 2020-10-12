* This is Global Service
* Manages access to AWS services

* **Inline Policy** -> Attached to particular User/Group.
* **Access advisor** shows the service permissions granted to this group and when those services were last accessed.
* Set a **permissions boundary** to control the maximum permissions this user can have. This is not a common setting but can be used to delegate permission management to others. The user can only perform actions that are allowed by the permissions boundary and the permissions policies.
* Deny policy will have higher precedence.

**Groups**
* Users can be grouped as a group
* The policy attached to group will be applied to all the users in that group

**User**
* An individual User. 
* This user can have Programmatic access/AWS Management Console access

**Roles**
IAM roles are a secure way to grant permissions to entities that you trust. Examples of entities include the following:
* IAM user in another account
* Application code running on an EC2 instance that needs to perform actions on AWS resources
* An AWS service that needs to act on resources in your account to provide its features
* Users from a corporate directory who use identity federation with SAML
IAM roles issue keys that are valid for short durations, making them a more secure way to grant access.

**Policies**
* These are the permissions granted to use AWS Resources
* Types
  * Customer Managed
  * AWS Managed

**Identity providers**
* This is useful if your organization already has its own identity system, such as a corporate user directory.
*  It is also useful if you are creating a mobile app or web application that requires access to AWS resources. 

**Security Token Service (STS)**
* STS to create and provide trusted users with temporary security credentials that can control access to your AWS resources.
