First we have to ask; why do this?? Podman is intended to be mostly run "rootless", without the system root privileges that Docker uses. That gives our hosts system some extra security isolation from the containers and their activities. However this also means [reserved network ports](https://en.wikipedia.org/wiki/List_of_TCP_and_UDP_port_numbers) (those below 1024) cannot be remapped, as this requires root privileges.

For example 

     podman run -p 80:80  some-server

gives permissions error like

```
     Error: rootlessport cannot expose privileged port 80
     bind: permission denied
```

this works (but is not recommended and kinda defeats one of the reasons we use Podman)

     sudo podman run -p 80:80 some-server
     
## How do you get around this?

First we map the port to a high number that does not require privilages

     podman run -p 8080:80 some-server
	
we the access the server at
	
	http://my-server-address:8080
	
## But our containers need system access to communicate with each other!

Not having system access also breaks communication between containers running on the same host! For example a web application container cannot access a database container without access to the system like it does in Docker.

For example

```
	podman run  mariadb

	podman run -e MYSQL_HOST="127.0.0.1" nextcloud:fpm-alpine
```

	
fails as the Nextcloud cannot access the database.

We fix this using Podman pods and place both containers within the same Pod (and same namespace)

For example this runs 

```
	podman pod create -name podly-mc-pod  -p 8080:8080
	
	podman run --pod podly-mc-pod  docker.io/library/mariadb:latest

	podman run --pod podly-mc-pod  -e MYSQL_HOST="127.0.0.1"  docker.io/library/nextcloud:fpm-alpine
```

and the Nextcloud container can access the database on the localhost without system access.


## We have to access the reserved network ports!!!

Ultimately we still have to provide access to common ports like 80, 443 etc. Even if we map our ports and use a Pod we still cannot do this.

	podman pod create --hostname nextcloud_pod  --name nextcloud_pod -p 80:80 -p 443:443
 
There are work-arounds. One option is to use your network router to forward the ports. This is not a bad option, if available, and if you need access the server from outside your network - but beware of opening ports on your router if you don't don't understand the risks. Another option is to install a firewall on the server and use it to re-direct ports.


## Option 1: Configure port forwarding on the network router

The router is setup to translate the ports and forward the requests to our server. 

For example if our server's internal network address is 192.1.1.100 we map port 80 to 8080 forward it to our server.

```
  	1	http	80	8080	192.1.1.100
  	2	https	443	8443	192.1.1.100
```


## Option 2: Port forwarding using the servers firewall

The servers own firewall re-directs the reserved ports rather than using the router to do this. We are using [Firewalld](ref for firewalld: https://docs.fedoraproject.org/en-US/quick-docs/firewalld/) in this example. 

- First if traffic is coming from outside our network, ensure the required ports are open on router and forwarding traffic to our server.

```
	1	http	80	80	192.1.1.100
  	2	https	443	443	192.1.1.100
```

- Install Firewalld if it's not already there:

        rpm-ostree install firewalld
	
        systemctl reboot
	
- Config the port forwarding on Firewalld

Ports are forwarded locally on same host. If a different host is required use toport=port-number:toaddr=IP

For more information on configuring FirewallD see [here](https://docs.fedoraproject.org/en-US/Fedora/19/html/Security_Guide/sec-Configure_Port_Forwarding-CLI.html) and [here](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/security_guide/sec-port_forwarding).

	
	sudo firewall-cmd --add-forward-port=port=80:proto=tcp:toport=8080
	
	sudo firewall-cmd --add-forward-port=port=443:proto=tcp:toport=8443
	
	sudo firewall-cmd --list-all 
	
this gives

```
	forward-ports: 
	port=80:proto=tcp:toport=8080:toaddr=
	port=443:proto=tcp:toport=8443:toaddr=
```

If good we commit to it, get it running and confirm it starts ok.

	sudo firewall-cmd --runtime-to-permanent

        sudo systemctl restart firewalld	
	
        sudo systemctl status firewalld
	
- if we need to remove these changes. For example:

        sudo firewall-cmd --remove-forward-port=port=443:proto=tcp:toport=8443          

	 