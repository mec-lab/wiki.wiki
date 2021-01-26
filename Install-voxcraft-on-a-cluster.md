## Building voxcraft-sim from source

#### 1. Connect to cluster using SSH. For example, the following is how to connect to the DeepGreen cluster at UVM:

```
user@mylaptop:~$ ssh yourNetID@vacc-user1.uvm.edu
[yourNetID@vacc-user1 ~]$ ssh dg-user1
```

#### 2. Clone voxcraft-sim from GitHub

`git clone https://github.com/voxcraft/voxcraft-sim.git --recurse-submodules`

Note: The above works for git versions 2.13+. For versions 1.9 to 2.12 use `--recursive` or for any version of git you can use 

```
git clone https://github.com/voxcraft/voxcraft-sim.git
cd voxcraft-sim
git submodule update --init --recursive
```

#### 3. Start an interactive session

`srun --gres=gpu:1 --pty bash`

If you're stuck here with some information such as:

`srun: job 123456 queued and waiting for resources`

It means all GPUs are busy running others' tasks, you will need to try this another time. You can use squeue to see the waiting queue. `Ctrl+C` to abort waiting.

#### 4. Once you have been assigned a node, use spack to switch to a later version of gcc and to load the boost library

```
$ module load spack/spack-(now tab twice to see all spack versions on the server, and pick the newer one, in our case, 0.15.4)
$ spack load gcc@7.3.0
$ spack load boost@1.67.0
$ spack load cmake@3.17.3
```

#### 5. Build voxcraft-sim

```
cd voxcraft-sim
mkdir build
cd build
cmake ..
make -j 10
```

#### 6. Run a demo

`./voxcraft-sim -i ../demos/basic/ > basic.history`


#### 7. Copy the executables `voxcraft-sim` and `vx3_node_worker` to the folder in which you wish to use voxcraft-sim



#### 8. Create a slurm script 

Here is an example script called `slurm_script.sh`. For more information on writing/submitting jobs on DeepGreen see [here](https://www.uvm.edu/vacc/kb/knowledge-base/write-submit-job-deepgreen/).

```
#!/bin/bash
# specify a partition
#SBATCH --partition=dggpu
# Request nodes
#SBATCH --nodes=1
# Request some processor cores
#SBATCH --ntasks=4
# Request GPUs
#SBATCH --gres=gpu:1
# Request memory 
#SBATCH --mem=16G
# Maximum runtime of 10 minutes
#SBATCH --time=00:10:00
# Name of this job
#SBATCH --job-name=test
# Output of this job, stderr and stdout are joined by default
# %x=job-name %j=jobid
#SBATCH --output=OUT/%x_%j.out

# change to the directory where script is submitted
cd ${SLURM_SUBMIT_DIR}

time ./voxcraft-sim -i data/ -o test_results.xml > test.history
```


#### 9. Submit a job

`sbatch slurm_script.sh`

#### 10. If you switch to a development branch before building (for example `dev-sida-growth` as in this case) and get and error after running `cmake ..` that looks something like:

```
CMake Error at CMakeLists.txt:25 (add_subdirectory):
 The source directory
  /users/c/s/csgrasso/scratch/voxcraft-sim/3rdparty/halloc
 does not contain a CMakeLists.txt file.
CMake Error at CMakeLists.txt:29 (find_package):
 Could not find a package configuration file provided by "Thrust" with any
 of the following names:
  ThrustConfig.cmake
  thrust-config.cmake
 Add the installation prefix of "Thrust" to CMAKE_PREFIX_PATH or set
 "Thrust_DIR" to a directory containing one of the above files. If "Thrust"
 provides a separate development package or SDK, be sure it has been
 installed.
-- Configuring incomplete, errors occurred!
```

Then...

Note: I tried to update the submodules with `git submodules update --init --recursive` and got the following error:

```
fatal: reference is not a tree: fa789aa1eaffb88c0175b7f31d91148ff6fcb943
Unable to checkout 'fa789aa1eaffb88c0175b7f31d91148ff6fcb943' in submodule path '3rdparty/thrust/dependencies/cub'
Failed to recurse into submodule path '3rdparty/thrust'
```

I think because `3rdparty/thrust` has been modified? 

@skriegman @liusida
***


## Building voxcraft-sim using Docker (without sudo)

#### 1. Install Singularity 

Install Singularity version 3+ on your local machine (how?), version 2 has a known issue that makes it incompatible with many versions of Ubuntu.

When dropping into a docker container you have root privileges and thus very often essential items like miniconda are installed in /root and other protected directories. 

When using Singularity you are the same unprivileged user you are in your environment (this is why it's used instead of Docker on security conscious HPC clusters).

To find the newer version of Singularity installed on Deep Green, please use spack, the HPC package manager:

```
$ module load spack/spack-(now tab twice to see all spack versions on the server, and pick the newer one, in our case, 0.15.4)
$ spack load singularity(now tab twice to see the versions on server, and pick the version you want, in our case, 3.5.3)
$ singularity --version
singularity version 3.5.3
```

Obviously this creates a problem if you wish to modify items in a protected folder, in our case voxcraft-sim or miniconda packages. 

We could fix this by changing the Dockerfile but because this practice is so wide spread it is more appropriate from an architectural standpoint to modify the docker image within a Singularity build file. 


#### 2. Modify the Docker image within Singularity

Create a file called "Singularity" and write the following:
```
Bootstrap: docker
From: voxcraft-sim
%post
    chmod -R o+rX /root
```
This assumes you named your image voxcraft-sim as per the instructions. 
All it's doing is changing the permissions of the root dir.


#### 3. Build your singularity image on your local machine

`sudo singularity build [name-for-your-singularity-image] Singularity` 

which simply uses the "Singularity" file you just created and filled in to build your image.

Now drop into your singularity shell 

`singularity shell [name-for-your-singularity-image]`


#### 4. Upload to cluster

If you want to use this elsewhere where you do not have sudo you'll need to scp or commit the image to a repo and get singularity loaded. 


#### 5. Load Singularity on cluster

SSH into the cluster and load Singularity (this only needs to be done once).

`module load singularity`


#### 6. Get a GPU node

`srun -p dg-jup --gres=gpu:1 --ntasks=2 --mem=8G --pty bash`


#### 7. Run your Singularity image
...


#### 8. Create a slurm script 
....


#### 9. submit a job Singularity image

`sbatch ...`


...
#### 10. Tips
Chris F. says 
> checkout singularity-hub such that your images will be built automatically and you can pull your singularity files from anywhere via singularity pull shub:your-repo/your-thing.


***

