# Running ROS on Windows

### Update Windows 10

[Install Ubuntu](https://tutorials.ubuntu.com/tutorial/tutorial-install-ubuntu-desktop), preferably version 18.04 Bionic Beaver.
A recent version of Windows 10 needs to be installed for ROS to work. If you are in doubt, which version is installed go to Settings -> System -> About and check that you have at least Version 1703

![](https://janbernloehr.de/assets/images/RosOnWsl/WinVersion.png)

but Version 1809 is preferred.

## Install the WSL and Bash on Windows

To install the Windows Subsystem for Linux and Bash on Windows, follow [this](https://docs.microsoft.com/en-us/windows/wsl/install-win10) guide.

In case you have used the WSL before applying the creators update, you may still have the trusty version (14.04) or the xenial version (16.04). However, to install ros melodic, you need ubuntu bionic 18.04. To check which version is actually installed, start an instance of bash and run lsb_release -a. The output should look like

> hjkk
jj
## Installing ROS

Once you have a working Linux distro, you can install a version of ROS. We currently target Melodic.

* **[ROS Melodic Install Page](http://wiki.ros.org/melodic/Installation)**

Follow the instructions for your current OS. Once installed, consider checking out our [ROS Crash Course](ROS-Crash-Course).


