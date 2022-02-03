# 🪟 Native Windows

If you prefer to run the scripts on your host machine, without having docker, there is a bit more setup that needs to be done (and the operations have not been thoroughly tested in our development process, so expect inaccuracies in the process here described!).

# Prerequisites

## bomi_fama_nodejs

- For the Node.JS server in the repo `bomi_fama_nodejs` you need [Node](https://nodejs.org/en/download/package-manager/) (another easy install guide is provided by [Digital Ocean](https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-20-04), although it's specific to Ubuntu 20.04)
- you can then install the needed node.js packages with
```bash
npm install
```

## markerlessBoMI_FaMa

- The process requires a few steps, which are reported in the submodule's [README](https://github.com/hypothe/markerlessBoMI_FaMa/blob/main/README.md) (taken from the [original repository](https://github.com/MoroMatteo/markerlessBoMI_FaMa) and **untested** by us)

# Run

- in two separate shells execute 
```bash
..\bomi_fama_nodejs> npm start
```

```bash
..\markerlessBoMI_FaMa> pyhton main_mechanism.py
```

**IMPORTANT**: Take care of executing the latter only once the Node.JS server is properly started, or it won't be able to connect to it.

![python GUI](https://github.com/hypothe/bomi-cam-unity3dof-control/blob/main/.github/images/python_gui.jpg)

- To access the Unity3D application open a web browser and go to localhost, port 8080, typing

```bash
http://localhost:8080
```

![unity-3dof](https://github.com/hypothe/bomi-cam-unity3dof-control/blob/main/.github/images/3dof_static.jpg)

- You are now ready to go!

# Notes

You might need to add firewall rules to allow the communication between the python client and the WebGL server.