# VACC wiki
https://wiki.uvm.edu/w/VACC

# Slurm documentation
https://slurm.schedmd.com/

# How to find a desired version of the software
VACC uses [spack](https://spack-tutorial.readthedocs.io/en/latest/) to manage packages. There are many spack environments that contain many different versions of software. For example, if we want to use `singularity` 3.x, we can find that like this:
```
$ singularity --version
-bash: singularity: command not found
$ module load spack/spack-(now tab twice to see all spack versions on the server, and pick the newer one, in our case, 0.15.4)
$ spack load singularity(now tab twice to see the versions on server, and pick the version you want, in our case, 3.5.3)
$ singularity --version
singularity version 3.5.3
```

The same approach can be applied to `cmake`, `gcc`, and any other software.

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

