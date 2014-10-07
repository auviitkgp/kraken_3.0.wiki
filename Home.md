## Getting Started
### Install Ubuntu 12.04 LTS
* We will work with Linux mostly. So,download and install Ubuntu 12.04 LTS version in your PC. 
* Download from [here](http://www.ubuntu.com/download/desktop).
* Detailed installation instructions can be found [here](https://help.ubuntu.com/community/GraphicalInstall). 

### Install ROS Hydro
Robot Operating System (ROS) is an open-source software framework for robot software development which we use in our project, specifically its Hydro release version. Installation instructions can be found [here](http://wiki.ros.org/hydro/Installation/Ubuntu) . We have also listed it down for convenience. 

* Open terminal by pressing `(Alt+Ctrl+T)`
* Setup your sources.list:  
    ```sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu precise main" > /etc/apt/sources.list.d/ros-          latest.list'```
* Set up your keys:  
    `wget http://packages.ros.org/ros.key -O - | sudo apt-key add -` 
* Make sure you have re-indexed the ROS.org server:  
    `sudo apt-get update`
* Install full desktop package of hydro:  
    `sudo apt-get install ros-hydro-desktop-full`  
This package is quite huge and takes more than a few minutes to complete, and there is a good chance of the download process being interrupted. So __if you run into errors in this step, run it repeatedly till the download is complete.__
* Environment Setup:  
    `echo "source /opt/ros/hydro/setup.bash" >> ~/.bashrc`  
    `. ~/.bashrc`
* Install rosdep and rosinstall:  
    `sudo apt-get install python-rosinstall python-rosdep`
* Initialize rosdep:  
    `sudo resdep init`  
followed by  
    `rosdep update`

####Setting up ROS workspace
We need to create and configure a default ROS workspace for our ROS packages
* In your terminal, enter: 
    `rosws init ~/ros_workspace /opt/ros/hydro`
* Followed by:
    `export ROS_WORKSPACE=~/ros_workspace`
* And then:
    `export ROS_PACKAGE_PATH=$ROS_PACKAGE_PATH:$ROS_WORKSPACE`
* Source your updated bashrc using:
    `. ~/.bashrc`

### ROS Tutorials
[ROS Tutorials](http://wiki.ros.org/ROS/Tutorials)  
__IMPORTANT : Please note that we are using rosbuild (not catkin) build system, so select the suitable version at the top of each tutorial page.__