This is a relatively simple example of using a [toolbox](https://docs.fedoraproject.org/en-US/fedora-silverblue/toolbox/) container on Fedora Silverblue to compile an old game, written in C, without making any permanent changes to the host machine. The game is Super Star Trek, a terminal/text based game with a [very long history](https://github.com/agiacalone/super-startrek#readme-for-sst-by-tom-almy).

Download the zip file from this git repo: [https://github.com/agiacalone/super-startrek](https://github.com/agiacalone/super-startrek)

Extract the zip file and navigate to the directory containing the makefile. Open a terminal there (often just a right-click in Gnome Files)

First we create a toolbox, imaginatively called trek_maker, which will use to compile the c-code.

`$ toolbox create trek_maker`

`$ toolbox enter trek_maker`

`$ sudo dnf install make gcc`

We are now ready to actually compile

`$ make`

In a file listing (ls) you should now have a file called sst, the executable binary.

`$ Exit`          to leave the toolbox. 

We don't need the toolbox any more, so to clean things up we can remove it and all the stuff installed in it. That way there are no residual changes on our host system.

`$ podman stop trek_maker`     will stop the toolbox from running so we can delete it

`$ toolbox rm trek_maker`      will delete it

To actually play the game - still in terminal enter `./sst`

There is also an excellent manual for the game in the sst.doc file. Have fun!