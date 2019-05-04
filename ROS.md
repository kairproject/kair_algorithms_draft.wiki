### 1. ROS 설치
### 2. ROS 환경설정
### 3. ROS 작업공간
### 4. ROS node
### 5. ROS msg/srv
### 6. ROS topic
### 7. ROS service

# ROS 설치
## Docker 이용하여 ROS 및 프로젝트 환경 사용
ROS 설치를 위해서는 다음 Dockerfile을 참고해주시기 바랍니다.
[Dockerfile for kairproject using ROS](https://github.com/kairproject/kair_algorithms_draft/blob/master/Dockerfile)

## Local에 ROS 설치와 프로젝트를 위한 환경 설정
Dockerfile을 참고하여 local에서 ROS를 설치하여 환경을 설정하여 사용할 수 있습니다.
```
sudo apt-get update && apt-get -y upgrade && apt-get -y install git wget vim

# install ROS
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu xenial main" > /etc/apt/sources.list.d/ros-latest.list'
sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116
sudo apt-get update -y && apt-get upgrade -y
sudo apt-get install -y ros-${ROS_DISTRO}-desktop-full ros-${ROS_DISTRO}-rqt-*
sudo rosdep init && rosdep update
sudo apt install -y python-rosinstall python-rosinstall-generator python-wstool build-essential
sudo apt-get install -y ros-${ROS_DISTRO}-ros-controllers ros-${ROS_DISTRO}-gazebo* ros-${ROS_DISTRO}-moveit* ros-${ROS_DISTRO}-industrial-core
sudo rm -rf /var/lib/apt/lists/*

# ROS setting
sudo  mkdir -p $CATKIN_WS/src
WORKDIR $CATKIN_WS
sudo echo "source /opt/ros/${ROS_DISTRO}/setup.bash" >> $HOME/.bashrc
sudo echo "export PYTHONPATH=/opt/ros/${ROS_DISTRO}/lib/python2.7/dist-packages" >> $HOME/.bashrc
sudo echo "source $CATKIN_WS/devel/setup.bash" >> $HOME/.bashrc
sudo echo "export ROS_MASTER_URI=http://localhost:11311" >> $HOME/.bashrc
sudo echo "export ROS_HOSTNAME=localhost" >> $HOME/.bashrc
sudo source $HOME/.bashrc

# clone ROS packages
cd src/ && \
	git clone -b ${ROS_DISTRO}-devel https://github.com/kairproject/DynamixelSDK.git && \
	git clone -b ${ROS_DISTRO}-devel https://github.com/kairproject/dynamixel-workbench.git && \
	git clone -b ${ROS_DISTRO}-devel https://github.com/kairproject/dynamixel-workbench-msgs.git && \
	git clone -b ${ROS_DISTRO}-devel https://github.com/kairproject/open_manipulator.git && \
	git clone -b ${ROS_DISTRO}-devel https://github.com/kairproject/open_manipulator_msgs.git && \
	git clone -b ${ROS_DISTRO}-devel https://github.com/kairproject/open_manipulator_simulations.git && \
	git clone -b ${ROS_DISTRO}-devel https://github.com/kairproject/robotis_manipulator.git && \
	git clone https://github.com/kairproject/kair_algorithms_draft.git

RUN cd src/DynamixelSDK/python && python setup.py install

# install pip
sudo wget https://bootstrap.pypa.io/get-pip.py
python2.7 get-pip.py

# gym requirements
sudo apt-get update && apt-get install -y python3-opengl zlib1g-dev libjpeg-dev patchelf \
	cmake swig libboost-all-dev libsdl2-dev libosmesa6-dev xvfb ffmpeg

# install repository requirements
sudo apt-get remove -y python-psutil
cd src/kair_algorithms_draft/scripts && python2.7 -m pip install -r requirements.txt
python2.7 -m pip install gym['Box2d']

# permission setting
sudo chmod +x -R src/kair_algorithms_draft

# catkin_make
sudo source /opt/ros/${ROS_DISTRO}/setup.bash && catkin_make
```

# ROS Workspace
