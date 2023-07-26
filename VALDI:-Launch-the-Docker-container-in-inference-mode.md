## Prerequisites

* [[Start and connect to a Direct VM|VALDI: Start and connect to a Direct VM]]

## Create the local workspace directory

Execute the following command in the connected SSH terminal:

```
mkdir /home/user/workspace
```

This is where the `/workspace` directory of the Docker container will be mounted to the local file system.

## Run the Docker container

Execute the following command in the SSH terminal:

```
docker run \
    -d \
    --rm \
    --runtime=nvidia \
    --gpus all \
    -p 80:3000 \
    -p 443:7860 \
    --mount type=bind,source=/home/user/workspace,destination=/workspace \
    -e STORJ_ACCESS=<access-grant> \
    -e STORJ_BUCKET=<bucket-name> \
    -e STORJ_MODEL_PATH=<object-key-or-prefix> \
    storjlabs/secure-stable-diffusion
```

Explanation of the flags:
* `-d` starts the container in daemon mode. Use it if you want the container to run after disconnecting from the SSH session.
* `--rm` automatically deletes the container after it stops. It is recommended to have to keep the system clean.
* `--runtime=nvidia` is required to load the [NVIDIA Container Runtime](https://developer.nvidia.com/nvidia-container-runtime).
* `--gpus all` is required to access the GPU.
* `-p 80:3000` exposes the Stability Studio's HTTP port to the host system's HTTP port.
* `-p 443:7860` exposes the Stable Diffusion Web UI's HTTP port to the host system's HTTPS port.
* `--mount type=bind,source=/home/user/workspace,destination=/workspace` mounts the Docker container's workspace folder to the host file system.