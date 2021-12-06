# Before you begin
Contact the Office of Research Computing (ORC) [support team](orcadmin@gmu.edu) to set up your account. Include Lucas in your email [lhennem@gmu.edu](lhennem@gmu.edu) to receive access to the HAQ-LAB storage drive.

# Review the ORC Wiki page
See especially information on accessing the cluster, transferring data, and running/managing jobs. [Link](http://wiki.orc.gmu.edu/index.php/Main_Page)

# HAQ-LAB storage
As of November 2020, the `HAQ-LAB` drive has 5TB of storage space available. It is located at /projects/HAQ_LAB. You can create a symbolic link to your home directory with the command `ln -s /projects/HAQ_LAB HAQ_LAB`.

When you first set up access, create a directory with your username in `HAQ_LAB`. Use: 
```
$ cd HAQ_LAB
$ mkdir YOUR_USERNAME
```

This is your space, but remember that the storage space is shared with the group. Be sure to use the `scratch` space for temporary files, and communicate with group members to ensure everyone has enough space for their work.
