Adapted from [official ROS2 install instructions](https://index.ros.org/doc/ros2/Linux-Install-Debians/).

[Crystal Clemmys change notes](https://index.ros.org/doc/ros2/Release-Crystal-Clemmys/)

## ROS2 Core

```bash
#
sudo sh -c 'echo "deb [arch=amd64,arm64] http://packages.ros.org/ros2/ubuntu `lsb_release -cs` main" > /etc/apt/sources.list.d/ros2-latest.list'

#
sudo apt update && sudo apt install curl gnupg2 lsb-release
curl http://repo.ros2.org/repos.key | sudo apt-key add -

# Build tools
sudo apt update && sudo apt install -y \
  build-essential \
  cmake \
  git \
  python3-colcon-common-extensions \
  python3-pip \
  python-rosdep \
  python3-vcstool \
  wget

#
sudo apt update && sudo apt install curl gnupg2 lsb-release
(only ardent in apt packages) curl http://repo.ros2.org/repos.key | sudo apt-key add -
wget https://github.com/ros2/ros2/releases/download/release-crystal-20181214/ros2-crystal-20181214-linux-xenial-arm64.tar.bz2
```