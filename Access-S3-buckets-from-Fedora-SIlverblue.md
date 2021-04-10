Uses s3fs-fuse to access S3 buckets on Amazon AWS and  mount them locally on a Fedora Silverblue computer. 


- Credentials: You will need an AWS account. Also a [AWS IAM](https://aws.amazon.com/iam/) managed userid dedicated to your computer is a good idea, just in case the machine is lost/stolen, etc. The AWS userid will need full S3 access, but nothing else. Keep a copy the Access Key ID and Secret Access Key.

- Install: 

  `rpm-ostree install s3fs-fuse`

  `systemctl reboot`


- Create a file called .passwd-s3fs  to store the S3 credentials in your home directory.

   `echo ACCESS_KEY_ID:SECRET_ACCESS_KEY > ${HOME}/.passwd-s3fs`

    it should look something like

   `echo 133336JY12312345:dfsdfsd4randomestuffwPaWdfasdasdasda4 > ${HOME}/.passwd-s3fs`


- set owner-only permissions for the file:
   
   `chmod 600 ${HOME}/.passwd-s3fs`

- To run the command the format is 

   `s3fs mybucket /path/to/mountpoint -o passwd_file=${HOME}/.passwd-s3fs`

    for example
    
    's3fs imaginative_S3_bucket_name /var/home/your_user_id/imaginative_S3_bucket_name -o passwd_file=${HOME}/.passwd-s3fs'



If you need more information : https://github.com/s3fs-fuse/s3fs-fuse