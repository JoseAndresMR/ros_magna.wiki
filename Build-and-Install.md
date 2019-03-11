There are no binary distributions for ROS-MAGNA, so you need to download the source and build it yourself. In order to use ROS-MAGNA, you need a working installation of ROS Kinetic. Refer to this site for installing it. All development is tested in Ubuntu 16.04.

# Building in LINUX

## Creating your workspace

The first thing you need for this is a catkin workspace. If you already have a workspace you wish to use to build the packages, skip to "Downloading and compiling the source". If not, follow the instructions in Create a ROS Workspace.

We will assume you are creating your workspace in the ~/catkin_ws folder.

## Downloading and compiling the source

The ROS-MAGNA repository contains a folder with a set of packages. These packages need to reside in the src folder of your catkin workspace. Follow this instructions to correctly download and compile the source:

`$ cd ~/catkin_ws/src
$ git clone https://github.com/AlejandroCastillejo/grvc-ual.git
$ cd ~/catkin_ws
$ catkin build`

