AWS Cloud Formation 

Infrastructure as Code 

All CloudFormation templates must be uploaded first to S3, then when you create a CloudFormation stack you reference it in S3.
To update a CloudFormation Stack, you have to upload a new version of the CloudFormation template.

Update Methods - 
Update with no interruption 
Example - updating IAM roles with EC2 without changing their Physical ID

For S3 bucket practise , if you are changing name of S3 bucket , this involve changing physcial ID , under changes it will show replacement as true 


You cannot delete non emplt s3 bucket 

Cloud formation template options - 
Tags 
permissions 
Notification option 
Timeout
Rollback n failure 


Deploying Cloud formation templates - 
Manual way - We put the template in S3 and then we create stack manually 
In Production ( automated way) - Save templates and with help of Code pipeline we deploy the templates in cloud formation 

Cost estimates of cloud formation templates - 
Pricing calculator , AWS calculator

When should you use a parameter ?
is this cloud formation resource configuration likely to change in future ? if so make it parameter 

Parameter type - 
String , number , list 
Descriptions - Mix/Max length , allowed value , allowed regrex etc 

How to refernce a parameter - 
Fn::Ref 
Shorthand of Yaml !Ref
This fucntion can be used to refer other elements within the template 

Depends on -

Ec2 instance Depends on attribute , like Ec2 links with DB using Depends on for settile up relationship 

Mappings
Mappings are fixed variables with cloud formation template  and used when you are aware of values already
They are handy to differentiate between different enviornment (dev/Prod), AWS regions , AMI types etc
All the values are hardcoded 

ImageId : !FindInMap{RegionMap,!



