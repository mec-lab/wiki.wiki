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
***


# Install the simulator.


## From source.

#### 1. Clone voxcraft-sim from GitHub

`git clone https://github.com/voxcraft/voxcraft-sim.git --recurse-submodules`

Note: The above works for git versions 2.13+. For versions 1.9 to 2.12 use `--recursive` or for any version of git you can use 

```
git clone https://github.com/voxcraft/voxcraft-sim.git
cd voxcraft-sim
git submodule update --init --recursive
```


#### 2. Build voxcraft-sim:

```
cd voxcraft-sim
mkdir build
cd build
cmake ..
make -j 10
```

#### 3. Run a demo:

`./voxcraft-sim -i ../demos/basic/ > basic.history`


#### 4. Copy the executables `voxcraft-sim` and `vx3_node_worker` to the folder in which you wish to use voxcraft-sim




***

## Using Docker.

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

