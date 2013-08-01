If you are willing to contribute to genlab, you may use this configuration

== prerequires ==

* a Linux machine
* install a recent Sun JVM (more than version 6)
* install Eclipse Juno for RCP and RAP

== retrieve a copy of the repository ==

create (or move to) the directory which will contain your genlab workspace, for instance:

 $ cd ~/workspaceJunoRCP
 
clone the repo:
 $ git clone https://github.com/samthiriot/genlab.git
 Initialized empty Git repository in /home/sammy/workspaceJunoRCP/genlab/.git/
 remote: Counting objects: 3298, done.
 remote: Compressing objects: 100% (1935/1935), done.
 remote: Total 3298 (delta 1809), reused 2341 (delta 855)
 Receiving objects: 100% (3298/3298), 113.67 MiB | 2.17 MiB/s, done.
 Resolving deltas: 100% (1809/1809), done.

move into it:
 cd ~/workspaceJunoRCP/genlab

now start eclipse Juno RCP; as a workspace, select ~/workspaceJunoRCP/genlab (NOT ~/workspaceJunoRCP/). 

Once Eclipse is launched: File -> Import -> Existing Projects into workspace
and select all the genlab plugins

