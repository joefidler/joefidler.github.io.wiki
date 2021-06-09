Run a containerized [Hugo](https://gohugo.io/) static web site builder to share development resources and preview the site. A shared (normally server based) location is used access the Hugo site directory and to to run a containerized version of Hugo using Podman. You will need to create the shared location for the Hugo source directory (the one that contains the confg.toml file), before proceeding. The site is the (optionally) deployed to an AWS S3 bucket.

### Run the Hugo server to preview the site - including drafts
```
podman run --rm -it \
-v /your-shared-location/site-name:/src:z \
-p 1313:1313 \
klakegg/hugo \
server -D
```  
* You should now be able to see the site at: 

      http://your-server-address:1313


### Build the site for deployment

Building the Hugo site does not remove files which can leave residuals. To remove them we you can delete public directory before running the Hugo command. If you do not remove these files, you run the risk of the wrong files (For example drafts or future posts) being left in the generated site.

`rm -rf /your-shared-location/site-name/public/*`

```
podman run --rm -it \
 -v /your-shared-location/site-name:/src:z \
 -p 1313:1313 \
 klakegg/hugo 
```

### Deploy the site to and AWS S3 bucket
If you are hosting on S3 you can now sync the site to that location. To do this you need to have the AWS command line installed and configured. See below for more info on how to configure that.

The general format of the sync command is:        `aws s3 sync <source> <target> [--options] `
For more info on the command see [here](https://docs.aws.amazon.com/cli/latest/reference/s3/sync.html) 

I install my AWS CLI into a Toolbox, so the format of the command for me is:

`toolbox run --container aws /usr/bin/aws s3 sync /path-to-my-hugo-directory/public s3://my-s3-storage-name`


# AWS S3 command line client setup 

If you are using AWS S3 on a immutable host like Fedora Silverblue or CoreOS a Toolbox is a handy way to install the AWS command line client. 

### Install AWS into a Toolbox 
  
  `toolbox create aws`
  
  `toolbox enter aws`
  
  `curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"`     
  
  `unzip awscliv2.zip`
  
  `sudo ./aws/install`
  
  `aws --version      confirm install`
  
  `exit`     (exit the Toolbox)

- to run it
  
 ` toolbox run --container aws aws --version`

- cleanup
  
  `rm awscliv2.zip`      cleanup
  
  
### Config the AWS S3 credentials

Back in the Toolbox

- run
	`aws configure`

- you will be asked for your:

```
	key id
	secret key
	region 
	format = json
```

### Configure the deployment section is configured in Hugo's config.toml

The following sections are usually required

```
	[[deployment.targets]]
	# An arbitrary name for this target.
	name = "My-blog-name"
```

```

	# S3; see https://gocloud.dev/howto/blob/#s3
	# For S3-compatible endpoints, see https://gocloud.dev/howto/blob/#s3-compatible
	URL = "s3://my-storage-name?region=my-region-name"
```

  
### Test the AWS config

       `aws s3 ls s3://my-storage-name`