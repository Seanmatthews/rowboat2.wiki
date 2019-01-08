Adapted from [official ROS2 install instructions](https://index.ros.org/doc/ros2/Linux-Install-Debians/).

[Crystal Clemmys change notes](https://index.ros.org/doc/ros2/Release-Crystal-Clemmys/)

See [Create An Overlay](https://index.ros.org/doc/ros2/Ament-Tutorial/#create-an-overlay) for adding user packages after the initial ROS2 install.

Other links:
https://devtalk.nvidia.com/default/topic/1019914/how-to-turn-my-tx2-fan-on-and-how-to-install-ruby-and-python-/?offset=7
https://devtalk.nvidia.com/default/topic/1010693/jetson-tx2/fan-on-board-not-working-/

## ROS2 Core

```bash
# Env variables
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8

# Colcon
sudo sh -c 'echo "deb [arch=amd64,arm64] http://repo.ros2.org/ubuntu/main `lsb_release -cs` main" > /etc/apt/sources.list.d/ros2-latest.list'
curl http://repo.ros2.org/repos.key | sudo apt-key add -

sudo apt update
sudo apt install python3-colcon-common-extensions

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

# Update pip
pip install --upgrade pip

# install some pip packages needed for testing
sudo -H python3 -m pip install -U \
  argcomplete \
  flake8 \
  flake8-blind-except \
  flake8-builtins \
  flake8-class-newline \
  flake8-comprehensions \
  flake8-deprecated \
  flake8-docstrings \
  flake8-import-order \
  flake8-quotes \
  git+https://github.com/lark-parser/lark.git@0.7b \
  pytest-repeat \
  pytest-rerunfailures \
  pytest \
  pytest-cov \
  pytest-runner \
  setuptools
  
# install Fast-RTPS dependencies
sudo apt install --no-install-recommends -y \
  libasio-dev \
  libtinyxml2-dev

#
mkdir -p ~/ros2ws/src
cd ~/ros2ws
wget https://raw.githubusercontent.com/ros2/ros2/release-latest/ros2.repos
vcs import src < ros2.repos

#
sudo rosdep init
rosdep update
rosdep install --from-paths src --ignore-src --rosdistro crystal -y --skip-keys "console_bridge fastcdr fastrtps libopensplice67 libopensplice69 python3-lark-parser rti-connext-dds-5.3.1 urdfdom_headers"

```

