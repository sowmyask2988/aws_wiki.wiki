* AWS CloudFormation provides a common language to describe and provision all the infrastructure resources in your environment in a safe, repeatable way.(TemplateA template is a simple text file that describes a stack, a collection of AWS resources you want to deploy together as a group. )
* A **stack** is a collection of AWS resources that you can manage as a single unit. All the resources in a stack are defined by the stack's AWS CloudFormation template
* **StackSets** enables you to create, update, or delete stacks across multiple accounts and regions with a single operation
* **Change sets** allow you to preview how proposed changes to a stack might impact your running resources, making changes to your stack only when you decide
* Run **drift** detection to identify configuration changes between your live resources and the template. Drifts will be detected on stacks and resource
* All the resources created via stack can be deleted at once
* A **template** is a simple text file that describes a stack, a collection of AWS resources you want to deploy together as a group. In YAML or JSON
* Six top-level sections: 
  1. AWSTemplateFormatVersion
  2. Description
  3. Parameters => Inputs required from User
  4. Mappings => Based on condition get the required values, Ex, Select AMI based on region
  5. Resources => The resources which needs tobe created
  6. Outputs => The output which gives info to User once Stack creation is complete
* Exports => This is used to get input from other Stacks
* AWS CloudFormation StackSets extends the functionality of stacks by enabling you to create, update, or delete stacks across multiple accounts and regions with a single operation.
* A stack instance is a reference to a stack in a target account within a Region. 