# Setting Up a Development Environment

:warning::construction:Under Construction:construction::warning:

## Setting up a Linux Distro

Rover 2.0 runs on the open source [Robotic Operating System](https://www.ros.org). To start developing with ROS, you'll need access to a Linux distro (preferably Ubuntu, as we run Ubuntu on the rover itself). If you use a Mac, you can get by with [Homebrew](https://brew.sh/) in many cases. Alternatively, you can run ROS inside a container using Docker (skip to the `Docker and Containers` section below).

### Installing Ubuntu

1. Install [Ubuntu](https://tutorials.ubuntu.com/tutorial/tutorial-install-ubuntu-desktop) on a laptop or desktop. You'll want at least version 16.04
1. Use a Virtual Machine
    1. Install [VMWare Player](https://my.vmware.com/en/web/vmware/free#desktop_end_user_computing/vmware_workstation_player/14_0) on Windows or [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
    1. [Ubuntu VM Distros](https://www.osboxes.org/ubuntu/) - Choose at least 16.04.4, either VirtualBox for Mac or Vmware for Windows
    1. Take note of the username and password in the "Info" tab and download the image you want
    1. In your virtual machine software of choice, create a new virtual machine and, when you have the option, tell it to use an existing virtual disk and select the downloaded .iso
1. Install Windows Subsystem for Linux (Windows only)
    1. Go to the [Ubuntu MS Store Page](https://www.microsoft.com/store/productId/9NBLGGH4MSV6)
    1. Read the description carefully for instructions on how to install necessary components for WSL.
    1. Follow said instructions.
    1. For a better terminal experience than the default cmd console, see [the Windows Terminal](https://www.microsoft.com/store/productId/9N0DX20HK701)

If you're unfamiliar with Linux or the command line, we recommend running through our [Bash Crash Course](Bash-Crash-Course)

## Installing ROS

Once you have a working Linux distro, you can install a version of ROS. We currently target Kinetic, but you can develop using Lunar or Melodic as well.

* **[ROS Kinetic Install Page](http://wiki.ros.org/kinetic/Installation)**
* **[ROS Lunar Install Page](http://wiki.ros.org/lunar/Installation)**
* **[ROS Melodic Install Page](http://wiki.ros.org/melodic/Installation)**

Follow the instructions for your current OS. Once installed, consider checking out our [ROS Crash Course](ROS-Crash-Course).

## Docker and Containers

Docker is a containerization tool, which allows a user to run sandboxed software environments on any host machine. Less resource intensive and more flexible than Virtual Machines, Docker enables users to run fully featured ROS environments on any operating system as if they had a Linux machine, with support for prebuilt images and volume, network, and device mounting. Even if you already have a working Linux Environment (Full install, dual boot, VM, or WSL/Homebrew), Docker offers a number of advantages (the ability to quickly swap between ROS Versions and software environments/configurations, as well as the option to experiment in a controlled, easily resettable sandbox chief among them)

To get started for Windows or Mac, follow the Docker Desktop [install instructions](https://www.docker.com/products/docker-desktop). Instructions for [Linux](https://docs.docker.com/install/linux/docker-ce/ubuntu/) are also available. Note that you will most likely need a free Docker Account.

After you've successfully installed Docker, head to our [Docker Crash Course](Docker-Crash-Course).

## Condas and Jupyter Notebooks/Lab