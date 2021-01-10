# VACC wiki
https://wiki.uvm.edu/w/VACC

# Slurm documentation
https://slurm.schedmd.com/

# How to only allocate new machines
[About half of](VACC-node-list) the machines in Bluemoon are 10 years old and slow. node4xx and node5xx.
Add `--cores-per-socket 7` in your command to avoid all 6-core-per-socket machines if you think it is necessary.
e.g. 
```
srun --cores-per-socket 7 --pty bash
```

# Mount VACC as a folder
Assuming you are using Linux and have added your public SSH key to VACC. After this command, you can access VACC as if it is a local folder. (I made it read-only so I won't mistakenly modify things)
```
sshfs -o ro -o IdentityFile=~/.ssh/id_rsa <your name>@vacc-user1.uvm.edu:<your path> ~/vacc
```

