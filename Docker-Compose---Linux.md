# 🐋  Docker-Compose - Linux [Recommended]

## Prerequisites

- Install [Docker](https://docs.docker.com/engine/install/) following the instructions for your Linux distribution
- Install [Docker-Compose](https://docs.docker.com/compose/install/) following the instructions for your Linux distribution

## Install

- Clone this repository together with all its submodules
```bash
$ git clone https://github.com/hypothe/bomi-cam-unity3dof-control.git --recurse-submodules
```

## Run

- To make sure the GUI from the python script is displayed properly, you need to authorize docker to access the XServer _before_ running the code. To do that type

```bash
$ xauth +local:docker
```

- Then you can spin up the two containers that make up the project using the compose script provided in this repository

```bash
../bomi-cam-unity3dof-control$ docker-compose up
```

- It will take upwards of a couple of minutes to build the containers the first time, but unless you explicitly remove them from your system, all subsequent runs will be way quicker.
- When the building process completes you will see messages from both containers in the terminal, and the Python GUI will pop up

![python GUI](https://github.com/hypothe/bomi-cam-unity3dof-control/blob/main/.github/images/python_gui.jpg)

- To access the Unity3D application open a web browser and go to localhost, port 8080, typing

```bash
http://localhost:8080
```

![unity-3dof](https://github.com/hypothe/bomi-cam-unity3dof-control/blob/main/.github/images/3dof_static.jpg)

- You are now ready to go!
