# 🐋  Docker - WSL2

If you prefer to run each container individually you can either rebuild them using the provided Dockerfile in each submodule or use the pre-built images (described here).

## Prerequisites

- Install [WSL2](https://docs.microsoft.com/en-us/windows/wsl/install) if not already present
- Install [Docker Desktop](https://docs.docker.com/engine/install/) following the instructions for Windows, which already features in - among others - the Docker-Compose app

## Install

- Clone this repository together with all its submodules
```bash
$ git clone https://github.com/hypothe/bomi-cam-unity3dof-control.git --recurse-submodules
```

## Run

- If you have [WSLG](https://github.com/microsoft/wslg) installed then go to the next step, as it will manage the XServer autonomously;
- Otherwise you need to use an external XServer, such as [XMing](https://sourceforge.net/projects/xming/)
  - note that, if using XMing, you can launch it leaving all settings as the default one beside the **Extra Settings** page, in which you have to *deselect* `[ ] Native opengl` and *select* `[x] Disable access control`

- Then you can spin up the two containers that make up the project using the launch scripts provided in each submodule, to be executed in two different shells

```bash
../bomi-cam-unity3dof-control$ bash ./bomi_fama_nodejs/docker_run_scripts/run_nodejs.sh
```
```bash
../bomi-cam-unity3dof-control$ bash ./markerlessBoMI_FaMa/docker_run_scripts/run_bomi.sh
```

These scripts already expose the necessary ports for accessing the WebGL application from the localhost - while the inter-container communication is in a private network - and bind the XServer in the case of the Python GUI.

- The Node.JS will start autonomously, while the python GUI can be run by typing in the shell attached to the `hypothe/bomi_fama` container:

```bash
~/biorob# python main_mechanism.py
```

> Note: do not run the python script before the Node.JS container is up, or the former won't be able to connect to the latter.

![python GUI](https://github.com/hypothe/bomi-cam-unity3dof-control/blob/main/.github/images/python_gui.jpg)

- To access the Unity3D application open a web browser and go to localhost, port 8080, typing

```bash
http://localhost:8080
```

![unity-3dof](https://github.com/hypothe/bomi-cam-unity3dof-control/blob/main/.github/images/3dof_static.jpg)

- You are now ready to go!

# Limitations

# Limitations

At the time of writing this, WSL does **not** support accessing USB devices (the devs are halfway through it, so this might change in the future). What this means is that, even if this project does run on WSL, you need to use a *pre-recorded video* instead of the live feed from the webcam in all steps.

The video format should be `.mp4`, `.avi`, `.mkv`, or any other of the most common video file formats. It's enough to place it inside your local copy of the repository, **inside the markerlessBoMI_FaMa** folder, before spinning up the docker-compose (beware that, if you already have a built container, it will not see the new file, as the volume is not shared). Otherwise, you can copy the file into a running container with `docker cp`.

```bash
$ docker cp path/to/file <container_name>:/root/biorob
```

You can find, at the bottom of the Python-Client GUI window that pops up, a text box with an `Ext. Video Source` button: clicking on it you will be prompted to select the video file that you wish to use as the source. You can then use it for the calibration, customization, and practice, or you can use different videos across those sections (selecting them as you did for the first one).