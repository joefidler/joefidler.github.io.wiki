Some Toolboxes take a lot of work to create, or contain stuff that is not downloaded off standard repo's, have just use a lot of bandwidth to recreate. If you have one of these backing them up to a thumb drive to restore on the same machine or multiple others can be useful.

There is also a version of this setup on the [Fedora Magazine.](https://fedoramagazine.org/backup-and-restore-toolboxes-with-podman/).  
## Creating a backup:



* Get the container's ID and confirm it's name from the list of toolboxes. Here we use the toolbox list command, but you could also do "podman container list -a".
```
	$ toolbox list

	CONTAINER ID  CONTAINER NAME  CREATED     STATUS                   IMAGE NAME
	87fd83254a20  android         1590189886  Exited (143) 2 days ago  registry.fedoraproject.org/f32/fedora-toolbox:32
	00ff783a102f  go              1592016713  Exited (143) 2 days ago  registry.fedoraproject.org/f32/fedora-toolbox:32
	e3656a88d9d4  scan            1590182025  Exited (143) 2 days ago  registry.fedoraproject.org/f32/fedora-toolbox:32
```

* make sure toolbox container is not running (for example my imaginatively named golang development toolbox) using "podman container stop container_name"

	`$ podman container stop go	`


* create an image of the toolbox container  using  "podman container commit  -p container_ID  backup-image-name". Depending on the toolbox, some of these commands can take a little while.
 
 	`$ podman container commit -p 00ff783a102f  go-backup`
 	
 
* confirms the image has been  created with  "podman images".
```
	$ podman images 
	REPOSITORY                                     TAG     IMAGE ID      CREATED             SIZE
	localhost/go-backup                            latest  8c4b1dfa0667  About a minute ago  1.24 GB
```

* save the image to an archive file using  "podman save -o backup-name.tar   backup-image-name"

	`$ podman save -o go.tar go-backup`

* confirm the archive file was created

	`$ ls`    should include the file   go-backup.tar 
	
* To clean up you can remove the backup image. Or keep it if you want create more Toolboxes from it locally using the toolbox create command below.

	`$ podman rmi go-backup`

## Restore a backup:

* create an image from the backup file

	`$ podman load -i go-backup.tar`

* confirm the restored image is listed
```
	$ podman images 
	REPOSITORY                                     TAG     IMAGE ID      CREATED         SIZE
	localhost/go-backup                            latest  8c4b1dfa0667  13 minutes ago  1.24 GB
```

* create a toolbox container named "go" from the restored image 

	`$ toolbox create --container go --image localhost/go-backup:latest     `

* confirm 

	`$ toolbox list`

* and finally try it out..

	`$ toolbox enter --container go`