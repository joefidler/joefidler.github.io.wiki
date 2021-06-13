To set trusted domains we start a shell inside the running Nextcloud container. In this example "nextcloud" is the name of the container. 


`podman exec -it -u www-data nextcloud /bin/sh`
	
To check we are now inside the Nextcloud container
	
`whoami`      

should return   

`www-data`
	
We can now set the domains to trust using Nextclouds occ command line interface. This technique can also be handy if you need to use othe occ commands.

```
		php occ config:system:set trusted_domains 1 --value=127.0.0.1
		
		php occ config:system:set trusted_domains 2 --value=your.domain.name
				
		exit      (the container)
```		
