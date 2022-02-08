# 🐋  Docker-Compose - WSL2 [Recommended]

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
  - note that, if using XMing, you can launch it leaving all settings as the default one beside the **Extra Settings** page, in which you have to *deselect* `[ ] Native opengl` and *select* `[x] Disable access control`.
  - furthermore, you have to explicitly export the DISPLAY variable in your WSL, which can be done with
```bash
$ export DISPLAY=$(grep nameserver /etc/resolv.conf | awk '{print $2}'):0.0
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

# Limitations

At the time of writing this, WSL does **not** support accessing USB devices (the devs are halfway through it, so this might change in the future). What this means is that, even if this project does run on WSL, you need to use a *pre-recorded video* instead of the live feed from the webcam in all steps.

The video format should be `.mp4`, `.avi`, `.mkv`, or any other of the most common video file formats. It's enough to place it inside your local copy of the repository, **inside the markerlessBoMI_FaMa** folder, before spinning up the docker-compose (beware that, if you already have a built container, it will not see the new file, as the volume is not shared). Otherwise, you can copy the file into a running container with `docker cp`.

```bash
$ docker cp path/to/file <container_name>:/root/biorob
```

You can find, at the bottom of the Python-Client GUI window that pops up, a text box with an `Ext. Video Source` button: clicking on it you will be prompted to select the video file that you wish to use as the source. You can then use it for the calibration, customization, and practice, or you can use different videos across those sections (selecting them as you did for the first one).

# Notes

For the development of this process, Docker Desktop was not used in favor of the Docker CLI installed inside the WSL2 as if it were native Linux. While the Docker site claims full compatibility now, its use hasn't been thoroughly tested. Feel free to open an issue for any problem regarding that (or replicate our dev build setup with Docker CLI inside WSL2, and follow the Docker-Compose Linux instructions reported in this wiki for Installing and Running).