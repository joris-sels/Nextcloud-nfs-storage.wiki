Welcome to the Nextcloud-nfs-storage wiki!

#  What do you need? 

- In my example I am using 2 different VPS's. 1 with a terrabyte of storage ( Block storage VPS ) and one 
regular front-end VPS. 

- A linux operating system installed ( I use ubuntu server ) 

- docker and docker-composed installed.


## Steps to install Nextcloud with external NFS storage.
on the Storage VPS you must install all the necesary stuff to run a NFS server.

If you do not know how to do this I will refer you to the following guide: 

⚠️ **these steps are necessary** ⚠️

[Click here for Ubuntu NFS server and client setup](https://www.tecmint.com/install-nfs-server-on-ubuntu/)

If you followed all the steps correctly you should now have a working NFS share that starts up with you storage server and one server that automatically connects to the NFS share when the system is booted. 





