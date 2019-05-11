### 1. ROS 설치 및 환경설정
### 2. ROS 작업공간
### 3. ROS node
### 4. ROS msg/srv
### 5. ROS topic
### 6. ROS service
### 7. ROS tf

# ROS 설치
## 1. Docker 이용하여 ROS 및 프로젝트 환경 사용
ROS 설치를 위해서는 다음 Dockerfile을 참고해주시기 바랍니다.<br>
[Dockerfile for kairproject using ROS](https://github.com/kairproject/kair_algorithms_draft/blob/master/Dockerfile)

## 2. Local에 ROS 설치와 프로젝트를 위한 환경 설정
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
## 1. initial workspace
### catkin workspace
```
$ cd ~/catkin_ws/src
```
처음 작업공간을 만들었을 땐는 catkin_ws/src/ 폴더 안에 CMakeLists.txt 파일 하나가 존재합니다.<br>
위의 설치 및 환경설정을 따라오셨으면 catkin_ws/src/ 안에 이미 폴더들이 있을 것 입니다.
### ROS 파일 빌드
catkin_make 명령으로 이 작업공간을 "빌드"하는 것이 가능합니다.
```
$ cd ~/catkin_ws/
$ catkin_make  
```

<img src="https://user-images.githubusercontent.com/37301677/57565714-911c9380-73fd-11e9-8e68-91d872bffbd1.png" width="200" height="180"/>  
<img src="https://user-images.githubusercontent.com/37301677/57565715-92e65700-73fd-11e9-96a8-b6766ad4674c.png" width="400" height="180"/>  

## 2. ROS Package 생성/빌드
### ROS Package 구성
```
workspace_folder/        -- 작업공간
  src/                   -- 소스 폴더
    CMakeLists.txt       -- catkin이 제공하는 '최상위'의 CMake 파일,
    package_1/
      CMakeLists.txt     -- package_1에 대한 CMakeLists.txt 파일
      package.xml        -- package_1에 대한 매니패스트
    ...
    package_n/
      CMakeLists.txt     -- package_n에 대한 CMakeLists.txt 파일
      package.xml        -- package_n에 대한 매니패스트
```
<img src="https://user-images.githubusercontent.com/37301677/57565714-911c9380-73fd-11e9-8e68-91d872bffbd1.png" width="200" height="180"/>  
<img src="https://user-images.githubusercontent.com/37301677/57565715-92e65700-73fd-11e9-96a8-b6766ad4674c.png" width="400" height="180"/>  


예시)
std_msgs, roscpp, rospy에 대한 의존성을 가지는 ‘beginner_tutorials’ 패키지를 만들기 위해 catkin_creaet_pkg 스크립트를 사용합니다.<br>
아래를 수행하면 package.xml과 CMakeLists.txt이 들어있는 beginner_tutorials 폴더가 만들어집니다.
```
 $ cd ~/catkin_ws/src
 $ catkin_create_pkg beginner_tutorials std_msgs rospy roscpp
 # catkin_create_pkg <package_name> [depend1] [depend2] [depend3]
```

# ROS 용어  
* Master<br>
roscore로 실행하고, 네임서버와 비슷한 역할을 수행합니다. 마스터를 실행하면 노드 이름 등록 및 조회, 메세지 통신 할 수 있습니다. 마스터가 없으면 노드는 서로를 찾고 메세지를 교환하거나 서비스를 호출할 수 없습니다.
```
roscore
```
* Nodes<br>
노드는 계산을 수행하는 최소 단위 런타임 프로세스 입니다. ROS 제어 시스템은 많은 노드로 구성되어 있습니다. 예를 들어, 하나의 노드는 gripper position 제어, 하나의 노드는 각각의 joint position 제어, 하나의 노드는 manipulator state 제어 등을 수행하도록 할 수 있습니다. ROS 노드는 rospy와 roscpp와 같은 ROS 클라이언트 라이브러리를 사용하여 작성됩니다.
rosrun 명령으로 패키지 안의 노드를 직접 실행시킬 수 있게 해줍니다.
```
rosrun kairproject openmanipulator
# rosrun [package_name] [node_name]
```
* Messages<br>
노드는 메세지를 전달하여 서로 통신합니다.
<img src="https://user-images.githubusercontent.com/37301677/57565467-63355000-73f9-11e9-901b-32f33a857f24.png" width="600" height="400"/>

<br>

# ROS 메세지 통신  

ROS에서 사용되는 통신 개념을 소개합니다.
여기서는 ROS topic, service 두 가지 개념을 사용합니다. 

* Topics  
노드는 주어진 토픽에 대해 publishing을 통해 메세지를 보내게 됩니다 토픽은 메세지의 내용을 구별하는 이름입니다. 특정 종류의 데이터에 관심이 있는 노드는 토픽에 대해서 subscribe 하게 됩니다. 하나의 토픽에 대해 여러개의 publisher와 subscriber가 있을 수 있고, 하나의 노드가 여러개의 토픽으로 publish하고 subscribe 할 수 있습니다. 

* Service  
publish/subscribe 모델은 단방향 전송이며, 이는 request/reply 상호작용에 적합하지 않습니다. 서비스는 request와 reply 중 한 쌍의 메세지 구조로 정의됩니다. 제공 노드는 이름으로 서비스를 제공하고, service client는 request를 보내고 service server는 응답을 기다림으로써 서비스를 사용합니다.  


<img src="https://user-images.githubusercontent.com/37301677/57565404-4fd5b500-73f8-11e9-89df-bed9a3b533db.PNG" width="600" height="400"/><img src="https://user-images.githubusercontent.com/37301677/57565405-5106e200-73f8-11e9-940c-a19eccee45cd.PNG" width="600" height="400"/>
<br>

# ROS msg/srv
프로젝트에서 사용된 msg, srv 입니다.<br>
[Openmanipulator 제조사 ROBOTIS 에서 제공하는 open_manipulator_msgs 입니다.](https://github.com/ROBOTIS-GIT/open_manipulator_msgs)

`from gazebo_msgs.srv import DeleteModel, GetModelState, SpawnModel`
`from geometry_msgs.msg import Pose`
`from open_manipulator_msgs.msg import KinematicsPose, OpenManipulatorState`
`from sensor_msgs.msg import JointState`
`from std_msgs.msg import Float64`


# ROS topic
현재 실행되고 있는 ROS topic list를 알아봅시다.
```
$ rostopic list
/open_manipulator/gripper_position/command
/open_manipulator/gripper_sub_position/command
/open_manipulator/joint1_position/command
/open_manipulator/joint2_position/command
/open_manipulator/joint3_position/command
/open_manipulator/joint4_position/command
```
위의 노드들이 화면에 나올 것 입니다.

## ROS Publisher    

| |joint position|
|:--:|:--:|
|node|/open_manipulator/gripper_position/command, open_manipulator/gripper_sub_position/command, /open_manipulator/joint1_position/command, /open_manipulator/joint2_position/command, /open_manipulator/joint3_position/command, /open_manipulator/joint4_position/command|
|msg|Float64|
|variables|joints_position_cmd|

[ros_interface.py line 52 init_publisher_node](https://github.com/kairproject/kair_algorithms_draft/blob/master/scripts/envs/open_manipulator/ros_interface.py#L52)  

## ROS Subscriber  

| |joint state|kinematics_pose|openmanipulator state|
|:--:|:--:|:--:|:--:|
|node|/open_manipulator/joint_states|/open_manipulator/gripper/kinematics_pose|/open_manipulator/states|
|msg|JointState|KinematicsPose|OpenManipulatorState|
|callback|joint_state_callback|kinematics_pose_callback|robot_state_callback|
|variables|joint_positions, joint_velocities, joint_efforts|gripper_position, gripper_orientation|moving_state, actuator_state|

<br>
[ros_interface.py line 77 init_subscriber_node](https://github.com/kairproject/kair_algorithms_draft/blob/master/scripts/envs/open_manipulator/ros_interface.py#L77)  

# ROS tf(transformation)  
각 coordinate frame 간의 관계, 임의의 time에서 두 coodinate frame간 점, 벡터 등 변환

* 5초 전에 head frame이 world frame에 대해 어느 위치에 있는지
* gripper object의 Pose가 base와 어떤 관련이 있는지

## Base data types (Quaternion, Vector, Point, Pose, Transform)  
<img src="https://user-images.githubusercontent.com/37301677/57565843-b6120600-73ff-11e9-8111-00291a3f652c.png" width="500" height="400"/>  

ROS geometry_msg 타입 중에서 transform data types
Type
tf
Raw Message Definition
Quaternion
tf::Quaternion
# This represents an orientation in free space in quaternion form.
float64 x
float64 y
float64 z
float64 w
Vector
tf::Vector3
# This represents a vector in free space. 
# It is only meant to represent a direction. Therefore, it does not
# make sense to apply a translation to it (e.g., when applying a 
# generic rigid transformation to a Vector3, tf2 will only apply the
# rotation). If you want your data to be translatable too, use the
# geometry_msgs/Point message instead.
float64 x
float64 y
float64 z
Point
tf::Point
# This contains the position of a point in free space
float64 x
float64 y
float64 z
Pose
tf::Pose
# A representation of pose in free space, composed of position and orientation. 
Point position
Quaternion orientation
Transform
tf::Transform
# This represents the transform between two coordinate frames in free space.
Vector3 translaion
Quaternion rotation