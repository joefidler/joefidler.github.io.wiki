This expands an idea from Cloudsavvyit -  https://www.cloudsavvyit.com/3103/how-to-roll-your-own-dynamic-dns-with-aws-route-53/, of using a bash script to automatically update a Route 53 DNS entry with the address of your router. This can be useful if you have stuff running at home which you want to access from anywhere and don't have a static address. I have wrapped the script with a systemd timer which will routinely trigger to check for changes to the IP address of your router. You will need and AWS account, and a domain name that is managed as a Hosted Zone by the AWS Route 53 service.

### The DNS updating script

- On the AWS console head to the [Route 53 service](https://console.aws.amazon.com/route53/v2/hostedzones) and create a simple record for your domain and enter an address for it. 
```
	Record Name: your.domain_name.com
	Type: A
	Routing Policy: A
	Route Traffic:  an IP address, for example 255.255.255.255 which is deliberately wrong, and will be corrected by the script.
```

- Optionally, for a bit of extra security, create an [AWS IAM](https://aws.amazon.com/iam/) ID dedicated for the script. I have called this ID "route53-updater" and restricted its permissions to Route 53 use.
```
	user = route53-updater
	permissions = AmazonRoute53fullaccess
	
	accessid = randomstringstuff
	secret key = longerrandomstringstuffhere
```

- Install AWS command-line client and configure it with the IAM access keys. Download the client from here: https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2-linux.html#cliv2-linux-install

The DNS script uses the jq package. I am doing this on Fedora Silverblue, use whatever is your regular package installer.

`sudo rpm-ostree install unzip jq`       
	
`curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"`

`unzip awscliv2.zip`

`sudo ./aws/install `      

        
Confirm the install with

`aws --version`

Configure AWS for the root user (hence we sudo) as root will be running the script and will need access to the AWS credentials. You can get your hosted zone id (which you will need next) and AWS location from: https://console.aws.amazon.com/route53/v2/hostedzones#


`sudo aws configure`
	

When prompted, enter the access key and secret key for the route53-updater ID, your AWS location (for example: us-west-1)  and use the defaults for remaining questions.



- Download the DNS script (update_dns.sh) from :
https://gist.github.com/anthonyheddings/f22967967bbf524ed510c356678b2651

- Edit the script to include the AWS credentials.  In addition to the normal config, I changed the "aws2" command to "aws" and added some exit 0's to get the systemd side of things to work smoothly.


`nano update_dns.sh`

edit the following:

```
	HOSTED_ZONE_ID="yourhostedzoneid"     - keep the quotes
	NAME="your.domain_name.com"
	TYPE="A"
	TTL=60
```

in addition I had to change "aws2" to "aws"
	
	
```	
	#get current
	aws route53 list-resource-record-sets --hosted-zone-id $HOSTED_ZONE_ID | \
	jq -r '.ResourceRecordSets[] | select (.Name == "'"$NAME"'") | select (.Type == "'"$TYPE"'") | .ResourceRecords[0].Value' > /tmp/current_route53_value

```	

	
	
```	
	/usr/local/bin/aws route53 change-resource-record-sets --hosted-zone-id $HOSTED_ZONE_ID --change-batch file:///tmp/route53_changes.json >> /dev/null
	
```

add a couple of exit 0 's
	
	
	
```	
	#check if IP is different from Route 53
	if grep -Fxq "$IP" /tmp/current_route53_value; then
	echo "IP Has Not Changed, Exiting"
	exit 0
	fi
	
```
	
	
```	
	#update records
	/usr/local/bin/aws route53 change-resource-record-sets --hosted-zone-id $HOSTED_ZONE_ID --change-batch file:///tmp/route53_changes.json >> /dev/null
	exit 0

```
	
	

- when done with the edits:

`sudo mv update_dns.sh /usr/local/bin/`

`sudo chmod +x /usr/local/bin/update_dns.sh`


- test the script is working

get your router's current IP with http://checkip.amazonaws.com

run the script:   `sudo /usr/local/bin/update_dns.sh`
	

Your IP address record for your.domain_name.com in Route53 should now be correct. If you re-run the script and it detects that no change is required, which is more normal, it just exits and does nothing.


### Create a systemd service and timer for the DNS updater script

If the script is working we can create a systemd service and a timer that will routinely trigger it.

We create a unit file for the service.

`sudo nano  /etc/systemd/system/dns-updater.service`

```
[Unit]
Description=update DNS on route53

[Service]
Type=oneshot
ExecStart=/bin/bash /usr/local/bin/update_dns.sh

```

`sudo chmod 0755 /usr/local/bin/update_dns.sh`



And create a file for the systemd timer that will trigger the service

`sudo nano /etc/systemd/system/dns-updater.timer`


```
[Unit]
Description=Run dns-updater.service every 10 minutes
After=network-online.target
Wants=network-online.target

[Timer]
OnCalendar=*:0/10

[Install]
WantedBy=default.target

```

- Start it up:

`sudo systemctl  daemon-reload`          - reload the unit files, including the new ones we just created

`sudo systemctl start dns-updater.service`     - start the service

`sudo systemctl status dns-updater.service`    - and check that it is ok

`sudo systemctl start dns-updater.timer`      - start the timer 

`sudo systemctl list-timers`       - and check that it is ok

- If things don't work you can get more information with:

`sudo journalctl -u dns-updater.service`

