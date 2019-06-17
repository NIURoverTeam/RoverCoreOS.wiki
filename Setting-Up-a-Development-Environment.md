# Setting Up a Development Environment

:warning::construction:Under Construction:construction::warning:

## Setting up a Linux Distro

Rover 2.0 runs on the open source [Robotic Operating System](https://www.ros.org). To start developing with ROS, you'll need access to a Linux distro (preferably Ubuntu, as we run Ubuntu on the rover itself). If you use a Mac, you can get by with [Homebrew](https://brew.sh/) in many cases.

Ways to Run Ubuntu:
1. Install [Ubuntu](https://tutorials.ubuntu.com/tutorial/tutorial-install-ubuntu-desktop?_ga=2.113944196.2087599972.1560729312-956563478.1560729312#0) on a laptop or desktop. You'll want at least version 16.04
1. Use a Virtual Machine
    1. Install [VMWare Player](https://my.vmware.com/en/web/vmware/free#desktop_end_user_computing/vmware_workstation_player/14_0) on Windows or [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
    1. [Ubuntu VM Distros](https://www.osboxes.org/ubuntu/) - Choose at least 16.04.4, either VirtualBox for Mac or Vmware for Windows
1. Install Windows Subsystem for Linux (Windows only)
    1. Go to the Microsoft Store and search for Linux.
    1. Find Ubuntu.
    1. Read the description carefully for instructions on how to install the components necessary for WSL.
    1. Follow said instructions.

## Installing ROS

Once you have a working Linux distro, you can install a version of ROS. We currently target Kinetic, but you can develop using Lunar or Melodic as well.

* **[ROS Kinetic Install Page](http://wiki.ros.org/kinetic/Installation)**
* **[ROS Lunar Install Page](http://wiki.ros.org/lunar/Installation)**
* **[ROS Melodic Install Page](http://wiki.ros.org/melodic/Installation)**

Follow the instructions for your current OS.

## Docker and Docker Containers

## Condas