# Install the visualizer.

#### 1. On Linux:
```
sudo snap install voxcraft-viz
```

#### 2. On Mac:

Build the project following this [simple tutorial](InstallOnMac.md).

## Run a demo.

There are several demos in the `demos` folder. To view one of those demos, use this command: 

```bash
voxcraft-viz demos/m190.history
```


***

# Install the simulator.

## Docker

#### 1. Make your GPU visible:
Install and configure the [nvidia-container-runtime](https://stackoverflow.com/questions/59691207/docker-build-with-nvidia-runtime) so that the voxcraft-sim makefile can find your GPU.

#### 2. Install nvidia runtime:

```
distribution=$(. /etc/os-release;echo $ID$VERSION_ID) \
   && curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key add - \
   && curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | sudo tee /etc/apt/sources.list.d/nvidia-docker.list
   
sudo apt-get update && sudo apt-get install -y nvidia-docker2
sudo systemctl restart docker
```

#### 3. Build:
```bash
cd voxcraft-sim
docker build -t voxcraft-sim .
```

#### 4. Run:
```bash
docker run -it --gpus all voxcraft-sim
```


## Running your Docker image

The [voxcraft-sim docker file](https://github.com/voxcraft/voxcraft-sim/blob/master/Dockerfile) automatically compiles the simulator.

The "FROM" line starts from an ubuntu 18.04 image with cuda 10.2 installed. 
The three RUN commands install necessary packages and screen (which every *nix server should have). 
The second part gets miniconda setup and the final part gets sim installed. 
Note we install cmake in conda because 18.04 stock version is old and compiling from scratch takes a long time.

You can run your image in interactive mode mode using the run command which will drop you in the fully isolated linux environment built by the docker file. 
Note when you exit your container will live on. 
Read about starting and attaching to containers to get back into your environment (running again will cause a new image to be built and anything you did will not be there).


## Using Docker without sudo (e.g. on Deepgreen)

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

## Alternative installation

### Adding build tools to your environment

#### 1. Log into the VACC

#### 2. Open ~/.bashrc

#### 3. Copy and paste the following at the bottom of the file:

```
export PATH=/users/s/l/sliu1/apps/bin:$PATH
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/cuda/lib64/:/users/s/l/sliu1/apps/lib64
export CMAKE_CXX_COMPILER=/users/s/l/sliu1/apps/bin/g++
export CMAKE_CC_COMPILER=/users/s/l/sliu1/apps/bin/gcc
```

#### 4. Save and exit. Log out of the VACC.

#### 5. Log back in and check to make sure you have the correct tools. Type `c++ --version`. It should be 8.3.0.

### Installing voxcraft-sim

#### 1. Clone the repo

`git clone https://github.com/voxcraft/voxcraft-sim.git --recurse-submodules`

Note: The above works for git versions 2.13+. For versions 1.9 to 2.12 use `--recursive` or for any version of git you can use 

```
git clone https://github.com/voxcraft/voxcraft-sim.git
cd voxcraft-sim
git submodule update --init --recursive
```

#### 2. Start an interactive session on DeepGreen

`srun --gres=gpu:1 --pty bash`

#### 3. Use spack to switch to a later version of gcc and to load the boost library

```
spack load gcc@7.3.0
spack load boost@1.67.0
```

#### 4. Once you have been assigned a node, you can build voxcraft-sim.

```
cd voxcraft-sim
mkdir build
cd build
cmake ..
make -j 10
```

#### 5. Run a demo

`./voxcraft-sim -i ../demos/basic/ > basic.history`

#### 6. Copy the executables `voxcraft-sim` and `vx3_node_worker` to the folder in which you wish to use voxcraft-sim
