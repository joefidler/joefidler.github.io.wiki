Uses s3fs-fuse to access S3 buckets on Amazon AWS and  mount them locally on a Fedora Silverblue computer. 


- Credentials: You will need an AWS account. Also a [AWS IAM](https://aws.amazon.com/iam/)managed userid dedicated to your computer is a good idea, just in case for example if the machine is lost/stolen. The AWS userid will need full S3 access, but nothing else. Copy the Access Key ID and Secret Access Key for your userid from AWS when creating the userid.

- Install: This will install just one package. Don't install into a toolbox container - it's weird - it runs and you can see the files inside the toolbox, but not outside of it.

  `rpm-ostree install s3fs-fuse`

   systemctl reboot


- Create a file called .passwd-s3fs that to store your S3 credentials.

   `echo ACCESS_KEY_ID:SECRET_ACCESS_KEY > ${HOME}/.passwd-s3fs`


- Move the credentials file to your users home directory (i.e. ${HOME}/.passwd-s3fs) if it's not already there
   

- set owner-only permissions for the file:
   
   `chmod 600 ${HOME}/.passwd-s3fs`


If you need more information : https://github.com/s3fs-fuse/s3fs-fuse