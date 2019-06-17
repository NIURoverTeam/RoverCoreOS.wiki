# Setting up the TX2

You can follow [this](https://github.com/NVIDIA-Jetson/jetson-trashformers/wiki/Jetson%E2%84%A2-Flashing-and-Setup-Guide-for-a-Connect-Tech-Carrier-Board) guide to install or reinstall Ubuntu on the Nvidia TX2 board. Note: The Orbitty Carrier we're using requires additional steps before you flash the OS: if ignored, the TX2 won't have things like a working USB port.

Once the TX2 is up and running, edit the `/etc/apt/sources.list` file and replace `deb http://archive.ubuntu.com/ubuntu trusty universe main` with `deb [arch=amd64,i386] http://archive.ubuntu.com/ubuntu trusty universe main`.