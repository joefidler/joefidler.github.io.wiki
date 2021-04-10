Uses s3fs-fuse to access S3 buckets on Amazon AWS and  mount them locally on a Fedora Silverblue computer. 

- Credentials: You will need an AWS account. Also a [AWS IAM](https://aws.amazon.com/iam/)managed userid dedicated to your computer is a good idea, just in case for example if the machine is lost/stolen. The AWS userid will need full S3 access, but nothing else. Copy the Access Key ID and Secret Access Key for your userid from AWS when creating the userid.

