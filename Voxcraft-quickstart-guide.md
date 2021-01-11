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


## How to use this docker image on a cluster using Singularity without root

...

# Install the visualizer.

#### 1. On Linux:
```
sudo snap install voxcraft-viz
```

#### 2. On Mac:

Build the project following this [simple tutorial](InstallOnMac.md).

# Run a demo.

There are several demos in the `demos` folder. To view one of those demos, use this command: 

```bash
voxcraft-viz demos/m190.history
```

# Screenshot

![screenshot](https://res.cloudinary.com/canonical/image/fetch/f_auto,q_auto,fl_sanitize,w_819,h_443/https://dashboard.snapcraft.io/site_media/appmedia/2020/05/2_lgb5miW.png)


